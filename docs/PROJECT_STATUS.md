# PROJECT_STATUS

- **آخر تحديث:** 2026-12-31
- **Phase 0:** مكتملة ومدموجة في `main` (PR #1).
- **Phase 1 / Identity & Tenancy:** التصميم معتمد (ADR-024 إلى ADR-041). لا قرارات مفتوحة في هذا الجزء.
- **Branch:** `docs/phase-1-identity`.
- **لا يوجد:** Application code، packages، migrations.

## المهمة التالية
باقي `Phase 1` (تصميم فقط): Catalog وWarehouses وInventory وOrders، ومعها OD-10 إلى OD-12.

## بداية أي جلسة
اقرأ `CLAUDE.md` ثم هذا الملف ثم `TECHNICAL_DECISIONS.md` ثم `git status`.

## البيئة
- Docker engine يعمل (29.10.2، Linux containers).
- **.NET SDK 10 غير مثبت** (الموجود 11.0.101). مطلوب قبل Phase 2.
- SQL Server Express 2019 المحلي بدون updates؛ سنستخدم SQL Server 2025 في Docker.
- أداة `windows-cli` نجحت مع `cmd` في أوامر `git` القصيرة، وفشلت في المركبة؛ `Serena` بديل.
