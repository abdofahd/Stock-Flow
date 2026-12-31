# API-CONTRACTS — الجرد المبدئي

> المسارات مقترحة. الـ DTOs التفصيلية تُكتب وتُعتمد في بداية كل Phase قبل التنفيذ.

## قواعد عامة
- Prefix: `/api/v1`. لا `TenantId` في أي body.
- Pagination: `page`, `pageSize` (حد أقصى)، `sort`, filters.
- Errors: `ProblemDetails` + `code` + `traceId`.
- `400` validation، `401`، `403` صلاحية، `404` غير موجود **أو يخص Tenant آخر**، `409` concurrency/state/stock.
- `Idempotency-Key` مطلوب للعمليات المعلمة بـ `[I]`.

## Auth
`POST auth/register-company` · `login` · `logout` · `refresh` · `verify-email` · `resend-verification` · `forgot-password` · `reset-password` · `select-tenant`
`GET auth/me` · `auth/tenants` · `auth/sessions` — `DELETE auth/sessions/{id}`

## Tenancy & Team
- `POST tenants` (شركة إضافية لمستخدم مسجل)
- `GET|PUT tenants/current`
- `GET tenants/current/members`، `PUT .../members/{id}/roles`، `POST .../members/{id}/suspend|reactivate|remove`
- `GET|POST tenants/current/invitations`، `POST .../{id}/revoke|resend`، `POST invitations/accept` (الـ token في الـ body، ADR-036)
- `GET permissions`، CRUD على `tenants/current/roles`

## Catalog & Warehousing
CRUD/archive: `products`، `categories`، `units`، `warehouses`.

## Inventory
`GET inventory`، `inventory/movements`، `inventory/reservations`
`POST inventory/opening-balances [I]`، `adjustments [I]`، `transfers [I]`، `reservations/{id}/release`

## Purchasing
CRUD `suppliers`. `GET|POST|PUT purchase-orders`
`POST purchase-orders/{id}/submit|approve|cancel|close`، `receipts [I]`

## Sales
CRUD `customers`. `GET|POST|PUT sales-orders`
`POST sales-orders/{id}/confirm [I]`، `fulfillments [I]`، `cancel`، `close`

## Operations
`GET notifications`، `POST notifications/{id}/read`، `GET audit-logs`، `GET reports/sales|inventory|purchasing`

## مواصفة كل Endpoint
auth، tenant context، permission، request/validation، response/status codes، concurrency، pagination.
