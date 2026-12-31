# PROJECT — نظرة عامة

**StockFlow**: منصة `Multi-Tenant Inventory & Order Management SaaS`.

## الهدف
عدة شركات تستخدم نفس التطبيق وقاعدة البيانات، مع عزل صارم للبيانات. والمشروع نفسه يُظهر مهارات Backend قابلة للشرح في Interview: tenancy، authorization، transactions، concurrency، testing، وتشغيل فعلي.

## المستخدمون
Company Owner، Company Admin، Inventory Manager، Sales، Purchasing، Read-only، وPlatform Operator (بدون console في الإصدار الأول).
الأدوار أمثلة؛ كل Tenant يعرّف Roles خاصة به.

## نطاق الإصدار الأول (v1)
التسجيل والدعوات، Roles/Permissions، Products/Categories/Units، Warehouses، Inventory مع ledger، Purchasing، Sales، In-app Notifications، Audit، Reports، Arabic/English، Deployment.

## مؤجل
انظر قسم "المؤجل" في `ROADMAP.md`.

## معايير النجاح
- لا يوجد أي وصول cross-tenant، ومثبت بـ integration tests.
- لا overselling تحت الطلبات المتزامنة.
- رصيد المخزون يساوي دائمًا مجموع الحركات.
- النظام يُنشر ويُراقب ويُؤخذ له backup ويُستعاد بخطوات موثقة.
- صاحب المشروع يقدر يشرح كل قرار أساسي.

## System Context

```mermaid
flowchart LR
  U[مستخدم الشركة] -->|HTTPS| S[StockFlow]
  O[Platform Operator] -.تشغيل يدوي.-> S
  S -->|verification / reset / invitations| E[Email Provider]
  S --> DB[(SQL Server)]
  S --> M[Logs / Traces]
```
