# SDLC — طريقة التطوير

## النموذج
`Iterative & Incremental` بأسلوب `Kanban` و `vertical slices`.

- **ليس Waterfall:** لا نصمم كل endpoint مقدمًا.
- **لكن:** الأجزاء الصعبة تغييرها لاحقًا (tenancy، schema، inventory invariants) تُصمم قبل الكود.
- **WIP = 1:** Feature واحدة في المرة.

## دورة الـ Feature
1. **Analyze:** acceptance criteria و edge cases.
2. **Design:** data flow، permissions، transaction، failures، tests.
3. **Approve:** عند أي تغيير محمي.
4. **Implement:** slice كامل مع tests.
5. **Verify:** format، build، tests.
6. **Review:** مراجعة مستقلة للـ diff بتصنيف Critical → Suggestion.
7. **Document.**
8. **Merge:** PR بعد CI أخضر وموافقتك.
9. **Teach back.**

## Definition of Ready
متطلب واضح، وقرارات مفتوحة محسومة، و contract معتمد.

## Definition of Done
Business rules + tenant scope + authorization + validation + tests ناجحة فعلًا + docs + review بلا Critical/High مفتوحة.

## Git
- `main` قابل للنشر. Branch لكل feature: `feat/...`، `fix/...`، `docs/...`.
- `Conventional Commits`. Squash merge.

## Testing Levels
Unit (domain) → Integration (SQL Server حقيقي) → Component (frontend) → E2E (Playwright للمسارات الحرجة). Tests العزل والتزامن إلزامية.

## Environments
`Local` → `CI` → `Staging` (قبل أول إطلاق) → `Production`.
