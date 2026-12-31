# DATABASE — تصميم مبدئي (Draft)

> يُعتمد نهائيًا في Phase 1. لا Migrations قبل ذلك.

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
  TenantMembership ||--o{ MembershipRole : gets
  Role ||--o{ MembershipRole : in
  Role ||--o{ RolePermission : grants
  Permission ||--o{ RolePermission : in
  AppUser ||--o{ UserSession : opens
  UserSession ||--o{ RefreshToken : rotates
```

`AppUser` و`Permission` عالميان. **لا نستخدم** `AspNetRoles` للأدوار الخاصة بالشركات؛ Identity للحسابات فقط.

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

Supporting: `Notification`، `AuditLog`، `IdempotencyRecord`، `TenantSequence`، `TenantSettings`.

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
