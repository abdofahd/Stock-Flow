# DATABASE — تصميم مبدئي (Draft)

> قسم Identity & Tenancy معتمد (2026-12-31). باقي الأقسام Draft حتى تُعتمد في Phase 1. لا Migrations قبل Phase 3 ومراجعتها.

## Conventions
- IDs: `Guid`. التوقيت: `datetime2` UTC. الكمية: `decimal(18,3)`. المال: الإجماليات `decimal(18,2)`، وسعر/تكلفة الوحدة `decimal(18,4)` (ADR-016).
- كل جدول Tenant-owned: `TenantId NOT NULL`، و alternate key `(TenantId, Id)`، و composite FKs.
- لا cascade delete على البيانات التاريخية. Archive بدل الحذف.

## Identity & Tenancy

```mermaid
erDiagram
  AppUser ||--o{ TenantMembership : has
  Tenant ||--o{ TenantMembership : has
  Tenant ||--o{ TenantInvitation : sends
  Tenant ||--o{ Role : defines
  TenantInvitation ||--o{ TenantInvitationRole : offers
  Role ||--o{ TenantInvitationRole : in
  TenantMembership ||--o{ MembershipRole : gets
  Role ||--o{ MembershipRole : in
  Role ||--o{ RolePermission : grants
  Permission ||--o{ RolePermission : in
  AppUser ||--o{ UserSession : opens
  UserSession ||--o{ RefreshToken : rotates
```

`AppUser` و`Permission` عالميان. **لا نستخدم** `AspNetRoles` للأدوار الخاصة بالشركات؛ Identity للحسابات فقط (`IdentityUserContext`).

### الجداول

```text
AppUser (global, AspNetUsers)
  Id, Email, NormalizedEmail NOT NULL, EmailConfirmed, PasswordHash,
  SecurityStamp, Lockout fields, DisplayName, PreferredCulture, CreatedAtUtc
  UQ (NormalizedEmail)          -- explicit: Identity does not enforce it in the DB

Tenant
  Id, Name, Status [Active|Suspended], BaseCurrency char(3), TimeZoneId,
  CreatedAtUtc, RowVersion

TenantMembership
  Id, TenantId, UserId, Status [Active|Suspended|Removed],
  JoinedAtUtc, SuspendedAtUtc?, RemovedAtUtc?, RowVersion
  UQ (TenantId, UserId), UQ (TenantId, Id), IX (UserId, Status)

Permission (global, seeded)
  Code (PK), Group

Role
  Id, TenantId, Name, NormalizedName, SystemKey? ('Owner'), RowVersion
  UQ (TenantId, NormalizedName), UQ (TenantId, Id)
  UQ (TenantId, SystemKey) WHERE SystemKey IS NOT NULL

RolePermission
  PK (TenantId, RoleId, PermissionCode)
  FK (TenantId, RoleId) -> Role, FK PermissionCode -> Permission

MembershipRole
  PK (TenantId, MembershipId, RoleId), IX (TenantId, RoleId)
  FK (TenantId, MembershipId) -> TenantMembership
  FK (TenantId, RoleId) -> Role

TenantInvitation
  Id, TenantId, Email, NormalizedEmail, TokenHash,
  Status [Pending|Accepted|Revoked], ExpiresAtUtc, InvitedByMembershipId,
  AcceptedByUserId?, AcceptedAtUtc?, RevokedAtUtc?, CreatedAtUtc, RowVersion
  UQ (TokenHash), UQ (TenantId, Id)
  UQ (TenantId, NormalizedEmail) WHERE Status = 'Pending'
  FK (TenantId, InvitedByMembershipId) -> TenantMembership

TenantInvitationRole
  PK (TenantId, InvitationId, RoleId)
  FK (TenantId, InvitationId) -> TenantInvitation
  FK (TenantId, RoleId) -> Role

UserSession (no TenantId, ADR-008)
  Id, UserId, CreatedAtUtc, LastSeenAtUtc, ExpiresAtUtc,
  RevokedAtUtc?, RevokedReason?, UserAgent, IpAddress
  IX (UserId) WHERE RevokedAtUtc IS NULL

RefreshToken (no TenantId)
  Id, SessionId, TokenHash, CreatedAtUtc, ExpiresAtUtc,
  ConsumedAtUtc?, ReplacedByTokenId?
  UQ (TokenHash)
```

### قواعد
- الأوقات `datetime2` UTC، وقيم `Status` لها `CHECK`.
- الـ session هي نفسها `token family`.
- `Expired` للدعوة لا تُخزن، تُحسب من `ExpiresAtUtc`. الدعوة المنتهية تُلغى في نفس الـ transaction قبل إنشاء بديلة.
- دور `Owner` يملك كل الصلاحيات ضمنيًا بدون صفوف `RolePermission`.

### Delete behaviors
- الأساس `Restrict`. لا حذف لمستخدم أو Tenant أو Membership في v1.
- إزالة عضو: `Status = Removed` وحذف صفوف `MembershipRole`. إعادة دعوته تستخدم نفس الصف.
- حذف `Role`: ممنوع لو معين لعضو أو في دعوة `Pending` غير منتهية. غير ذلك تُحذف صفوف الربط صراحةً.
- الجلسات المنتهية تُحذف دوريًا مع tokens الخاصة بها.

## Catalog, Inventory, Orders

```mermaid
erDiagram
  Category ||--o{ Product : groups
  UnitOfMeasure ||--o{ Product : measures
  Warehouse ||--o{ InventoryBalance : holds
  Product ||--o{ InventoryBalance : stocked
  Product ||--o{ StockMovement : moves
  Warehouse ||--o{ StockMovement : at
  Supplier ||--o{ PurchaseOrder : receives
  Warehouse ||--o{ PurchaseOrder : destination
  PurchaseOrder ||--|{ PurchaseOrderItem : has
  PurchaseOrder ||--o{ PurchaseReceipt : has
  PurchaseReceipt ||--|{ PurchaseReceiptItem : has
  PurchaseOrderItem ||--o{ PurchaseReceiptItem : fulfills
  Customer ||--o{ SalesOrder : places
  Warehouse ||--o{ SalesOrder : source
  SalesOrder ||--|{ SalesOrderItem : has
  SalesOrderItem ||--o| StockReservation : reserves
  SalesOrder ||--o{ SalesFulfillment : has
  SalesFulfillment ||--|{ SalesFulfillmentItem : has
  SalesOrderItem ||--o{ SalesFulfillmentItem : ships
```

Supporting: `Notification`، `AuditLog`، `IdempotencyRecord`، `TenantSequence`. لا يوجد `TenantSettings` (ADR-027).

## Constraints
| الجدول | القيد |
|---|---|
| Product | `UNIQUE (TenantId, Sku)` |
| TenantMembership | `UNIQUE (TenantId, UserId)` |
| Role | `UNIQUE (TenantId, NormalizedName)` |
| InventoryBalance | `UNIQUE (TenantId, WarehouseId, ProductId)` |
| InventoryBalance | `CHECK OnHand >= 0 AND Reserved >= 0 AND Reserved <= OnHand` |
| PurchaseOrderItem | `CHECK Received + Cancelled <= Ordered` |
| SalesOrderItem | `CHECK Fulfilled + Cancelled <= Ordered` |
| Orders | `UNIQUE (TenantId, OrderNumber)` |
| IdempotencyRecord | `UNIQUE (TenantId, UserId, Operation, Key)` |

## Concurrency
- تعديل الأرصدة بـ `atomic conditional update` يشمل `TenantId` والشرط، مع فحص عدد الصفوف.
- ترتيب ثابت `(WarehouseId, ProductId)` لتقليل `deadlocks`، و`retry` محدود للـ transaction كاملة.
- `rowversion` لتعديل الأوامر والبيانات الأساسية.
- ملاحظة: `ExecuteUpdate` يتخطى `SaveChanges` interceptors، فالـ audit والحركة تُكتب صراحةً.

## Source of Truth
- `StockMovement` هو التاريخ، و`InventoryBalance` قيمة محسوبة تتحدث في نفس الـ transaction.
- `StockReservation` تفصيل `ReservedQuantity`، ويتحدثان معًا. نضيف test للمطابقة.
