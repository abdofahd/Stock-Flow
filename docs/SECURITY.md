# SECURITY

## Tenant Isolation (طبقات)
1. Token موقّع من الـ server فيه `tid`.
2. تحقق من العضوية وحالة الـ Tenant والصلاحية **في كل request** من قاعدة البيانات.
3. Scope صريح في الـ use cases + EF global query filters.
4. Composite FKs تمنع العلاقات العابرة.
5. Integration tests تحاول الاختراق.

**Trade-off:** query إضافية لكل request، مقابل إلغاء الصلاحية فورًا. لا caching قبل القياس.

## Sessions
- Access token قصير العمر، في memory فقط.
- Refresh token في cookie `HttpOnly; Secure`، ومخزن hash فقط، مع rotation و reuse detection.
- **لكل Tab شركته:** `refresh` يستقبل `tenantId` مطلوب، والـ server يتحقق من العضوية ثم يصدر token.
- **أكثر من Tab:** `refresh` واحد في المرة عبر `Web Locks API` لتفادي false reuse detection.

## CSRF / CORS
Same origin، و`SameSite=Strict`، وفحص `Origin` على endpoints المعتمدة على cookie.

## Authorization
- Permission-based policies + tenant resource check.
- **Anti-escalation:** لا يمنح المستخدم (عبر Role أو دعوة أو تعديل Role) صلاحية لا يملكها، ولا يعدّل عضوًا أعلى منه.
- دور Owner محمي: لا يُحذف ولا يُعدّل، ولا يُزال آخر Owner (يُفحص داخل transaction مع قفل).

## أخرى
- Rate limiting على auth والدعوات.
- رسائل لا تكشف وجود الحساب.
- Tokens عشوائية، محدودة المدة، مخزنة hash.
- لا Secrets في Git؛ `user-secrets` محليًا و environment في الإنتاج.
- فحص dependencies في CI.

## Threats يجب اختبارها
IDOR عبر الشركات، تغيير `tenantId`، privilege escalation، refresh reuse، double submit، oversell متزامن، تسريب عبر SignalR groups أو reports.
