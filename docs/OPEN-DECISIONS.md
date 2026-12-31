# OPEN-DECISIONS

الحالة `Proposed` حتى توافق.

**OD-01 إلى OD-09: `Approved` بتاريخ 2026-12-31** وانتقلت إلى `TECHNICAL_DECISIONS.md` (ADR-015 إلى ADR-023). الجدول التالي للتاريخ فقط.

## محسومة
| ID | السؤال | الاقتراح |
|---|---|---|
| OD-01 | هل approval لأمر الشراء إلزامي؟ | إلزامي: `Draft → Submitted → Approved → PartiallyReceived → Received`، ومنشئ الأمر يعتمده إن كان معه `purchasing.approve` |
| OD-02 | دقة سعر/تكلفة الوحدة | `decimal(18,4)` للوحدة، و `decimal(18,2)` للإجماليات (تغيير على الـ baseline) |
| OD-03 | تعدد الـ Owners | مسموح، ولا يُزال آخر Owner |
| OD-04 | التحقق من البريد | يمكن التسجيل، ولا دخول للشركة قبل التأكيد |
| OD-05 | Opening stock | حركة `OpeningBalance` مرة واحدة لكل product/warehouse |
| OD-06 | Valuation | كميات فقط في v1 |
| OD-07 | Deployment origin | نفس الـ origin خلف Nginx |
| OD-08 | .NET SDK | تثبيت SDK 10 وتثبيته في `global.json` |
| OD-09 | Email في التطوير | `Mailpit` في Docker Compose |

## تُحسم لاحقًا (قبل الـ Phase المذكورة)
| ID | السؤال | Phase |
|---|---|---|
| OD-10 | شكل رقم الأمر (مقترح `PO-000001` لكل Tenant) | 1 |
| OD-11 | rounding وحدود الكميات الكسرية | 1 |
| OD-12 | Idempotency: expiry و replay | 1 |
| OD-13 | مدة الدعوة وحالات العضوية | 1 |
| OD-14 | Time zone الافتراضي | 1 |
| OD-15 | مكتبة i18n | 6 |
| OD-16 | مزود البريد الفعلي | 12 |
| OD-17 | استضافة SQL Server وحجم الـ VPS | 12 |
| OD-18 | مدة الاحتفاظ بالـ Audit | 11 |
| OD-19 | تخزين صور المنتجات | بعد v1 |
| OD-20 | هل نحتاج permission `inventory.reserve`؟ الحجز يتم عبر `sales.confirm` | 1 |

## Lifecycles

```mermaid
stateDiagram-v2
  state "Purchase Order" as PO {
    [*] --> Draft
    Draft --> Submitted
    Submitted --> Approved
    Approved --> PartiallyReceived
    Approved --> Received
    PartiallyReceived --> Received
    Draft --> Cancelled
    Submitted --> Cancelled
    Approved --> Cancelled
    PartiallyReceived --> Closed
  }
```

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Confirmed
  Confirmed --> PartiallyFulfilled
  Confirmed --> Fulfilled
  PartiallyFulfilled --> Fulfilled
  Draft --> Cancelled
  Confirmed --> Cancelled
  PartiallyFulfilled --> Closed
```
