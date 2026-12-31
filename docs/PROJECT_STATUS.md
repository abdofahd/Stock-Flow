# PROJECT_STATUS

- **آخر تحديث:** 2026-12-31
- **Phase 0:** مكتملة ومعتمدة من صاحب المشروع (ADR-001 إلى ADR-023).
- **Branch:** `docs/phase-0`. الـ Pull Request يفتحه صاحب المشروع.
- **لا يوجد:** Application code، packages، migrations.

## المهمة التالية (في شات جديد)
`Phase 1` — تصميم فقط، بدءًا بـ Identity/Tenancy schema:
`AppUser`، `Tenant`، `TenantSettings`، `TenantMembership`، `TenantInvitation`، `Role`، `Permission`، `RolePermission`، `MembershipRole`، `UserSession`، `RefreshToken`.

المطلوب: columns، constraints، indexes، delete behaviors، حالات العضوية والدعوة (OD-13)، Time zone (OD-14)، وcatalog الصلاحيات (OD-20). لا كود ولا migrations.

## بداية أي جلسة
اقرأ `CLAUDE.md` ثم هذا الملف ثم `TECHNICAL_DECISIONS.md` ثم `git status`.

## البيئة
- Docker engine يعمل (29.10.2، Linux containers).
- **.NET SDK 10 غير مثبت** (الموجود 11.0.101). مطلوب قبل Phase 2.
- SQL Server Express 2019 المحلي بدون updates؛ سنستخدم SQL Server 2025 في Docker.
- أداة `windows-cli` فشلت؛ الأوامر تعمل عبر `Serena`.
