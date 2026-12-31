# REQUIREMENTS — المتطلبات وتتبعها

الأولوية: `M` = Must (v1)، `S` = Should (v1 لو أمكن).

| ID | المتطلب | معيار القبول المختصر | Phase | Pri |
|---|---|---|---|---|
| TEN-01 | تسجيل شركة و Owner جديد | عملية واحدة atomic | 4 | M |
| TEN-02 | مستخدم مسجل ينشئ شركة إضافية | يصبح Owner لها | 4 | M |
| TEN-03 | اختيار الشركة النشطة | تحقق من العضوية وحالة الشركة | 4 | M |
| AUTH-01 | Email verification, login, logout, reset | لا تسريب لوجود الحساب | 4 | M |
| AUTH-02 | Refresh rotation + reuse detection | متوافق مع أكثر من Tab | 4 | M |
| AUTH-03 | عرض وإلغاء الـ Sessions | | 4 | S |
| MEM-01 | دعوة بـ token مشفّر hash وله expiry | استخدام واحد | 5 | M |
| MEM-02 | إيقاف أو إزالة عضو | يسري فورًا على الـ API | 5 | M |
| RBAC-01 | Roles مخصصة لكل Tenant | | 5 | M |
| RBAC-02 | منع Privilege Escalation | لا يمنح أحد ما لا يملكه | 5 | M |
| RBAC-03 | حماية آخر Owner | | 5 | M |
| CAT-01 | Products / Categories / Units | SKU فريد داخل الـ Tenant | 7 | M |
| WH-01 | أكثر من Warehouse | Archive بدون فقد التاريخ | 7 | M |
| INV-01 | أرصدة وحركات immutable | الرصيد = مجموع الحركات | 8 | M |
| INV-02 | Adjustments و Transfers | سبب + actor + atomic | 8 | M |
| INV-03 | Reservations | `Reserved <= OnHand` | 8 | M |
| INV-04 | Opening stock | حركة `OpeningBalance` | 8 | M |
| INV-05 | Low-stock alerts | reorder level لكل product/warehouse | 8 | S |
| PUR-01 | Suppliers و Purchase Orders | مخزن استلام واحد لكل أمر | 9 | M |
| PUR-02 | Partial receiving | لا over-receipt، والزيادة مرة واحدة | 9 | M |
| SAL-01 | Customers و Sales Orders | مخزن واحد لكل طلب | 10 | M |
| SAL-02 | Confirm يحجز أو يرفض | لا backorders | 10 | M |
| SAL-03 | Partial fulfillment / Close / Cancel | يفك المتبقي من الحجز | 10 | M |
| NOT-01 | In-app notifications | داخل الـ Tenant والصلاحية فقط | 11 | M |
| NOT-02 | Real-time بـ SignalR | | 11 | S |
| AUD-01 | Audit log | بدون بيانات حساسة | 3 ثم 11 | M |
| REP-01 | Dashboard و Reports | بدون valuation مالي في v1 | 11 | M |
| UI-01 | Arabic/English مع RTL/LTR | | 6 | M |
| OPS-01 | CI | build + test على كل PR | 2 | M |
| OPS-02 | Deployment, monitoring, backup, restore drill | | 12 | M |

## Non-Functional
- **Security:** انظر `SECURITY.md`.
- **Pagination:** كل قائمة محدودة الحجم.
- **Time:** التخزين UTC، والعرض بتوقيت الـ Tenant.
- **Accessibility:** keyboard، labels، contrast.
- **Performance targets:** تُحدد بالقياس في Phase 8 و11، ولا توجد أرقام معتمدة بعد.
