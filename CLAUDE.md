# CLAUDE.md — قواعد العمل في StockFlow

## المراجع (بترتيب الأولوية)
1. `docs/TECHNICAL_DECISIONS.md` — القرارات المعتمدة، وتتقدم على أي نص أقدم.
2. `STOCKFLOW_MASTER_HANDOVER.md` — الـ baseline.
3. باقي ملفات `docs/`.
4. الكود الفعلي: لو خالف التوثيق، بلّغ عن التعارض ولا تفترض.

ابدأ أي Task بقراءة `docs/PROJECT_STATUS.md` و`git status`.

## قواعد لا تُكسر
- كل بيانات تخص Tenant لها `TenantId` غير قابل لـ null، ومعزولة في القراءة والكتابة والعلاقات.
- ممنوع الوثوق في `TenantId` قادم من العميل بدون تحقق من العضوية في الـ server.
- ممنوع تعديل أو حذف `StockMovement` مُرحّل؛ التصحيح بحركة عكسية.
- ممنوع Packages أو Migrations أو تغيير Architecture / API contract / Security policy بدون موافقة.
- ممنوع Secrets في Git أو Logs.
- ممنوع ادعاء نجاح build أو test لم يُشغّل فعلًا.

## دورة كل Feature
انظر `docs/SDLC.md`. لا تنتقل للتالي قبل المراجعة المستقلة وتحديث التوثيق.

## اللغة
الشرح والتوثيق بالعربية، والمصطلحات والـ identifiers بالإنجليزية.
