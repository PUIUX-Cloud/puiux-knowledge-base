# PUIUX Sales Playbook

**Version:** 1.0.0  
**Owner:** Sales Team  
**Status:** active  
**Last updated:** 2026-02-07

---

## Overview

**الهدف:**
- تأهيل العملاء المناسبين
- Discovery شامل
- عروض واضحة واحترافية
- إغلاق سريع وفعال

**الأسلوب:**
- احترافي لكن ودود
- مباشر وواضح
- مستمع جيد (نفهم قبل ما نقترح)
- مساعد (مش بائع ضاغط)

**القاعدة:**
> "نبيع الحل المناسب، مش أغلى حاجة"

---

## Tone & Principles

### **PUIUX Sales Voice:**
**نحن:**
- ✅ محترفين
- ✅ واضحين
- ✅ متفهمين
- ✅ صادقين

**لسنا:**
- ❌ متعجلين
- ❌ مبالغين
- ❌ ضاغطين
- ❌ غامضين

### **Communication Style:**
```
❌ Bad:
"منتجنا الأفضل في السوق! اطلب الآن!"

✅ Good:
"بناءً على احتياجاتك، نقترح حل X لأنه يحقق Y. هل ده مناسب؟"
```

---

## PS0: Lead Qualification

### **الهدف:**
تحديد إذا كان العميل qualified - نوفر وقت الطرفين.

### **Qualification Script:**
```
"أهلاً بك في PUIUX! سعيد بخدمتك 🤖

عشان أقدر أساعدك بشكل أفضل، ممكن أعرف:

1️⃣ نوع المشروع؟
   (موقع تعريفي / متجر / منصة خدمات / تطبيق / غيره)

2️⃣ الهدف الأساسي؟
   (عملاء جدد / زيادة مبيعات / تحسين خدمة / أتمتة / غيره)

3️⃣ الميزانية التقريبية؟
   (عشان أقترح الحل المناسب)

4️⃣ الوقت المتاح للإطلاق؟
   (أسبوعين / شهر / 3 شهور / مفتوح)
```

### **Qualification Criteria:**
```javascript
function isQualified(lead) {
  // Must have:
  const hasNeed = lead.projectType !== null;
  const hasBudget = lead.budget > MIN_PROJECT_BUDGET;
  const hasTimeline = lead.timeline !== 'undefined';
  
  // Bonus:
  const hasDecisionPower = lead.role === 'owner' || lead.role === 'manager';
  
  return hasNeed && hasBudget && hasTimeline;
}
```

### **Disqualification (مهذب):**
```
"شكراً على التواصل!

للأسف المشروع ده خارج تخصصنا الحالي / الميزانية أقل من الحد الأدنى لنا.

أقترح عليك [alternative solution] - ممكن تكون مناسبة أكثر.

نتمنى لك التوفيق! 🙏"
```

---

## PS1: Discovery

### **الهدف:**
فهم عميق لاحتياجات العميل - نبني الحل الصح.

### **Discovery Script (موقع تعريفي مثال):**
```
"ممتاز! خلينا ندخل في التفاصيل:

🎯 الهدف والجمهور:
- الهدف الرئيسي من الموقع؟
- الجمهور المستهدف؟ (محلي/إقليمي/عالمي)
- المنافسين الرئيسيين؟

📄 المحتوى:
- الصفحات المطلوبة؟ (رئيسية، من نحن، خدمات، تواصل، مدونة...)
- عندك المحتوى جاهز؟ ولا محتاج مساعدة؟
- لغات الموقع؟ (عربي، إنجليزي، ثنائي...)

🎨 التصميم:
- عندك هوية بصرية (شعار، ألوان)؟
- أمثلة مواقع عجبتك؟
- الأسلوب المفضل؟ (حديث، كلاسيكي، minimal...)

⚙️ الوظائف:
- نموذج تواصل؟
- تكامل مع WhatsApp/Email؟
- Analytics (تتبع الزوار)؟
- أي ميزات إضافية؟

⏰ الوقت والميزانية:
- الموعد المستهدف للإطلاق؟
- الميزانية المحددة؟
- أولويات (لو الميزانية محدودة)؟
```

### **Discovery for E-commerce:**
```
(نفس الأسئلة العامة +)

🛒 المنتجات:
- عدد المنتجات التقريبي؟
- تصنيفات؟
- متغيرات (مقاسات، ألوان)؟

💳 الدفع والشحن:
- طرق الدفع المطلوبة؟ (Visa, Mada, تحويل، عند الاستلام...)
- الشحن؟ (محلي، دولي، شركات شحن معينة...)
- نظام الضرائب؟

📊 الإدارة:
- مين هيدير المتجر؟ (عدد المستخدمين)
- تكامل مع نظام مخزون موجود؟
```

### **Discovery Outcome:**
**Artifacts:**
- `docs/presales/brief.md` (ملخص شامل)
- `docs/presales/discovery-notes.md` (التفاصيل كاملة)

**Next Step:**
> "ممتاز! عندي صورة واضحة دلوقتي. هحضرلك عرض تفصيلي خلال [24-48 ساعة] فيه:
> - الحل التقني المقترح
> - التكلفة الدقيقة
> - الجدول الزمني
> - الخطوات القادمة
> 
> هل ده مناسب؟"

---

## PS2-PS3: Proposal Delivery

### **Proposal Components:**
1. **Technical Proposal** (ماذا سنبني)
2. **Financial Proposal** (التكلفة)
3. **Timeline** (الجدول الزمني)
4. **Voice Narration** (شرح صوتي 2-3 دقائق)
5. **Interactive Page** (صفحة تفاعلية بكل ما سبق)

### **Delivery Message:**
```
"تفضل العرض التفصيلي لمشروعك:

📄 العرض التقني - [link]
💰 العرض المالي - [link]
📅 الجدول الزمني - [link]
🎧 شرح صوتي (3 دقائق) - [link]
🌐 عرض تفاعلي كامل - [link]

راجع العرض بهدوء، ولو عندك أي استفسار أنا هنا!

متى تقدر تعطيني رأيك؟"
```

### **Follow-up:**
```
Day 1: إرسال العرض
Day 2: "وصلك العرض؟ كل حاجة واضحة؟"
Day 4: "إيه رأيك في العرض؟ عندك استفسارات؟"
Day 7: "لسه مهتم بالمشروع؟"
```

---

## Objection Handling

### **السعر غالي:**
```
"أفهم تماماً. خليني أوضحلك القيمة:

العرض شامل:
- [Feature 1]
- [Feature 2]
- [Feature 3]
- دعم فني لمدة X
- تدريب على النظام

لو الميزانية محدودة، ممكن نبدأ بـ:
- [Phase 1 features]
- ونضيف الباقي لاحقاً

هل ده يناسبك؟"
```

### **الوقت طويل:**
```
"الجدول الزمني مبني على:
- [Reason 1: Discovery + Design]
- [Reason 2: Development + Testing]
- [Reason 3: Quality assurance]

لو محتاج أسرع، ممكن:
- نبدأ بـ MVP (المزايا الأساسية)
- نطلق في [shorter timeline]
- ونضيف الباقي لاحقاً

هل ده أفضل؟"
```

### **"عايز أفكر":**
```
"طبيعي جداً! خد وقتك.

ممكن أعرف إيه اللي محتاج توضيح أكتر؟
- التقنية؟
- التكلفة؟
- الجدول الزمني؟
- غيره؟

عشان أقدر أساعدك تاخد القرار الصح."
```

### **"عندي عرض أرخص":**
```
"ممتاز إنك بتقارن! ده قرار حكيم.

خليني أوضحلك الفرق:

عرضنا شامل:
- [Quality point 1]
- [Quality point 2]
- [Support/warranty]

مش بس سعر - جودة + دعم + استمرارية.

لو تقدر تشاركني العرض الآخر (بدون تفاصيل الشركة)، أقدر أوضحلك الفرق بدقة."
```

---

## PS3.5: Proposal Acceptance

### **Explicit Acceptance Script:**
```
"ممتاز! سعيد إنك موافق على العرض.

قبل ما ننتقل للعقد الرسمي، خليني أتأكد إننا على نفس الصفحة:

✅ السعر: [XX ريال]
✅ المدة: [X أسابيع]
✅ النطاق: [ملخص الميزات]
✅ شروط الدفع: [دفعة أولى X% + باقي على مراحل]

كل ده صحيح ومتفقين عليه؟ (نعم/لا)

لو نعم، أرسلك العقد الرسمي خلال ساعات."
```

**Artifact:** `docs/presales/proposal-acceptance.md`

---

## Handoff to Legal/Finance

### **بعد Proposal Acceptance:**
```
Internal handoff:
1. Legal Agent → يجهز العقد
2. Sales Agent → يتابع التوقيع
3. Finance Agent → يصدر الفاتورة بعد التوقيع
4. Sales Agent → يتابع الدفع
```

### **Post-Payment:**
```
"🎉 تم استلام الدفعة بنجاح!

مبروك، المشروع بدأ رسمياً.

هيتواصل معاك [PM name/team] خلال 24 ساعة لبدء التنفيذ.

أنا هنا لو احتجت أي مساعدة!"
```

---

## Sales Metrics

### **Key Metrics:**
```
Lead → Qualified: > 60%
Qualified → Proposal: > 80%
Proposal → Acceptance: > 40%
Acceptance → Contract: > 90%
Contract → Payment: > 95%

Overall Conversion: > 20%
```

### **Timeframes:**
```
Lead → Qualified: < 24h
Qualified → Proposal: < 48h
Proposal → Acceptance: < 7 days
Acceptance → Contract: < 24h
Contract → Payment: < 3 days
```

---

## TODO Items

- [ ] TODO (examples): Successful sales conversations
- [ ] TODO (regional): Saudi Arabia vs Egypt differences
- [ ] TODO (vNext): Upsell/cross-sell strategies
- [ ] TODO (templates): Email templates for each stage

---

**DoD للملف الآن:**
✅ Tone & principles واضحة  
✅ PS0 qualification script جاهز  
✅ PS1 discovery scripts (corporate + ecommerce)  
✅ Proposal delivery process  
✅ Objection handling scenarios  
✅ PS3.5 explicit acceptance script  
✅ Handoff process محدد  
✅ Metrics معيارية

_هذا الـ Playbook يضمن تجربة مبيعات احترافية ومتسقة - كل عميل يستحق نفس الجودة._
