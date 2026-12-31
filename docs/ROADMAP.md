# ROADMAP

| Phase | المحتوى | شرط الخروج |
|---|---|---|
| 0 | Repo audit، التوثيق، diagrams، القرارات المفتوحة | مراجعتك وموافقتك |
| 1 | ERD كامل، data dictionary، state transitions، constraints، indexes، order numbers، rounding، idempotency. تبدأ بـ Identity/Tenancy | اعتماد ERD |
| 2 | Solution (4 projects + 2 tests)، React shell، Docker Compose، `global.json`، `.editorconfig`، health، logging، **CI أساسي** | clone نظيف يعمل، و CI أخضر |
| 3 | DbContext، configurations، أول migration، ProblemDetails، validation، pagination، OpenAPI، test DB، **أساس Audit و Idempotency**، email abstraction | migration على DB فارغة + integration test |
| 4 | Identity، تسجيل الشركة، verification، login، sessions، refresh rotation، tenant selection | اختبارات العزل الأولى ناجحة |
| 5 | Permissions، Roles، Owner invariants، anti-escalation، invitations، members | لا escalation |
| 6 | App shell، auth screens، tenant switcher، permission-aware UI، RTL/LTR | E2E: register → login → select |
| 7 | Categories، Units، Products، Warehouses (API + UI) | CRUD معزول |
| 8 | Balances، movements، opening stock، adjustments، transfers، reservations، concurrency، low stock | invariants تحت التزامن |
| 9 | Suppliers، PO، submit/approve، receipts، cancel/close | الاستلام يزيد المخزون مرة واحدة |
| 10 | Customers، SO، confirm، fulfill، cancel/close | لا oversell |
| 11 | Notifications، SignalR، audit UI، dashboard، reports | لا تسريب |
| 12 | Security review، OpenTelemetry، Docker production، Nginx/TLS، backups، restore drill، CD، runbooks | checklist الإنتاج |
| 13 | مراجعة بعد الإطلاق | خطة التالي |

من Phase 7 إلى 10 كل feature تشمل Backend وFrontend وtests معًا.

## المؤجل

**بعد v1:** Sales returns، backorders، multi-warehouse allocation لكل سطر، over-receipt tolerance، inventory valuation (FIFO/Weighted Average)، subscription billing، payments، accounting، multi-currency، tax/e-invoicing، shipping، variants، batch/serial/expiry، unit conversion، mobile، platform admin console، product images، database لكل tenant.

**داخل v1 لكن حسب الحاجة:** Redis، Hangfire، email notifications.
