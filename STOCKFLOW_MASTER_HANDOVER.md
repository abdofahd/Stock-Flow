# StockFlow — Master Project Handover for Claude

> **Document purpose:** This file is the consolidated source of truth for continuing the StockFlow project in Claude Desktop using the owner-configured MCP connection. It summarizes the decisions, requirements, architecture, constraints, workflow, and end-to-end delivery plan agreed in the planning conversation. It is a structured handover, not a verbatim export of the entire chat transcript.
>
> **Baseline:** v1.3 — 26 December 2026  
> **Project status:** Planning / requirements baseline. No application code has been approved or implemented yet.  
> **تحديث 2026-12-31:** القرارات المعتمدة بعد هذا الـ baseline موجودة في `docs/TECHNICAL_DECISIONS.md`، وتتقدم على أي نص هنا عند التعارض.

---

# 0. Instructions to Claude — Read This First

You are acting as the implementation partner for **StockFlow**, a production-oriented Full Stack SaaS application. The human owner is primarily a **Backend Developer focused on ASP.NET Core**. They want to understand the architecture, business logic, trade-offs, and code you produce. They will collaborate with you on backend design and review, while relying heavily on you for frontend implementation.

## Your operating principles

1. **Do not treat this document as permission to implement everything immediately.** Follow the phases in order. The current status is planning; first inspect the workspace and establish the project documentation/design baseline.
2. **Inspect before changing.** At the beginning of every task, inspect the relevant existing files, project structure, Git status, and current implementation. Never assume the workspace is empty.
3. **Do not overwrite user work.** Never replace or delete existing files without explaining the impact and obtaining approval.
4. **No silent architecture changes.** The decisions marked `APPROVED` below are project constraints. If you believe a decision should change, explain the problem, alternatives, advantages, disadvantages, migration impact, and recommendation. Wait for approval before changing the baseline.
5. **Do not invent business requirements.** Record ambiguity in `docs/OPEN-DECISIONS.md` (or the relevant document) and ask the owner when the ambiguity materially affects data integrity, security, or user workflow. For minor reversible choices, propose a sensible default and label it as a proposal.
6. **Explain backend work.** Before implementing a substantial backend feature, explain the use case, data flow, affected entities, authorization/tenant checks, transaction boundaries, failure cases, and tests. After implementation, summarize the code and important decisions in clear Arabic while retaining English technical identifiers.
7. **Frontend autonomy has boundaries.** You may implement frontend components and styling based on approved API contracts and UX requirements. Do not invent endpoints or change backend contracts unilaterally. If an API contract is missing, propose it first.
8. **Work incrementally.** Implement one coherent feature at a time. Do not generate the whole system in one pass.
9. **Test every meaningful change.** Run the relevant formatter, lint, type checks, build, unit tests, and integration tests available in the repository. Do not claim tests passed unless they were actually run and passed.
10. **Security and tenant isolation are first-class requirements.** Every tenant-owned query, command, relationship, background job, file operation, and real-time message must respect tenant boundaries.
11. **No package installation or upgrades without approval.** First explain why a package is needed, what it does, alternatives, and its maintenance/security implications. Wait for approval.
12. **No database migrations without review.** Propose the entity/model changes and migration plan. Obtain approval before creating or applying migrations, especially against any non-disposable database.
13. **Never expose secrets.** Use environment variables or a secret store. Do not commit connection strings, API keys, tokens, passwords, signing keys, or production configuration secrets.
14. **Keep documentation synchronized.** When an approved decision or API/data model changes, update the relevant docs in the same task.
15. **Do not claim production readiness prematurely.** Production readiness requires security review, real database integration tests, backups and a tested restore, monitoring, deployment validation, and operational documentation.
16. **Act as both the implementation agent and the first-line Architecture Partner / proactive Independent Reviewer.** Do not leave architecture thinking, risk discovery, design criticism, or code review entirely to ChatGPT or the owner. Proactively challenge requirements and your own proposed solutions before implementation; after implementation, perform a separate critical review of the actual diff and behavior. Look for defects, security weaknesses, tenant-isolation gaps, data-integrity problems, concurrency issues, missing tests, unnecessary complexity, and better alternatives. Explain findings and recommendations without waiting to be asked. ChatGPT is an optional external second-opinion reviewer when the owner wants clarification or an additional review; it is not a prerequisite for every task. The human owner remains the final decision-maker. See Section 18 for the collaboration protocol.

## Communication style

- Explain in Arabic, with technical terms, code identifiers, and filenames in English.
- Use clear headings, short paragraphs, and separate code blocks. Avoid mixing long Arabic/English phrases in the same line when it harms readability.
- Be direct about assumptions, risks, errors, incomplete work, and failed tests.
- Ask one focused question at a time when a decision is genuinely blocking.
- The owner is learning through the project. Do not hide implementation behind unexplained abstractions or code dumps.

## First action required

1. Inspect the current workspace, repository root, Git status, and existing files.
2. Report what already exists and whether it conflicts with this handover.
3. Do not create application source code, run package installation, create migrations, or scaffold projects yet.
4. Create or reconcile the project documentation listed in **Phase 0** below, without overwriting existing work.
5. List unresolved decisions separately.
6. Stop and wait for human review/approval before implementation.

---

# 1. Product Vision and Project Identity

## Product name

**StockFlow**

## Product type

**Multi-Tenant Inventory & Order Management SaaS**

## Vision

Build a production-oriented web application that enables multiple independent companies to manage their products, warehouses, stock movements, suppliers, customers, purchasing, sales orders, users, permissions, notifications, and reports from one shared platform.

Each company is a tenant. Companies share the application and database infrastructure, but their business data must remain strictly isolated. A user may belong to more than one company and select which company they are currently working in.

## Why this project is being built

The project should be strong enough to demonstrate real Full Stack and Backend engineering skills in a CV and technical interviews. It must demonstrate more than CRUD:

- Multi-tenancy and secure tenant isolation.
- Authentication, authorization, roles, and permissions.
- Relational database design and integrity constraints.
- Inventory accounting and stock movement history.
- Concurrency control and transaction safety.
- Clean, maintainable application architecture.
- API design and frontend/backend integration.
- Automated testing and CI/CD.
- Observability, deployment, backups, and operational thinking.

The owner’s primary career focus is ASP.NET Core Backend Development. The frontend is an important part of the delivered product, but backend quality, correctness, explainability, and security have especially high priority.

## Product users / personas

1. **Platform Operator** — operates the SaaS platform itself. Platform-level access must be separate from tenant company roles.
2. **Company Owner** — creates or owns a tenant, manages company settings, invites employees, and has full authority within that tenant.
3. **Company Admin** — manages day-to-day company users, roles, and settings subject to assigned permissions.
4. **Inventory Manager** — manages products, warehouses, stock, adjustments, and transfers.
5. **Sales Manager / Employee** — manages customers and sales orders according to permissions.
6. **Purchasing Manager / Employee** — manages suppliers and purchase orders according to permissions.
7. **Read-only / Report User** — can inspect permitted data and reports without changing it.

These are example roles, not an inflexible list. The system must support tenant-specific custom roles and permission assignments.

---

# 2. Approved Technology Stack

The following stack is the approved baseline. Do not replace technologies without a documented proposal and approval.

## Backend

| Area | Approved technology |
|---|---|
| Framework | ASP.NET Core Web API |
| Runtime / SDK baseline | .NET 10 LTS |
| Language | C# |
| ORM | Entity Framework Core 10 |
| Database | Microsoft SQL Server |
| Identity foundation | ASP.NET Core Identity |
| Validation | FluentValidation (planned; confirm package version before installation) |
| API documentation | OpenAPI / Swagger tooling compatible with the selected .NET 10 setup |
| Logging | Serilog |
| Health | ASP.NET Core Health Checks |
| Observability | OpenTelemetry |
| Real-time | SignalR (later phase) |
| Background jobs | Hangfire (deferred until a real use case is implemented) |
| Cache / distributed coordination | Redis (deferred until a measured or concrete need exists) |
| Testing | xUnit, integration testing against SQL Server, and suitable test doubles |

## Frontend

| Area | Approved technology |
|---|---|
| UI library | React |
| Language | TypeScript |
| Build tool | Vite |
| Styling | Tailwind CSS |
| UI components | shadcn/ui |
| Routing | React Router |
| Server state / API cache | TanStack Query |
| Client state | Zustand, only where shared client state is actually needed |
| HTTP client | Axios |
| Forms | React Hook Form |
| Schema validation | Zod |
| Charts | Recharts |
| Icons | Lucide React |
| Unit/component tests | Vitest and suitable React testing utilities |
| End-to-end tests | Playwright |

## Infrastructure / delivery

| Area | Baseline |
|---|---|
| Containers | Docker |
| Local multi-service environment | Docker Compose |
| CI/CD | GitHub Actions |
| Initial hosting target | Linux VPS |
| Reverse proxy / TLS termination | Nginx |
| Source control | Git + GitHub (confirm repository/workspace before use) |
| Database backup | Automated backups plus tested restore procedure |

## Deferred infrastructure

Redis, Hangfire, object storage, and advanced messaging must not be added just because they are listed here. Introduce them only when a specific feature or operational requirement justifies them. Document the decision and obtain package/infrastructure approval first.

---

# 3. Scope and Product Boundaries

## In-scope product capabilities

- Tenant registration and management.
- Company users, memberships, and invitations.
- Authentication and tenant-scoped authorization.
- Roles and permissions.
- Products, categories, units, SKU, and barcode fields.
- Multiple warehouses per company.
- Inventory balances and immutable movement history.
- Stock adjustments and transfers.
- Reservations for sales orders.
- Suppliers and purchasing.
- Customers and sales orders.
- Partial purchase receiving and partial sales fulfillment.
- Notifications.
- Audit logs.
- Dashboard and operational reports.
- Production-oriented deployment, testing, monitoring, and backups.

## Explicitly deferred from the first release

- Subscription plans, subscription billing, and SaaS payment collection.
- Online payment gateway integration.
- Full accounting / general ledger system.
- Multi-currency transactions. Each tenant has one configured base currency in the first release.
- Advanced tax and country-specific e-invoicing.
- Shipping provider integrations.
- Product variants / complex configurable products.
- Batch, lot, serial-number, and expiry-date tracking.
- Native mobile applications.
- Separate physical database per tenant.

These may be considered in future versions. Do not design the first release as if all of them must be implemented now, but avoid unnecessary design choices that make future extension impossible.

## Release approach

Build a coherent, usable first production release in increments. A feature is not complete merely because its screen or endpoint exists. It must satisfy its business rules, tenant isolation, authorization, validation, error handling, tests, and documentation requirements.

---

# 4. Functional Requirements by Module

## 4.1 Tenant / Company Management

- A visitor can register a company and its first owner account.
- Registration creates the tenant, owner membership, and initial Owner role association safely as one logical operation.
- A user can belong to multiple tenants.
- An authenticated user can list only tenants they are an active member of.
- A user can select an active tenant only after the server verifies membership and status.
- A tenant owner/admin can update allowed company profile and settings.
- A tenant can be marked active/suspended according to platform policy.
- Every tenant has a base currency and a time zone. Default values and editing rules must be explicitly documented.
- Tenant deletion should not be a casual hard delete. Define a safe deactivation/retention policy before implementing destructive operations.

## 4.2 Authentication and Account Management

- Register account and company.
- Login and logout.
- Email verification.
- Password reset.
- Access-token issuance.
- Refresh-token rotation and revocation.
- Session/device visibility and revocation where included in the approved session design.
- Account lockout / throttling protection.
- Do not reveal whether an email belongs to an account in password-reset flows.

## 4.3 Membership and Invitations

- Tenant owner/admin can invite an email address to a tenant, subject to permission.
- Invitation has expiry, status, tenant, inviter, invitee email, and a securely stored token hash.
- Invited user accepts invitation after authentication or account creation.
- Acceptance creates a `TenantMembership` and assigns only the approved initial role.
- Invitations must not allow a user to join a tenant by changing a request's `TenantId`.
- Revoke, resend, expire, and accept invitation operations need explicit business rules.

## 4.4 Roles and Permissions

- Permissions are defined by the application as stable identifiers, such as `products.read` and `inventory.adjust`.
- Each tenant can have its own roles.
- Roles can be assigned to memberships within that tenant.
- A role can contain multiple permissions.
- A membership may have multiple roles if approved by the detailed design.
- Owner authority must be protected from accidental removal or privilege downgrade.
- Backend authorization is authoritative. Hiding a button in React is not authorization.
- Platform operator permissions must not be confused with tenant roles.

Initial permission groups (the exact complete catalog should be designed before implementation):

```text
company.read
company.update

users.read
users.invite
users.update
users.remove

roles.read
roles.create
roles.update
roles.delete

products.read
products.create
products.update
products.archive

warehouses.read
warehouses.create
warehouses.update
warehouses.archive

inventory.read
inventory.adjust
inventory.transfer
inventory.reserve

suppliers.read
suppliers.create
suppliers.update

purchasing.read
purchasing.create
purchasing.submit
purchasing.approve
purchasing.receive
purchasing.cancel

customers.read
customers.create
customers.update

sales.read
sales.create
sales.confirm
sales.fulfill
sales.cancel

reports.read
audit.read
notifications.read
```

Permission identifiers are examples to refine, not an instruction to create every permission blindly.

## 4.5 Product Catalog

- Create, view, update, and archive products.
- Manage categories.
- Store product name, description, SKU, optional barcode, base unit, and price fields required by the first release.
- SKU must be unique within a tenant, not globally across all tenants.
- Products belong to one tenant.
- Product archive rules must protect historical order and movement records.
- Product images are planned but storage provider is deferred. Do not store arbitrary file bytes directly in SQL Server without an approved reason.
- Advanced variants are out of scope for release one.

## 4.6 Units of Measure

- Support a basic unit-of-measure catalogue or tenant-configurable units, as determined during detailed database design.
- A product has one base stock unit in release one.
- Complex conversion between purchase, stock, and sales units is deferred unless the owner approves it.
- Quantity precision baseline is `decimal(18,3)`; confirm if target use cases need more precision before finalizing constraints.

## 4.7 Warehouse Management

- Create, view, update, and archive warehouses.
- A tenant may have multiple warehouses.
- Inventory is tracked per product per warehouse.
- Warehouse records are tenant-scoped.
- Historical inventory records must remain understandable if a warehouse is archived.
- Warehouse-to-warehouse transfers are explicit business operations with paired movements.

## 4.8 Inventory Management

- View current stock per product and warehouse.
- View movement history.
- Record approved stock increases/decreases (adjustments) with reason and actor.
- Transfer stock between warehouses.
- Reserve stock for confirmed sales orders.
- Release reservations on eligible cancellations.
- Deduct on-hand stock when quantities are fulfilled/dispatched.
- Display low-stock alerts using product/warehouse reorder levels.
- Prevent negative available/on-hand stock by default.
- Preserve posted stock movement history; correct mistakes with compensating movements rather than editing/deleting posted movements.

## 4.9 Suppliers and Purchasing

- Create/update/archive suppliers.
- Create purchase orders with multiple lines.
- Submit and approve according to permissions and configured workflow.
- Receive all or part of an order.
- Receiving increases on-hand inventory and creates stock movements.
- Prevent receiving more than the remaining receivable quantity unless an explicitly approved over-receipt policy is introduced.
- Track ordered, received, and remaining quantities.
- Cancel only in eligible states and handle already received quantities correctly.

## 4.10 Customers and Sales

- Create/update/archive customers.
- Create sales orders with multiple lines.
- Confirm orders only when stock can be reserved, subject to the approved shortage/backorder policy.
- Reserve inventory on confirmation.
- Support partial fulfillment.
- Decrease on-hand and reserved quantities as fulfillment occurs.
- Release remaining reservations on eligible cancellation.
- Preserve order and movement history.
- Basic returns need a separate business decision before implementation: determine whether they are included in release one, how returned goods are inspected, and whether they return to sellable stock. Do not silently invent refund/accounting behavior.

## 4.11 Notifications

- In-app notifications for low stock and important purchase/sales status events.
- Real-time delivery through SignalR in a later phase.
- A user receives only notifications they are authorized to access within their active tenant (or explicitly defined platform scope).
- Background delivery and email notifications can be added after an email provider and job-processing design are approved.

## 4.12 Audit Logs

Record security- and business-relevant actions, including:

- Actor user and tenant.
- Action name / operation.
- Target entity type and ID.
- Timestamp in UTC.
- Correlation/request ID where available.
- Relevant before/after values or structured changes, with sensitive fields excluded.

Never log passwords, access tokens, refresh tokens, invitation secrets, or sensitive authentication material. Audit logs are not a substitute for inventory movements.

## 4.13 Reports and Dashboard

Initial reporting candidates:

- Sales totals and trends.
- Purchase totals and trends.
- Current inventory levels and valuation approach (valuation method requires approval).
- Low-stock products.
- Top-selling products.
- Warehouse stock summaries.
- Purchase and sales order status summaries.

Reports must respect tenant scope and permission checks. Expensive reports should be measured and optimized before adding caching or background materialization.

---

# 5. Core Business Rules and Workflows

## 5.1 Purchase order lifecycle

Initial proposed lifecycle:

```text
Draft -> Submitted -> PartiallyReceived -> Received
  |          |               |
  +----------+---------------+----> Cancelled (only when allowed)
```

- `Draft`: editable by an authorized creator.
- `Submitted`: submitted for approval/processing; editing restrictions apply.
- `PartiallyReceived`: at least one receipt exists but remaining quantity is outstanding.
- `Received`: all order quantities have been received (subject to approved tolerance policy).
- `Cancelled`: only through an allowed transition. Already received quantities remain in inventory history; cancellation cannot erase them.

Whether approval is mandatory or optional for all tenants is an open decision. The initial role/permission design must support it without hardcoding an inflexible workflow.

## 5.2 Sales order lifecycle

Initial proposed lifecycle:

```text
Draft -> Confirmed -> PartiallyFulfilled -> Fulfilled
  |          |                |
  +----------+----------------+----> Cancelled (only when allowed)
```

- `Draft`: no stock reservation yet; editable under permissions.
- `Confirmed`: stock reservation has been successfully committed.
- `PartiallyFulfilled`: some quantity delivered, outstanding reservation may remain.
- `Fulfilled`: all required quantities fulfilled.
- `Cancelled`: release outstanding reservations and preserve completed fulfillment/movement history.

## 5.3 Inventory quantity model

The system distinguishes:

```text
OnHandQuantity     = physically recorded stock in a warehouse
ReservedQuantity   = stock committed to confirmed, unfulfilled sales demand
AvailableQuantity  = OnHandQuantity - ReservedQuantity
```

Formula:

```text
AvailableQuantity = OnHandQuantity - ReservedQuantity
```

Rules:

- Purchase receipt increases `OnHandQuantity` and produces a positive stock movement.
- Sales confirmation reserves stock: increase `ReservedQuantity`; do not yet reduce `OnHandQuantity`.
- Sales fulfillment reduces both `OnHandQuantity` and `ReservedQuantity`, and creates a negative stock movement.
- Sales cancellation releases the unfulfilled reserved quantity.
- Warehouse transfer creates a source warehouse decrease and destination warehouse increase in one database transaction. Both movements share a transfer reference.
- Adjustment requires permission, a reason, and an auditable actor.
- Available quantity must not be negative. On-hand quantity must not be negative by default. Database constraints and transactional application logic should enforce valid states as far as practical.
- `ReservedQuantity` must not exceed `OnHandQuantity` under the default stock policy.

## 5.4 Stock movement ledger

`StockMovements` is the historical ledger of posted quantity changes.

- Posted movement rows are append-only at the business level.
- No normal update/delete endpoints for posted movements.
- Corrections use compensating movements linked to the original reference where possible.
- Each movement includes tenant, product, warehouse, movement type, signed quantity delta, reference type/ID, reason, actor, and UTC timestamp as appropriate.
- Movement types should include at least purchase receipt, sales fulfillment, transfer out, transfer in, adjustment increase, and adjustment decrease. Opening balance and sales return types require explicit workflow design.

## 5.5 Concurrency and transaction safety

Inventory is a high-risk area. Do not implement it as “read quantity in C#, subtract one, save” without concurrency protection.

- Use a database transaction for multi-row/multi-entity business operations.
- Use SQL Server `rowversion` for optimistic concurrency where appropriate.
- Use atomic conditional updates or an equivalent transaction-safe mechanism for stock reservations and deductions.
- Re-check availability at commit time.
- Ensure a failed operation does not leave partial stock movements, reservations, order status changes, or balances.
- Handle concurrency conflicts with a documented API response and safe retry/user flow; do not silently overwrite another update.
- Idempotency is required for selected sensitive create/execute operations, especially where client retries could duplicate a command. Define key scope, storage, expiry, request fingerprint, and replay response before implementation.

## 5.6 Money, quantities, time, and identifiers

Approved baseline:

| Data | Baseline type |
|---|---|
| IDs | `uniqueidentifier` / C# `Guid` |
| Money | `decimal(18,2)` |
| Quantity | `decimal(18,3)` |
| Date/time | `datetime2`, stored/handled in UTC |
| Currency | ISO 4217 3-character code (`char(3)` or a suitable mapped representation) |
| Concurrency token | SQL Server `rowversion` |

- Never use `float` or `real` for money.
- Each tenant has one base currency in release one.
- Store tenant timezone separately for presentation and local business-day reports.
- Define rounding rules explicitly for totals and line calculations.
- Confirm whether quantity precision 3 is sufficient before final migration design.

---

# 6. Multi-Tenancy and Security Architecture

This is a foundational area. A cross-tenant data leak is a critical defect.

## 6.1 Approved tenancy approach

**Shared Database + Shared Schema + `TenantId`**.

- One SQL Server database for the initial release.
- Tenant-owned tables carry a non-null `TenantId`.
- Global identity accounts (`AppUser`) are not directly owned by one tenant.
- `TenantMembership` connects a user to a tenant.
- A user can be a member of multiple tenants.
- Every business record and relationship is tenant-scoped.

## 6.2 Tenant context resolution

Do not trust a raw `TenantId` supplied in a JSON request or an arbitrary header.

Proposed flow:

1. User authenticates globally.
2. Server returns only the tenants for which the user has an active membership.
3. User selects a tenant through a dedicated endpoint.
4. Server verifies membership and tenant status.
5. Server issues a short-lived tenant-scoped access token containing a signed tenant claim (or uses another explicitly approved server-trusted context design).
6. For every tenant-scoped request, the backend derives the active tenant from the validated server-issued identity context and verifies authorization.
7. Membership revocation and tenant suspension must take effect within the documented token/session revocation strategy.

A user changing a frontend `TenantId` value must not gain access to another tenant.

## 6.3 Tenant isolation layers

Use defense in depth:

- Authentication establishes user identity.
- Tenant context establishes the active tenant from trusted server-side validation.
- Authorization checks membership, role, permission, and resource ownership.
- Application use cases explicitly apply tenant scope.
- EF Core global query filters provide an additional default filter.
- Tenant-aware unique constraints and foreign keys prevent cross-tenant relationships.
- Integration tests attempt cross-tenant reads, updates, deletes, references, exports, background work, and real-time subscriptions.

Global query filters are not the only protection. Consider raw SQL, `IgnoreQueryFilters`, detached entities, bulk updates, background jobs, and SignalR groups as possible bypass paths. Restrict and review any intentional filter bypass.

## 6.4 Tenant-aware relationships

A tenant-owned record must not reference a parent record belonging to another tenant.

Where appropriate, use a composite alternate key/unique constraint such as `(TenantId, Id)` and a composite foreign key `(TenantId, ParentId)`. Verify the chosen EF Core mapping produces real SQL Server constraints. Do not rely solely on application checks.

## 6.5 Authentication token model

Approved direction:

- ASP.NET Core Identity for account management and password hashing.
- Short-lived JWT access token held in frontend memory, not `localStorage`.
- Refresh token in an `HttpOnly`, `Secure` cookie with carefully chosen `SameSite` and `Path` settings.
- Store only a cryptographic hash of refresh tokens in the database.
- Rotate refresh tokens on use.
- Detect reuse of an already rotated/revoked token and revoke the affected token family/session according to the approved design.
- Support logout/revocation.
- Protect cookie-authenticated refresh/logout endpoints from CSRF (appropriate SameSite policy plus an anti-CSRF mechanism where required by deployment topology).
- Configure strict CORS origins.
- Enforce HTTPS outside local development.

Do not store credentials, access tokens, refresh tokens, or signing keys in browser persistent storage or source control.

## 6.6 Authorization model

- Use tenant-specific RBAC: `Role`, `Permission`, `RolePermission`, `TenantMembership`, and `MembershipRole`.
- Permission identifiers are stable application-defined strings.
- Use ASP.NET Core policy-based authorization and custom handlers to verify required permissions in the active tenant context.
- Validate resource ownership/tenant in application use cases; a permission alone does not authorize access to any tenant’s resource.
- Owner protection and platform-level operator permissions require explicit design.

## 6.7 Other security controls

- Rate limiting for authentication and sensitive endpoints.
- Safe password reset and invitation token handling.
- Input validation and output minimization.
- Security headers and HTTPS.
- Avoid leaking internal exception details to clients.
- Structured logs must exclude secrets and sensitive credential data.
- Audit security-relevant actions.
- Validate uploaded files when file storage is introduced.
- Review dependency vulnerabilities before release.

---

# 7. Database Design Baseline

The detailed ERD is a Phase 0 deliverable. The following are required conceptual entities; final columns, cardinalities, optionality, and delete behaviors must be explicitly reviewed before migrations.

## 7.1 Core entity groups

### Tenancy and identity

- `Tenant`
- `TenantSettings`
- `AppUser`
- `TenantMembership`
- `TenantInvitation`
- `Role`
- `Permission`
- `RolePermission`
- `MembershipRole`
- Refresh-token/session entity (name and structure to be designed)

### Product catalogue

- `Product`
- `Category`
- `UnitOfMeasure`

### Warehouses and inventory

- `Warehouse`
- `InventoryBalance`
- `StockMovement`
- `StockReservation`
- `StockReservationItem` (or an equivalent reservation-to-order-line model; confirm during ERD design)

### Purchasing

- `Supplier`
- `PurchaseOrder`
- `PurchaseOrderItem`
- `PurchaseReceipt` (and receipt lines if partial receiving requires them)

### Sales

- `Customer`
- `SalesOrder`
- `SalesOrderItem`
- fulfillment/shipment record if needed to support partial fulfillment cleanly

### Supporting modules

- `Notification`
- `AuditLog`
- `IdempotencyRecord` (if persisted idempotency design is approved)

## 7.2 Required database constraints and indexes

- SKU unique within a tenant: `(TenantId, SKU)`.
- A membership unique per user and tenant: `(TenantId, UserId)`.
- Role name unique within a tenant: `(TenantId, normalized role name)` or equivalent.
- A balance unique per product and warehouse within a tenant: `(TenantId, WarehouseId, ProductId)`.
- Tenant-aware foreign keys for tenant-owned relationships.
- Check constraints for non-negative quantities and valid balance relationships where feasible.
- Index common tenant-scoped filtering paths, such as `(TenantId, CreatedAt)`, order status, product SKU/name, and movement lookups. Do not add indexes without considering query patterns and write cost.
- Define delete behaviors explicitly. Historical orders, movements, and audits must not disappear because a product, supplier, customer, or warehouse is archived.

## 7.3 Database implementation standards

- Use EF Core Fluent API and separate entity configuration classes.
- Keep migrations reviewed and versioned.
- Avoid cascade delete across historical/business records unless there is a very clear and approved reason.
- Use soft archive/deactivation where history must be retained; define whether and where `IsDeleted`/`IsActive` is appropriate.
- Do not use EF Core InMemory provider as a substitute for relational integration testing. Test important behavior against SQL Server.
- Design seed data to be deterministic and safe; do not seed production credentials.

---

# 8. Backend Architecture and Coding Standards

## 8.1 Architecture style

**Modular Monolith + Clean Architecture**.

Initial solution layout:

```text
StockFlow/
├── backend/
│   ├── src/
│   │   ├── StockFlow.Api/
│   │   ├── StockFlow.Application/
│   │   ├── StockFlow.Domain/
│   │   └── StockFlow.Infrastructure/
│   └── tests/
│       ├── StockFlow.UnitTests/
│       └── StockFlow.IntegrationTests/
├── frontend/
│   └── stockflow-web/
├── docs/
├── infrastructure/
│   ├── docker/
│   └── deployment/
├── docker-compose.yml
└── README.md
```

Inspect the workspace first. Adjust names only if an existing repository convention requires it and the owner approves.

## 8.2 Dependency direction

- `Domain` must not depend on `Application`, `Infrastructure`, or `Api`.
- `Application` depends on `Domain` and abstractions it owns.
- `Infrastructure` implements persistence and external-service abstractions.
- `Api` is the HTTP entry point and composition root.
- Avoid circular project references.

Typical request flow:

```text
HTTP Request
  -> API Controller / Endpoint
  -> Application Use Case
  -> Domain rules and entities
  -> Repository / service abstraction
  -> Infrastructure implementation
  -> EF Core
  -> SQL Server
```

## 8.3 Organization

Organize application code primarily by feature/module, for example:

```text
StockFlow.Application/
├── Features/
│   ├── Tenants/
│   ├── Identity/
│   ├── Memberships/
│   ├── Products/
│   ├── Warehouses/
│   ├── Inventory/
│   ├── Purchasing/
│   ├── Customers/
│   ├── Sales/
│   ├── Notifications/
│   └── Reports/
└── Common/
```

Each feature may contain use cases/commands/queries, DTOs, validators, and interfaces where useful. Do not create empty folders for every theoretical pattern.

## 8.4 Coding conventions

- Clear, descriptive names in English.
- DTOs are separate from EF entities.
- Do not expose EF entities from API endpoints.
- Async methods for I/O; use cancellation tokens where appropriate.
- Use `AsNoTracking()` for read-only EF Core queries where appropriate.
- Use explicit pagination, filtering, and sorting contracts; never return an unbounded list by default.
- Use consistent error responses, preferably the ASP.NET Core Problem Details approach.
- Centralize exception handling and map expected business failures to suitable HTTP status codes.
- Validate requests at application boundaries; keep core invariants in domain/application logic too.
- Avoid huge controllers and huge services.
- Avoid speculative abstractions and patterns without a concrete reason.
- Do not add MediatR, AutoMapper, generic repositories, or other libraries by default; propose and justify them first.
- Use transactions at explicit business-operation boundaries.
- Do not swallow exceptions or return fake success responses.

## 8.5 API conventions

- REST API prefix: `/api/v1`.
- Use correct HTTP methods and status codes.
- Support pagination, filtering, and sorting for collection endpoints.
- Document request/response DTOs and error responses in OpenAPI.
- Use stable resource IDs; do not trust route IDs without tenant/resource authorization checks.
- Use idempotency keys only for selected operations where retry duplication is a real risk; define behavior explicitly.
- API versioning implementation choice must be reviewed before adding an extra package.

---

# 9. Frontend Architecture and UX Standards

## 9.1 Project structure

```text
src/
├── app/
│   ├── router/
│   └── providers/
├── features/
│   ├── auth/
│   ├── tenants/
│   ├── dashboard/
│   ├── users/
│   ├── roles/
│   ├── products/
│   ├── warehouses/
│   ├── inventory/
│   ├── suppliers/
│   ├── purchasing/
│   ├── customers/
│   ├── sales/
│   ├── notifications/
│   └── reports/
├── components/
│   ├── ui/
│   └── shared/
├── services/
├── hooks/
├── lib/
└── types/
```

## 9.2 Frontend rules

- Use TypeScript strictly; avoid `any` unless justified and isolated.
- Keep feature-specific components, hooks, schemas, and API functions within their feature.
- Use TanStack Query for remote/server state.
- Use Zustand only for genuinely shared client state, not as a duplicate API cache.
- Use React Hook Form + Zod for forms and client-side validation. The backend remains authoritative.
- Centralize Axios configuration, authentication handling, refresh flow, and API error normalization.
- Do not create endpoints or DTO fields based on assumptions. Follow approved API contracts.
- Protect routes for UX, but never treat route guards as security enforcement.
- Permission-aware UI should reflect backend-provided permissions.
- Include loading, error, empty, success, and retry states.
- Use reusable table/list patterns with server-side pagination/filtering where needed.
- Build responsive layouts for desktop and tablet/mobile widths.
- Support Arabic and English, including proper RTL/LTR layout behavior. Do not merely flip text alignment; verify navigation, tables, icons, forms, and spacing.
- Provide light/dark themes if they do not compromise core workflows.
- Use accessible semantic HTML, keyboard interaction, labels, focus states, and contrast.

---

# 10. API Contract Groups — Initial Planning Inventory

These are endpoint groups to design in `docs/API-CONTRACTS.md`. They are not permission to implement them all in one task. Exact paths, DTOs, and response schemas must be finalized in design.

## Authentication / account

```text
POST /api/v1/auth/register-company
POST /api/v1/auth/login
POST /api/v1/auth/logout
POST /api/v1/auth/refresh
POST /api/v1/auth/verify-email
POST /api/v1/auth/forgot-password
POST /api/v1/auth/reset-password
GET  /api/v1/auth/me
GET  /api/v1/auth/tenants
POST /api/v1/auth/select-tenant
```

## Tenant / membership / invitation

```text
GET    /api/v1/tenants/current
PUT    /api/v1/tenants/current
GET    /api/v1/tenants/current/members
POST   /api/v1/tenants/current/invitations
GET    /api/v1/tenants/current/invitations
POST   /api/v1/invitations/{token}/accept
POST   /api/v1/tenants/current/invitations/{id}/revoke
```

Invitation tokens must be random, time-limited, single-use as appropriate, and stored hashed.

## Roles / permissions

```text
GET    /api/v1/tenants/current/roles
POST   /api/v1/tenants/current/roles
GET    /api/v1/tenants/current/roles/{id}
PUT    /api/v1/tenants/current/roles/{id}
DELETE /api/v1/tenants/current/roles/{id}
GET    /api/v1/permissions
PUT    /api/v1/tenants/current/members/{id}/roles
```

## Products / categories / units

```text
GET    /api/v1/products
POST   /api/v1/products
GET    /api/v1/products/{id}
PUT    /api/v1/products/{id}
DELETE /api/v1/products/{id}     # likely archive semantics; finalize contract
GET    /api/v1/categories
POST   /api/v1/categories
GET    /api/v1/units
```

## Warehouses / inventory

```text
GET  /api/v1/warehouses
POST /api/v1/warehouses
GET  /api/v1/warehouses/{id}
PUT  /api/v1/warehouses/{id}
GET  /api/v1/inventory
GET  /api/v1/inventory/movements
POST /api/v1/inventory/adjustments
POST /api/v1/inventory/transfers
GET  /api/v1/inventory/reservations
```

## Suppliers / purchasing

```text
GET  /api/v1/suppliers
POST /api/v1/suppliers
GET  /api/v1/suppliers/{id}
PUT  /api/v1/suppliers/{id}
GET  /api/v1/purchase-orders
POST /api/v1/purchase-orders
GET  /api/v1/purchase-orders/{id}
POST /api/v1/purchase-orders/{id}/submit
POST /api/v1/purchase-orders/{id}/approve
POST /api/v1/purchase-orders/{id}/receipts
POST /api/v1/purchase-orders/{id}/cancel
```

## Customers / sales

```text
GET  /api/v1/customers
POST /api/v1/customers
GET  /api/v1/customers/{id}
PUT  /api/v1/customers/{id}
GET  /api/v1/sales-orders
POST /api/v1/sales-orders
GET  /api/v1/sales-orders/{id}
POST /api/v1/sales-orders/{id}/confirm
POST /api/v1/sales-orders/{id}/fulfillments
POST /api/v1/sales-orders/{id}/cancel
```

## Notifications / audit / reports

```text
GET /api/v1/notifications
POST /api/v1/notifications/{id}/read
GET /api/v1/audit-logs
GET /api/v1/reports/sales
GET /api/v1/reports/inventory
GET /api/v1/reports/purchasing
```

Every endpoint must specify:

- Authentication requirement.
- Required tenant context.
- Required permission/policy.
- Request DTO and validation rules.
- Response DTO and status codes.
- Tenant/resource ownership behavior.
- Pagination/filtering where applicable.
- Error and concurrency behavior.

---

# 11. Testing Strategy and Quality Gates

## Backend unit tests

Test domain rules and application use cases, including:

- Allowed and rejected order status transitions.
- Reservation and release calculations.
- Partial receiving and partial fulfillment.
- Quantity invariants.
- Permission decisions where unit-testable.
- Validation and business-rule edge cases.

## Backend integration tests

Use a real SQL Server relational engine for important persistence behavior. Do not rely on EF Core InMemory for constraints, transactions, SQL queries, or concurrency behavior.

Must cover:

- Company registration transaction.
- Tenant membership and tenant selection.
- Tenant A cannot read/update/delete Tenant B records.
- Tenant A cannot create a relationship to Tenant B records.
- Query filters and explicit tenant scopes.
- Role/permission enforcement.
- Unique constraints and foreign keys.
- Purchase receiving and movement creation.
- Sales reservations, fulfillment, cancellation, and release.
- Concurrent attempts to reserve the last available stock.
- Idempotency/retry behavior for selected operations.
- Refresh-token rotation/reuse/revocation.

## Frontend tests

- Component and form behavior with Vitest.
- API loading/error/empty/success states.
- Authentication and tenant selection UX.
- Permission-aware navigation.
- Critical workflows with Playwright.
- RTL and LTR smoke tests.

## Quality gate for every feature

A feature is complete only when:

1. Business rules are documented and implemented.
2. Tenant scope is enforced.
3. Authorization is enforced server-side.
4. Validation and error behavior are consistent.
5. Relevant tests pass.
6. Database changes are reviewed and migrations are checked.
7. Frontend integration works against the approved API contract.
8. Loading/error/empty/success UI is handled.
9. Relevant docs are updated.
10. The owner receives a concise explanation of what changed and why.

---

# 12. End-to-End Delivery Roadmap (A–Z)

This is the intended execution order. Do not skip foundational phases. Do not start a later phase while the current phase has unresolved critical design or failing quality gates.

## Phase 0 — Workspace Audit and Documentation Baseline

**Goal:** Establish the source of truth before coding.

Tasks:
1. Inspect workspace, Git status, files, and any existing code.
2. Identify existing work and avoid overwriting it.
3. Create/reconcile `CLAUDE.md`.
4. Create/reconcile `docs/PROJECT.md`.
5. Create/reconcile `docs/REQUIREMENTS.md`.
6. Create/reconcile `docs/ARCHITECTURE.md`.
7. Create/reconcile `docs/DATABASE.md`.
8. Create/reconcile `docs/API-CONTRACTS.md`.
9. Create/reconcile `docs/SECURITY.md`.
10. Create/reconcile `docs/ROADMAP.md`.
11. Create `docs/OPEN-DECISIONS.md` for unresolved questions.
12. Add Mermaid diagrams for system context, architecture, tenant membership, ERD draft, and order lifecycles.

Deliverables:
- Reviewed documentation baseline.
- Initial requirements traceability / feature list.
- Draft ERD and API contract groups.
- Open decision list.

Exit criteria:
- Owner reviews and approves the documentation.
- No critical ambiguity remains for the initial solution structure or tenancy model.
- No application source code created in this phase.

## Phase 1 — Detailed Domain and Database Design

**Goal:** Turn conceptual requirements into implementable data and business models.

Tasks:
1. Define exact tenant and membership lifecycle.
2. Define user/account lifecycle and tenant selection.
3. Finalize roles, permission catalog, and Owner invariants.
4. Finalize product/category/unit model.
5. Finalize warehouse and inventory balance model.
6. Finalize stock movement types and references.
7. Finalize reservation model and relationship to sales order lines.
8. Finalize purchase order, receipt, and receipt-line model for partial receiving.
9. Finalize sales order, fulfillment, and partial fulfillment model.
10. Decide whether basic returns enter release one.
11. Define tenant-aware keys, foreign keys, indexes, check constraints, and delete behaviors.
12. Define order number generation and uniqueness strategy.
13. Define money rounding and quantity precision rules.
14. Define audit log fields and retention assumptions.
15. Define idempotency scope and storage for selected operations.

Deliverables:
- Approved ERD.
- Entity/data dictionary.
- State-transition tables.
- Database constraints/index plan.
- Updated `docs/DATABASE.md` and `docs/OPEN-DECISIONS.md`.

Exit criteria:
- Owner approves ERD and major business invariants before migrations.

## Phase 2 — Solution and Repository Foundation

**Goal:** Create a clean, buildable backend/frontend repository.

Tasks:
1. Create .NET solution and four backend projects (Api, Application, Domain, Infrastructure).
2. Create UnitTests and IntegrationTests projects.
3. Establish project references and dependency direction.
4. Configure nullable reference types, analyzers, formatting, and `.editorconfig`.
5. Create React + TypeScript + Vite frontend.
6. Configure Tailwind CSS and shadcn/ui according to current official setup instructions.
7. Establish feature-based frontend structure.
8. Configure environment-specific settings and safe secret handling.
9. Create Docker Compose development setup for SQL Server and required application services.
10. Add health endpoint and baseline logging.
11. Add README with local setup instructions.
12. Ensure all projects build before implementing business features.

Deliverables:
- Buildable solution.
- Local developer environment.
- Basic frontend shell.
- Docker Compose and setup documentation.

Exit criteria:
- Clean clone can be configured using documented steps.
- Backend build and frontend typecheck/build pass.
- No secrets committed.

## Phase 3 — Persistence and API Foundation

**Goal:** Establish reliable persistence and consistent HTTP behavior.

Tasks:
1. Create `AppDbContext` and Identity integration design.
2. Add entity configuration pattern and conventions.
3. Configure SQL Server connection via environment settings.
4. Add initial approved migrations only after review.
5. Add centralized Problem Details/error handling.
6. Add request validation pipeline/boundary.
7. Add pagination/filter/sort contracts and reusable implementation where justified.
8. Add OpenAPI documentation.
9. Add Serilog structured logging and request correlation.
10. Add Health Checks for API and database.
11. Add test database strategy using SQL Server.

Deliverables:
- Working SQL Server connection.
- Reviewed initial schema.
- Consistent API error and validation behavior.
- Health and logging foundation.

Exit criteria:
- API starts, connects to database, and integration test setup works.
- Migration can be applied to a fresh development database.

## Phase 4 — Identity, Tenant Registration, and Tenant Context

**Goal:** Securely onboard companies and establish tenant context.

Tasks:
1. Configure ASP.NET Core Identity with Guid user IDs.
2. Implement company/owner registration as an atomic use case.
3. Implement email verification design/provider integration after provider approval.
4. Implement login/logout and safe error behavior.
5. Implement tenant membership model.
6. Implement list-my-tenants endpoint.
7. Implement tenant selection after server-side membership verification.
8. Issue tenant-scoped access token according to approved token design.
9. Implement refresh-token storage, hashing, rotation, revocation, and reuse handling.
10. Implement cookie/CSRF/CORS/HTTPS configuration for target frontend topology.
11. Implement tenant execution context and request lifecycle.
12. Add tenant status checks and membership revocation behavior.
13. Add extensive tenant-isolation integration tests.

Deliverables:
- Company registration and login.
- Tenant selection.
- Secure token/session lifecycle.
- Tenant context infrastructure.

Exit criteria:
- A user can create a company, authenticate, select it, and access only that tenant.
- Cross-tenant security tests pass.

## Phase 5 — Tenant Roles, Permissions, and Employee Invitations

**Goal:** Enable each company to manage its own team securely.

Tasks:
1. Define and seed stable permission catalog.
2. Implement tenant-scoped roles.
3. Implement role-permission assignment.
4. Implement membership-role assignment.
5. Protect Owner role/authority invariants.
6. Implement permission policies and authorization handlers.
7. Implement invitations with hashed single-use tokens and expiry.
8. Implement invitation acceptance, revocation, and resend policy.
9. Implement member listing and management.
10. Add authorization and tenant-isolation tests for every operation.

Deliverables:
- Custom roles and permissions per company.
- Invite/join employee flow.
- Secure permission checks.

Exit criteria:
- An employee can join a company only through a valid invitation or approved flow.
- Permissions are enforced by API, not merely by frontend UI.

## Phase 6 — Frontend Foundation and Authentication Experience

**Goal:** Build the reusable application shell and authentication/tenant experience.

Tasks:
1. Establish routing and app providers.
2. Establish design tokens, UI primitives, and shared layout.
3. Build sign-up, login, verification, forgot/reset password screens.
4. Build tenant/company selector.
5. Build authenticated application layout and navigation.
6. Integrate Axios and token refresh behavior safely.
7. Integrate TanStack Query and consistent query invalidation.
8. Implement permission-aware route/navigation behavior.
9. Add Arabic/English locale handling and RTL/LTR layout.
10. Add global loading, error, empty, and toast patterns.
11. Add frontend unit tests and basic Playwright flows.

Deliverables:
- Working authenticated UI shell.
- Tenant switching UX.
- Reusable frontend foundations.

Exit criteria:
- A user can register/login, select a tenant, and navigate according to permissions.

## Phase 7 — Product Catalog and Warehouses

**Goal:** Implement master data required by inventory.

Tasks:
1. Implement categories and units.
2. Implement product create/read/update/archive.
3. Enforce tenant-scoped SKU uniqueness.
4. Implement product search, filtering, sorting, and pagination.
5. Implement warehouse create/read/update/archive.
6. Add tenant-aware foreign keys and authorization.
7. Build frontend product/category/unit screens.
8. Build frontend warehouse screens.
9. Add unit and SQL Server integration tests.

Deliverables:
- Tenant-owned product catalog.
- Multiple warehouses per tenant.

Exit criteria:
- Product and warehouse workflows work end to end with isolation tests.

## Phase 8 — Inventory Engine

**Goal:** Build the core stock accounting functionality correctly before sales/purchasing depend on it.

Tasks:
1. Implement InventoryBalance and StockMovement mappings.
2. Implement opening balance policy if required for onboarding existing stock.
3. Implement read inventory by product/warehouse.
4. Implement movement history and filters.
5. Implement adjustment operations with permission and reason.
6. Implement atomic warehouse transfers with paired movements.
7. Implement reservation model and operations.
8. Implement SQL concurrency control and rowversion handling.
9. Implement idempotency for approved sensitive commands.
10. Add audit records for adjustments/transfers and sensitive actions.
11. Add low-stock evaluation logic.
12. Test concurrent reservation of the last available quantity.
13. Test rollback/no-partial-write behavior.

Deliverables:
- Reliable inventory balances and immutable ledger.
- Adjustments, transfers, reservations.
- Concurrency-safe operations.

Exit criteria:
- Stock invariants hold under normal, failure, retry, and concurrency scenarios.

## Phase 9 — Suppliers and Purchasing

**Goal:** Implement the inbound stock business flow.

Tasks:
1. Implement supplier management.
2. Implement purchase order creation and editing rules.
3. Implement submit/approval transition according to the chosen workflow.
4. Implement purchase order lines and totals.
5. Implement partial and complete receiving.
6. Ensure receiving updates inventory and appends movements in one transaction.
7. Prevent over-receiving unless explicit tolerance is approved.
8. Implement cancellation rules.
9. Build frontend suppliers and purchase order screens.
10. Add integration tests for partial receipt, full receipt, cancellation, retries, and tenant boundaries.

Deliverables:
- Complete inbound purchasing workflow.

Exit criteria:
- Receiving increases stock exactly once and preserves order/movement history.

## Phase 10 — Customers and Sales

**Goal:** Implement the outbound sales flow using the inventory engine.

Tasks:
1. Implement customer management.
2. Implement sales order creation and editing rules.
3. Implement confirmation and reservation in one transaction.
4. Implement partial fulfillment.
5. Implement cancellation and release of outstanding reservations.
6. Ensure fulfillment updates balances and movements exactly once.
7. Handle insufficient stock according to the approved backorder/shortage policy.
8. Implement approved basic return flow only if included in release one.
9. Build frontend customers and sales order screens.
10. Add tests for partial/full fulfillment, cancellation, concurrency, retry, and tenant boundaries.

Deliverables:
- Complete sales order workflow.

Exit criteria:
- Sales cannot oversell stock under concurrent requests and stock history remains correct.

## Phase 11 — Notifications, Audit, Dashboard, and Reports

**Goal:** Complete operational visibility and user feedback.

Tasks:
1. Implement persistent in-app notifications.
2. Implement unread/read behavior and tenant scoping.
3. Add SignalR for real-time notification delivery.
4. Ensure SignalR connections/groups are authorized by tenant membership.
5. Implement audit log capture for selected operations.
6. Build dashboard aggregate endpoints and screens.
7. Build sales, purchasing, and inventory reports.
8. Measure expensive queries and add indexes/optimization as needed.
9. Decide if/where Redis or Hangfire is justified; obtain approval before adding.
10. Add tests for tenant-scoped notifications, audit data, and report authorization.

Deliverables:
- Notifications, audit visibility, and useful company dashboards/reports.

Exit criteria:
- No cross-tenant event, notification, audit record, or report leakage.

## Phase 12 — Production Hardening and Release

**Goal:** Prepare a secure, observable, recoverable deployment.

Tasks:
1. Review security configuration and dependency vulnerabilities.
2. Review authentication, refresh rotation, CSRF, CORS, cookies, and rate limits.
3. Run tenant-isolation and authorization penetration-style tests.
4. Review SQL indexes and performance of critical queries.
5. Add OpenTelemetry tracing/metrics and operational dashboards/exporter as selected.
6. Configure production logging without sensitive information.
7. Build production Docker images and non-root containers where practical.
8. Configure Nginx, TLS, domain, and environment variables/secrets.
9. Configure database backups and retention.
10. Perform a restore drill and verify application recovery.
11. Build GitHub Actions pipeline for restore/build/test/lint/typecheck and approved deployment steps.
12. Configure health checks and deployment verification.
13. Add operational runbooks for deploy, rollback, backup, restore, and incident investigation.
14. Run end-to-end Playwright smoke tests against the deployed environment.
15. Update README, architecture diagrams, API docs, and release notes.

Deliverables:
- Deployed release candidate.
- CI/CD pipeline.
- Backup and restore evidence.
- Monitoring and runbooks.

Exit criteria:
- Production acceptance checklist passes.
- Owner understands operational steps and known limitations.

## Phase 13 — Post-Release Review and Future Roadmap

**Goal:** Improve based on real usage and measured needs.

Possible later capabilities:
- Subscription billing and SaaS plan enforcement.
- Advanced product variants.
- Barcode scanning workflows.
- Batch/lot/serial/expiry tracking.
- Advanced stock valuation.
- Multi-currency.
- Tax/e-invoicing integration.
- Shipping integrations.
- Object storage for images/documents.
- Redis caching/distributed coordination.
- Hangfire or a managed background processing design.
- Advanced analytics/exporting.
- Dedicated database per tenant for enterprise isolation if business needs justify it.
- Mobile application.

These are future candidates, not current commitments.

---

# 13. Definition of Done — Global Project Standard

A task/feature is not complete simply because code compiles or a screen looks correct.

For every feature, verify applicable items:

- Requirements and acceptance criteria are clear.
- API contract and data model are approved.
- Business invariants are implemented.
- Tenant context is trusted and correctly enforced.
- Authorization is checked server-side.
- Input is validated and errors are safe/consistent.
- Database constraints and transaction boundaries are appropriate.
- Concurrency/retry behavior is considered where relevant.
- Unit and integration tests are added and pass.
- Frontend loading/error/empty/success states exist.
- Accessibility and responsive behavior are checked.
- RTL/LTR is checked when UI is affected.
- Logs do not contain secrets or sensitive credentials.
- Documentation is updated.
- Build, lint, typecheck, and tests actually run and pass.
- The owner receives a concise explanation of what changed, why, trade-offs, and what remains.

---

# 14. Open Decisions — Must Be Resolved Before the Relevant Feature

Do not silently decide these. Maintain this list in `docs/OPEN-DECISIONS.md` and close each item with an approved decision record.

## Before final ERD / migrations

1. **Workspace / repository identity:** exact project folder and GitHub repository. Inspect; do not assume.
2. **Tenant registration verification:** must company registration require email verification before the tenant is active, or can it be created in a pending state?
3. **Platform operator model:** is there a platform-admin console in release one, or will platform operations initially be administrative/manual?
4. **Membership status and suspension:** exact statuses and effects on active sessions.
5. **Owner invariants:** can a tenant have multiple Owners? Can an Owner transfer ownership? What happens if the last Owner leaves?
6. **Invitation policy:** expiration period, resend behavior, and whether invitations can be sent to an existing global user.
7. **Order numbering:** tenant-scoped human-readable order number format and concurrency-safe generation.
8. **Purchase approval:** always required, configurable per tenant, or optional in release one?
9. **Sales stock shortage:** reject confirmation, allow backorders, or allow per-tenant policy? Recommended initial default: reject confirmation if available quantity is insufficient.
10. **Sales order warehouse allocation:** one warehouse per order, one warehouse per line, or allocation across warehouses? Recommended initial default: one warehouse per order for simpler first release, unless requirements say otherwise.
11. **Purchase receiving:** one destination warehouse per purchase order or per receipt/line?
12. **Returns:** include basic sales returns in release one? Define inspection and restock behavior. Refund/accounting integration remains deferred.
13. **Inventory valuation:** FIFO, weighted average, or quantity-only valuation in first release? Do not present inventory financial valuation until its method is approved.
14. **Opening stock:** how tenants enter initial stock during onboarding; define whether this creates special opening-balance movements.
15. **Units:** confirm whether products use one base unit only in release one and whether fractional quantities are allowed for every unit.
16. **Currency and rounding:** tenant base currency source, price precision, tax treatment (tax is deferred), and rounding rules.
17. **Email provider:** provider and environment setup for verification, password reset, and invitations.
18. **Frontend/backend deployment origin:** same domain, subdomains, or separate origins; this affects cookie, SameSite, CORS, and CSRF configuration.
19. **SQL Server hosting:** same VPS container, separate database server, or managed database; decide with resource, backup, and licensing/security review.
20. **File storage:** provider and limits for product images when that feature is scheduled.
21. **Audit retention:** how long to retain audit logs and which fields are captured.
22. **Idempotency:** exact endpoints, key scope, request fingerprint, storage, expiration, and replay response.
23. **API error schema:** standard Problem Details extensions and business error codes.
24. **Time-zone policy:** tenant time zone defaults and how reports define business-day boundaries.

Claude may recommend defaults with rationale, but must not mark these as approved until the owner explicitly accepts them.

---

# 15. How to Work With the Owner — Required Task Cycle

For each phase/feature, follow this cycle:

1. **Inspect** relevant source code and documentation.
2. **Explain the goal** and where it fits in the roadmap.
3. **Identify decisions** and dependencies. Separate approved facts from assumptions.
4. **Propose design** including data flow, domain rules, security/tenant behavior, and test plan.
5. **Wait for approval** before high-impact work such as migrations, packages, architecture changes, or destructive edits.
6. **Implement one vertical slice** at a time.
7. **Run quality checks** and show real output/results.
8. **Review** edge cases, tenant isolation, concurrency, and failure behavior.
9. **Update documentation** and status.
10. **Teach back**: explain key code and design choices in Arabic so the owner can understand and defend them in an interview.

## Required progress report format

At the end of each meaningful task, report:

```text
Completed:
- ...

Files changed:
- ...

Design decisions:
- ...

Tests/checks run:
- ... (include actual result)

Risks / unresolved questions:
- ...

Next recommended task:
- ...

Approval needed:
- ...
```

Do not report a task as completed if important tests were skipped or failed. State the limitation clearly.

---

# 16. First Claude Desktop Session — Exact Instructions

The owner uses **Claude Desktop**, connected to the StockFlow project through an MCP server that exposes project files and supported workspace operations. After placing this file in the project root (recommended name: `STOCKFLOW_MASTER_HANDOVER.md`), open the relevant Claude Desktop conversation, make sure the correct project/workspace is available through MCP, and send:

```text
Read STOCKFLOW_MASTER_HANDOVER.md completely before doing anything.

This document is the consolidated project brief and approved baseline for StockFlow. Follow its instructions, especially Section 0 and Phase 0. Do not start application implementation yet.

Use the configured MCP tools to inspect the project workspace, repository root, Git status, and existing files. Be explicit about which folders and operations your MCP connection can access. Tell me what you found and identify any conflicts with the handover. Then create or reconcile the documentation deliverables in Phase 0 without overwriting existing work.

Write documentation explanations in Arabic, while keeping technical identifiers and code terms in English. Keep all documents consistent. Record unresolved decisions in docs/OPEN-DECISIONS.md instead of guessing.

Do not create .NET or React source projects, install or update packages, create/apply migrations, or implement features during this first session. When the documentation baseline and diagrams are ready, summarize the files, decisions, open questions, and ask for my review. Stop there.
```

---

# 17. Project Success Criteria

StockFlow is successful when it demonstrates all of the following:

1. Multiple companies can use one SaaS application safely.
2. Users can belong to multiple companies and switch context securely.
3. Each tenant can manage its employees and custom roles/permissions.
4. Products and multiple warehouses can be managed independently per tenant.
5. Inventory balances remain consistent with an immutable movement history.
6. Purchasing and receiving update stock correctly, including partial receiving.
7. Sales confirmation reserves stock and fulfillment deducts it correctly, including partial fulfillment.
8. Concurrent requests cannot oversell stock under the approved policy.
9. Cross-tenant access is blocked and verified by automated integration tests.
10. The React frontend is responsive, accessible, and supports Arabic/English RTL/LTR.
11. Core business flows are covered by meaningful automated tests.
12. The system can be built, deployed, monitored, backed up, and restored using documented procedures.
13. The owner understands the architecture and can explain major backend decisions and trade-offs in technical interviews.

**Final principle:** Build a correct, secure, understandable, testable product incrementally. A smaller feature implemented properly is more valuable than a large feature set generated without verified business rules or tenant isolation.


---

# 18. Collaboration Model — Claude Desktop as Architecture Partner + ChatGPT as Optional Independent Second Opinion

## Purpose and core principle

The owner uses **Claude Desktop** as the primary working environment, connected to the StockFlow project through an MCP server. Claude can inspect and modify the project within the files, commands, and operations exposed by that MCP connection.

**Claude is not only a code generator. Claude must also act as StockFlow's proactive first-line Architecture Partner and critical self-reviewer.** It is responsible for thinking through the design, challenging weak assumptions, identifying risks, proposing improvements, and reviewing the implementation it produces. It must not wait for ChatGPT or the owner to discover obvious architectural or implementation problems.

**ChatGPT is an optional external second-opinion reviewer and explainer.** The owner may bring ChatGPT into difficult design discussions, unfamiliar concepts, security-sensitive changes, disputed recommendations, or whenever they want another perspective. Routine work must not depend on the owner repeatedly transferring every small task to ChatGPT.

The owner is the product owner and final decision-maker. No assistant may silently change approved requirements or decisions.

## Roles and responsibilities

### Claude Desktop — Implementation Agent + First-Line Architecture Partner + Proactive Reviewer

Claude owns the end-to-end engineering thought process for each task, within the owner's approved scope:

- Understand the product requirements, existing architecture, business rules, and current repository state before proposing changes.
- Proactively review requirements for ambiguity, contradictions, missing edge cases, unsafe assumptions, and operational gaps.
- Design the solution before coding. Explain relevant alternatives and trade-offs, and recommend a justified approach.
- Challenge its own design: actively ask what could fail, what could be abused, what happens under concurrency, and how the feature behaves across tenant boundaries.
- Review module boundaries, dependency direction, database schema, relationships, indexes, constraints, migrations, API contracts, frontend integration, security, and operational consequences.
- Identify opportunities to simplify the design and avoid unnecessary packages, patterns, services, abstractions, or infrastructure.
- Before implementation, present material concerns and recommendations. Obtain owner approval for changes to approved architecture, database schema, security policy, public API contracts, scope, package dependencies, or other protected decisions.
- Implement only the approved approach, incrementally and with tests.
- After implementation, perform a distinct critical review of the actual code diff and resulting behavior. Do not merely repeat the implementation summary or assume the code is correct because it compiled.
- Validate the feature against acceptance criteria, business invariants, tenant isolation, authorization, error paths, transaction boundaries, concurrency behavior, and relevant tests.
- Proactively report defects, risks, missed requirements, missing tests, performance concerns, maintainability problems, and worthwhile improvements—even when they were not explicitly requested.
- Separate confirmed defects from plausible risks, design preferences, and optional enhancements. Do not inflate minor style preferences into blockers.
- Keep the documentation and project status synchronized after meaningful work.
- Explain the reasoning and implementation in clear Arabic while retaining English technical identifiers.

Claude must be constructively critical, not agreeable by default. If the owner's proposed approach is unsafe or unnecessarily complex, respectfully explain why and recommend a better option. If a prior approved decision appears harmful, raise an Architecture Decision proposal with evidence; do not silently override it.

### Required two-pass review by Claude

For every meaningful feature or technical change, Claude must perform these two distinct passes:

**Pass 1 — Pre-implementation architecture/design review**

1. Restate the goal and acceptance criteria.
2. Inspect the relevant current code, docs, project conventions, and Git status/diff using available MCP tools.
3. Identify affected modules, entities, API contracts, data flows, and dependencies.
4. Consider failure scenarios, security threats, tenant-boundary cases, authorization, concurrency, transaction consistency, retries/idempotency, and data migration impact where relevant.
5. Compare reasonable design options and explain the chosen approach and trade-offs.
6. List risks, open questions, and tests required.
7. Ask for owner approval before protected or irreversible changes.

For small, low-risk changes, this pass can be brief and included in the task plan. It must not be skipped for changes affecting architecture, tenancy, identity, permissions, inventory, transactions, concurrency, schema, or public API contracts.

**Pass 2 — Post-implementation adversarial review**

After coding, Claude must review the actual changed files and diff as a skeptical reviewer. Where practical, perform this as a separate review step or fresh review context, and reason from the code and requirements rather than relying only on its own implementation summary. Check:

1. Does the implementation meet every acceptance criterion?
2. Can one tenant access or influence another tenant's data through any endpoint, relationship, background job, cache key, file, notification, or real-time channel?
3. Can a user bypass permissions by changing an identifier, request body, route, or UI state?
4. Can concurrent requests cause negative stock, duplicated reservations, double fulfillment, lost updates, or inconsistent balances?
5. Are transactions and state transitions correct for success, failure, cancellation, retries, and partial completion?
6. Are validation, exception handling, logging, and API responses safe and consistent?
7. Are tests meaningful and do they cover negative, cross-tenant, and concurrency cases where relevant?
8. Are there accidental breaking changes, dead code, overengineering, performance issues, or undocumented behavior?
9. Were all relevant commands actually run, and do their outputs support the reported result?

The review must be evidence-based. If Claude cannot inspect a file, execute a command, or verify behavior through MCP, it must explicitly say what remains unverified and give the owner the exact next action.

### Claude's required finding format

For each issue or recommendation, provide:

- **Severity:** Critical / High / Medium / Low / Suggestion.
- **Type:** Confirmed defect / Security risk / Data-integrity risk / Missing requirement / Missing test / Maintainability / Performance / Optional improvement.
- **Evidence:** Exact file, method, endpoint, entity, test, or observed behavior.
- **Impact:** What can go wrong and under which scenario.
- **Recommendation:** Concrete correction or alternative.
- **Decision needed:** Whether owner approval is required.

Do not report speculation as a confirmed defect. Do not make cosmetic rewrites without a material benefit. State explicitly when no material findings were found, and mention the scope and limitations of the review.

### ChatGPT — Optional External Architecture Partner / Independent Second Opinion

ChatGPT can provide an additional independent review when the owner chooses to involve it. It can help with:

- Challenging architecture and technical decisions.
- Reviewing database models, tenant isolation, authorization, inventory logic, transactions, concurrency, API contracts, frontend integration, and tests.
- Explaining concepts and trade-offs the owner does not understand.
- Investigating errors using the current source code, logs, diffs, and test output shared by the owner.
- Comparing Claude's recommendation with alternative approaches and identifying blind spots.

ChatGPT is not automatically connected to Claude Desktop, its MCP session, or the local workspace. Unless the relevant repository or files are made accessible in the current ChatGPT session, ChatGPT cannot see changes made by Claude. The owner must provide the current handover, relevant files/diff, or an explicitly connected repository reference. ChatGPT must never claim to have inspected files or test results it has not actually received.

ChatGPT review is an additional quality gate for selected tasks, not a required step after every small change. The owner should especially consider a second opinion for multi-tenancy/security design, identity/session changes, inventory invariants, transaction/concurrency logic, database restructuring, major API contracts, production incidents, or disagreements that Claude cannot resolve clearly.

### Human Owner — Product Owner and Final Decision-Maker

- Set priorities and choose the next task.
- Explain business context and approve scope.
- Review Claude's explanations and decide on material trade-offs.
- Approve protected changes, including architecture, schema, security policy, public API contracts, package additions, and irreversible operations.
- Ask Claude to explain anything unclear; involve ChatGPT when an additional explanation or review is useful.
- Decide whether to merge, release, or move to the next task.

The owner does not need to act as a messenger to ChatGPT after every task. Claude is expected to perform its own proactive review and provide actionable recommendations directly. If the owner asks ChatGPT for help, Claude's current project documents and handover should make the latest state easy to understand.

## What MCP changes — and what it does not

Using Claude Desktop with MCP allows Claude to work against the connected StockFlow workspace using the files and operations the MCP server exposes. The actual capabilities depend on the MCP server configuration and permissions.

However:

- MCP access is limited to exposed resources and operations.
- Do not assume Claude can access every computer folder, execute every shell command, or perform every Git operation unless the configured tools support it.
- MCP does not automatically connect Claude Desktop's conversation to ChatGPT.
- A file change made by Claude does not automatically appear in this ChatGPT conversation.
- If a command cannot be run through MCP, Claude must say so and provide the exact command for the owner to run locally.

The repository documentation and Git history remain the shared source of truth.

## Which ChatGPT conversation should the owner use?

**Default: return to the same StockFlow ChatGPT conversation for continuity.** The owner does not need to start a new chat after every Claude task. Since Claude is responsible for routine self-review, only bring a task here when the owner wants an explanation, troubleshooting help, or a second opinion.

For a new ChatGPT conversation, provide the latest versions of:

1. `STOCKFLOW_MASTER_HANDOVER.md` — enduring product and architecture baseline.
2. `docs/PROJECT_STATUS.md` — current phase, completed work, active task, blockers, and next task.
3. `docs/AI_HANDOVER.md` — current implementation summary and review package.
4. Relevant changed files or Git diff, plus actual build/test output when code review is needed.

Do not rely on an old chat summary as a substitute for the current repository state.

## Shared source-of-truth files

Maintain these files in the repository. If a file already exists, inspect and reconcile it rather than overwriting it blindly.

| File | Purpose | Update frequency |
|---|---|---|
| `STOCKFLOW_MASTER_HANDOVER.md` | Product vision, approved baseline, architecture principles, scope, and end-to-end roadmap | Only when enduring requirements, approved decisions, or collaboration instructions change |
| `docs/PROJECT_STATUS.md` | Current phase, completed work, active task, blockers, and next task | At the end of every meaningful task or work session |
| `docs/TECHNICAL_DECISIONS.md` | Approved Architecture Decision Records (ADRs), alternatives, rationale, and consequences | Whenever a technical decision is approved |
| `docs/OPEN-DECISIONS.md` | Unresolved questions, options, risks, owner decision, and status | Whenever an ambiguity is discovered or resolved |
| `docs/AI_HANDOVER.md` | Dated implementation summary, Claude's pre/post review findings, changed files, verification, and any optional ChatGPT review questions | At the end of every significant task or work session |
| `CHANGELOG.md` | User-visible project changes grouped by version or date | For meaningful completed changes |

## Required workflow for every meaningful task

### A. Plan and self-review before implementation

1. Agree on one task and its acceptance criteria.
2. Inspect the current workspace, relevant files, project documentation, and Git status/diff through MCP where available.
3. Provide the proposed design, affected files/modules, data flow, authorization and tenant checks, failure cases, transaction/concurrency implications, and test plan.
4. Proactively list concerns and improvements discovered during the design review.
5. For protected changes, explain alternatives and wait for owner approval before proceeding.

### B. Implement incrementally

1. Implement only the approved task and design.
2. Follow existing project conventions and avoid unnecessary dependencies or abstractions.
3. Add or update tests with the implementation.
4. Run the available formatter, lint, type-check, build, unit, and integration checks relevant to the change.
5. Do not claim success for any command or test that was not actually run and passed.

### C. Perform Claude's post-implementation adversarial review

1. Inspect the actual Git diff and changed files, not only the intended design or implementation summary.
2. Apply the two-pass review checklist above.
3. Identify defects, edge cases, security issues, risks, missed requirements, missing tests, and optional improvements.
4. Fix clear defects within the approved task scope. If a fix changes protected architecture, schema, security policy, API contracts, or scope, stop and request owner approval first.
5. Rerun relevant tests after fixes.
6. State remaining unverified behavior and tool limitations.

### D. Update project memory and report to the owner

After the self-review, update:

- `docs/PROJECT_STATUS.md` with current phase, completed work, blockers, and next task.
- `docs/AI_HANDOVER.md` with implementation details, Claude's own review findings, severity, evidence, fixes, unresolved risks, changed files, and actual verification results.
- `docs/TECHNICAL_DECISIONS.md`, `docs/OPEN-DECISIONS.md`, `CHANGELOG.md`, and technical documentation where applicable.

Then explain to the owner in Arabic:

1. What was implemented and why.
2. Important design decisions and alternatives considered.
3. What Claude found during its own critical review.
4. Which findings were fixed, deferred, or need owner approval.
5. Exact tests/build/lint/type-check commands and their actual outcomes.
6. Known limitations and unverified items.
7. The recommended next task, without starting it automatically.

### E. Optional ChatGPT second opinion

The owner may bring the latest `docs/AI_HANDOVER.md`, selected changed files/diff, and relevant test results to this same ChatGPT conversation whenever they want an external review or explanation. Claude must not require this step to consider its own task complete. If ChatGPT returns findings, Claude must inspect each against the current repository and classify it as `Accepted`, `Partially accepted`, `Rejected`, or `Needs owner decision`, with evidence and rationale. Do not blindly apply external suggestions.

## Standard message to request a post-task handoff from Claude

The owner can reuse this message after each meaningful task, although Claude should perform this workflow proactively without needing the owner to repeat it:

```text
The task is complete. Do not start the next task yet.

Perform your post-implementation adversarial review as the project's first-line Architecture Partner and Independent Reviewer. Inspect the actual current files and Git diff through MCP. Do not rely only on your implementation summary.

Check requirements, architecture, security, tenant isolation, authorization, database integrity, transactions, concurrency, error handling, API compatibility, frontend integration, performance, and test coverage as relevant.

Identify and classify every material finding by severity, evidence, impact, and recommended fix. Fix clear defects within the approved scope. Stop and ask before changing protected architecture, schema, security policy, public API contracts, dependencies, or scope.

Run all relevant checks available through MCP and report exact commands and actual results. Clearly state anything not verified.

Update docs/PROJECT_STATUS.md, docs/AI_HANDOVER.md, and other relevant documentation. Summarize what changed, your own review findings, remaining risks, decisions needed from me, and the recommended next task. Do not start that next task.
```

## Review standards

Claude's self-review and any optional ChatGPT review should prioritize, in this order:

1. Data isolation and security vulnerabilities, especially cross-tenant access.
2. Data integrity, transaction correctness, concurrency, and inventory consistency.
3. Business-rule correctness and invalid state transitions.
4. Authentication, authorization, and identity/session lifecycle correctness.
5. API contract compatibility and frontend/backend integration.
6. Test coverage and reproducibility.
7. Maintainability, clarity, performance, and optional refinements.

Every material finding should include the affected file or behavior, why it matters, a concrete example or failure scenario when possible, and a recommended fix. Distinguish confirmed defects from risks and optional suggestions. Avoid style-only rewrites unless they materially improve the code. Explicitly state when no material findings were found and define the review scope and limitations.


## GitHub collaboration option

If the owner connects GitHub to ChatGPT and grants access to the StockFlow repository, ChatGPT may be able to inspect accessible repository files and review diffs or pull requests through that integration. This is optional; the owner can also upload the review package directly in the current ChatGPT conversation. Do not assume the GitHub integration is connected, that every repository is accessible, or that changes are synchronized instantly. GitHub access does not create live conversation sharing between Claude Desktop and ChatGPT.

Recommended Git workflow:

- Keep `main` protected and deployable.
- Work on focused feature branches.
- Use pull requests for meaningful changes.
- Include test results and a short implementation summary in pull requests.
- Require Claude to complete its pre-implementation design review and post-implementation adversarial review before merging changes that affect tenancy, identity, inventory consistency, database schema, or public API contracts. The owner may also request an optional ChatGPT second opinion.
- Merge only after the owner has reviewed and approved the change.

## Non-negotiable collaboration rules

- Claude Desktop is both the primary implementation agent and the proactive first-line Architecture Partner / critical self-reviewer, using only the workspace and operations exposed by its configured MCP connection.
- Claude must review its design before implementation and critically review the actual diff after implementation; it must proactively surface defects, risks, and improvements without waiting for ChatGPT.
- ChatGPT is an optional external second-opinion reviewer, not an automatically connected participant in Claude Desktop.
- The owner is the product owner and final decision-maker.
- The same ChatGPT conversation is the default place to continue ongoing StockFlow reviews; a new chat must receive the latest handover/status/review files.
- Neither assistant may claim to have inspected files, diffs, logs, or test results it has not actually seen.
- Neither assistant may claim tests, builds, migrations, or deployments succeeded without actual evidence.
- No automatic live conversation sharing is assumed.
- Repository documentation is the shared memory; keep it current after every meaningful task.
- Never share secrets or sensitive production data during handoffs.
- Resolve disagreements through evidence, trade-off analysis, and owner approval—not by silently changing the baseline.
