# ARCHITECTURE

## القرار
`Modular Monolith` + `Clean Architecture`.

- **لماذا:** فريق من شخص واحد، وعمليات المخزون تحتاج `transaction` واحدة بين Modules.
- **المرفوض:** Microservices (تعقيد تشغيل وتوزيع transactions بدون فائدة الآن).
- **الثمن:** لازم انضباط في حدود الـ Modules حتى لا يصبح Monolith متشابكًا.

```mermaid
flowchart TB
  SPA[React SPA] -->|/api/v1 - same origin| N[Nginx]
  N --> API[StockFlow.Api]
  API --> APP[Application]
  APP --> DOM[Domain]
  INF[Infrastructure] --> APP
  INF --> DOM
  API -.composition root.-> INF
  INF --> DB[(SQL Server)]
  INF --> EM[Email Sender]
```

## Modules
Identity، Tenancy، Access (Roles/Permissions)، Catalog، Warehousing، Inventory، Purchasing، Sales، Notifications، Audit، Reporting.

**قواعد الحدود:**
- `Inventory` هو المالك الوحيد لتعديل الأرصدة. `Purchasing` و`Sales` يطلبون منه داخل نفس الـ transaction.
- لا يعدّل Module جداول Module آخر مباشرة.

## Request Flow
Authentication → Tenant context → Authorization → Validation → Use case → Domain rules → EF Core → SQL Server.

## قرارات تنفيذية
- `AppDbContext` واحد.
- لا MediatR ولا AutoMapper ولا Generic Repository بدون مبرر موثق.
- Errors بصيغة `ProblemDetails` مع `code` ثابت.
- لا Redis ولا Hangfire في v1 حتى تظهر حاجة مقاسة.
- Frontend و API على نفس الـ origin (اقتراح، انظر `OPEN-DECISIONS.md`).

## Repository Layout
`backend/src`، `backend/tests`، `frontend/stockflow-web`، `docs`، `infrastructure`، `docker-compose.yml`.
