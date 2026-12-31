# TECHNICAL_DECISIONS

تاريخ الاعتماد: 2026-12-31. تتقدم على أي نص أقدم في الـ Handover.

| ADR | القرار | السبب / البديل المرفوض |
|---|---|---|
| 001 | Modular Monolith + Clean Architecture | transactions مشتركة؛ رفض Microservices |
| 002 | Shared DB/Schema + `TenantId` | أبسط تشغيلًا؛ ثمنه انضباط عزل صارم |
| 003 | `.NET 10 LTS` | `.NET 11` STS وينتهي دعمهما في نفس التاريخ |
| 004 | لا منح لصلاحية لا تملكها | منع privilege escalation |
| 005 | لا backorders: رفض confirm عند النقص | بساطة وسلامة المخزون |
| 006 | مخزن واحد لكل SO، ومخزن استلام واحد لكل PO | رفض multi-allocation في v1 |
| 007 | Returns مؤجلة | تحتاج قرارات فحص ومحاسبة |
| 008 | Token لكل Tab + تنسيق refresh | منع الكتابة في شركة خطأ |
| 009 | التسوية تحت الكمية المحجوزة تتطلب فك حجز صريح | الحفاظ على invariant |
| 010 | ترتيب قفل ثابت + atomic update + retry | منع oversell وتقليل deadlocks |
| 011 | إغلاق الأمر المنفذ جزئيًا = `Closed` لا `Cancelled` | وضوح التاريخ |
| 012 | Audit foundation في Phase 3 و CI في Phase 2 | التغطية من البداية |
| 013 | `POST /tenants` لمستخدم مسجل | دعم تعدد الشركات |
| 014 | الإصدارات أدناه (اختيارها مفوّض من صاحب المشروع) | |
| 015 | approval أمر الشراء إلزامي بحالة `Approved`، والمنشئ يعتمد إن كان معه `purchasing.approve` | workflow واحد واضح؛ لا إعداد لكل Tenant في v1 |
| 016 | سعر/تكلفة الوحدة `decimal(18,4)`، والإجماليات `decimal(18,2)` | تغيير على الـ baseline، يقلل خطأ التقريب |
| 017 | أكثر من Owner مسموح؛ لا يُزال آخر Owner | |
| 018 | لا دخول للشركة قبل تأكيد البريد | |
| 019 | Opening stock بحركة `OpeningBalance` مرة واحدة لكل product/warehouse | |
| 020 | تقارير v1 كميات فقط بدون valuation | |
| 021 | الـ SPA والـ API على نفس الـ origin | يبسّط cookies و CSRF |
| 022 | تثبيت .NET SDK 10 وتثبيته في `global.json` | تطابق محلي و CI و Docker |
| 023 | `Mailpit` للبريد أثناء التطوير | |

## Identity & Tenancy (اعتمدت 2026-12-31)

| ADR | القرار | السبب / الثمن |
|---|---|---|
| 024 | الدعوة صالحة 7 أيام، و`resend` يغير الـ token ويجدد المدة | |
| 025 | حالات العضوية `Active`، `Suspended`، `Removed` | الدعوة ليست حالة عضوية |
| 026 | `TimeZoneId` من المتصفح وقت التسجيل مع validation، والـ fallback هو `UTC` | |
| 027 | دمج `TenantSettings` في `Tenant` | لا إعدادات تبرر جدولًا في v1 |
| 028 | `Owner` يملك كل الصلاحيات ضمنيًا، وهو الدور الجاهز الوحيد لكل Tenant | الصلاحيات الجديدة تشمله تلقائيًا |
| 029 | مفتاح `Permission` هو `Code` | استثناء من قاعدة `Guid` |
| 030 | Access token ‏10 دقائق. Refresh: خمول 14 يومًا وحد أقصى 30 يومًا | |
| 031 | إعادة استخدام refresh token تلغي الـ session فورًا، بدون grace window | ضياع رد الـ refresh قد يجبر على login جديد |
| 032 | إدارة المنصة يدوية في v1، بدون `Platform Admin` | |
| 033 | `TenantInvitationRole`، وإعادة فحص anti-escalation وقت القبول: صاحب الدعوة `Active` ويملك كل صلاحيات الأدوار | الصلاحيات قد تتغير بين الدعوة والقبول |
| 034 | أي عملية تمس `Owner` تقفل صف `Tenant` أولًا (`UPDLOCK`) | منع زوال آخر Owner بالتزامن |
| 035 | الـ access token يحمل `sid`، وتُفحص الـ session مع العضوية في كل request | `logout` يسري فورًا |
| 036 | `POST invitations/accept` والـ token في الـ body | منع تسربه إلى logs |
| 037 | حفظ `Data Protection keys` في مكان دائم | وإلا تبطل روابط البريد مع كل redeploy |
| 038 | تخطي query filters مسموح فقط في: عرض شركاتي، `select-tenant` / `refresh`، قبول الدعوة؛ ولكل منها test | |
| 039 | Permission catalog حسب `SECURITY.md`. لا `inventory.reserve` ولا `notifications.read` | الحجز عبر `sales.confirm`، وكل مستخدم يقرأ إشعاراته |
| 040 | قبول الدعوة يتطلب login ببريد مؤكد يطابق بريد الدعوة | الرابط وحده لا يكفي للانضمام |
| 041 | تُرفض الدعوة والقبول لأي عضو `Active` أو `Suspended`. الإيقاف يُرفع بـ `reactivate` فقط | منع تخطي الإيقاف بدعوة جديدة |

## Versions (فحص 2026-12-31، تُثبّت عند التثبيت)
| التقنية | الإصدار | ملاحظة |
|---|---|---|
| .NET / ASP.NET Core / EF Core / Identity | 10.0.x (10.0.16) | |
| SQL Server | 2025 | Developer محليًا؛ Express مبدئيًا في الإنتاج (50 GB، وذاكرة buffer pool حوالي 1.4 GB) |
| Node.js | 24 LTS | |
| React | 19.3 | |
| TypeScript | **6.0.3** | `typescript-eslint` الحالي لا يدعم 7 |
| Vite / Tailwind | 8 / 4.3 | |
| React Router / TanStack Query | 8 / 5 | |
| Zustand / Zod / RHF / Recharts | 5 / 4 / 7 / 3 | |
| FluentValidation / Serilog.AspNetCore | 12 / 10 | |
| Vitest / Playwright | 5 / 1.x | |

إضافة أي Package تظل تحتاج موافقة عند وقتها.
