# PUIUX Delivery Playbook

**Version:** 1.0.0  
**Owner:** PM/Delivery Team  
**Status:** active  
**Last updated:** 2026-02-07

---

## Overview

**Core Principles:**
- **Artifacts-first** - كل معلومة في ملف، مش في الشات
- **Stage-Gated** - كل stage لها gate criteria، مفيش تخطي
- **No delivery before payment** - Payment verification هو Gate إجباري

**القاعدة الذهبية:**
> "أي Agent يشتغل = يقرأ Artifact محدد ويكتب Artifact محدد"

---

## Stage Map

### **Presales Stages (قبل التنفيذ)**

#### **PS0: Lead Intake**
- **Owner:** Sales Agent
- **Input:** استفسار العميل
- **Tasks:**
  - أسئلة تأهيل سريعة
  - تحديد نوع المشروع
  - ميزانية تقريبية
  - Qualified/Not decision
- **Artifacts:**
  - `docs/presales/lead-brief.md`
- **Gate:** `lead_qualified = true`

---

#### **PS1: Discovery**
- **Owner:** Sales Agent + BA
- **Input:** `lead-brief.md`
- **Tasks:**
  - أسئلة discovery مفصلة
  - جمع Scope واضح
  - أمثلة ومنافسين
  - قيود وتوقعات
- **Artifacts:**
  - `docs/presales/brief.md`
  - `docs/presales/discovery-notes.md`
- **Gate:** `scope_clear = true`

---

#### **PS2: Proposal Preparation**
- **Owner:** Presales Specialist + PM
- **Input:** `brief.md`
- **Tasks:**
  - حساب التكلفة والوقت
  - إعداد عرض مالي
  - إعداد عرض تقني
  - Timeline + Deliverables
  - Payment terms
- **Artifacts:**
  - `docs/presales/proposal-financial.md`
  - `docs/presales/proposal-technical.md`
  - `docs/presales/timeline.md`
- **Gate:** `proposal_ready = true`

---

#### **PS3: Interactive Proposal Delivery**
- **Owner:** Sales Agent + Voice Agent
- **Input:** `proposal-*.md`
- **Tasks:**
  - توليد proposal script
  - تحويل لـ TTS audio
  - إنشاء صفحة تفاعلية
  - إرسال للعميل
- **Artifacts:**
  - `docs/presales/proposal-script.md`
  - `docs/presales/proposal-audio.mp3`
  - `docs/presales/proposal-interactive.html`
- **Gate:** `client_reviewed = true`

---

#### **PS3.5: Proposal Acceptance** 🔒
- **Owner:** Sales Agent
- **Input:** Client response
- **Tasks:**
  - تأكيد موافقة العميل رسمياً على:
    - السعر
    - المدة
    - نطاق العمل
    - شروط الدفع
  - تسجيل الموافقة
- **Artifacts:**
  - `docs/presales/proposal-acceptance.md`
- **Gate:** `proposal_accepted = true`
- **Critical:** لو مفيش موافقة صريحة، ممنوع الانتقال للعقد

---

#### **PS4: Contract Generation**
- **Owner:** Legal Agent
- **Input:** `proposal-acceptance.md`
- **Tasks:**
  - توليد عقد ببيانات العميل
  - مراجعة قانونية
  - إرسال للعميل
  - انتظار التوقيع
- **Artifacts:**
  - `docs/legal/contract.md`
  - `docs/legal/contract.pdf`
- **Gate:** `contract_signed = true`

---

#### **PS5: Invoice & Payment Verification** 🔒🔒
- **Owner:** Finance Agent
- **Input:** `contract.pdf` (signed)
- **Tasks:**
  - إصدار فاتورة الدفعة الأولى
  - إرسال بيانات التحويل
  - استلام إثبات التحويل
  - التحقق المالي (يدوي أو تلقائي)
  - تسجيل "Payment Verified"
- **Artifacts:**
  - `docs/billing/invoice-0001.md`
  - `docs/billing/invoice-0001.pdf`
  - `docs/billing/payments.log`
  - `docs/billing/payment-proofs/payment-001.pdf` (من العميل)
- **Gate:** `payment_verified = true` 🔒
- **Critical Rule:**
  > **Delivery Stages تظل LOCKED حتى يتحقق الدفع**

---

### **Delivery Stages (بعد تحقق الدفع)**

#### **Stage 0: Intake (Project Kickoff)**
- **Unlock Condition:** `payment_verified = true`
- **Owner:** Orchestrator
- **Tasks:**
  - إنشاء Repo/Project
  - Setup team
  - Kickoff meeting
- **Artifacts:**
  - `docs/artifacts/project-brief.md`
- **Gate:** `project_setup_complete = true`

---

#### **Stage 1: Requirements**
- **Owner:** BA Agent
- **Input:** `project-brief.md`
- **Tasks:**
  - كتابة BRD/SRS
  - User stories
  - Acceptance criteria
- **Artifacts:**
  - `docs/artifacts/requirements.md`
  - `docs/artifacts/acceptance-criteria.md`
- **Gate:**
  - `requirements.md` exists
  - `acceptance-criteria.md` complete
  - Client approval received

---

#### **Stage 2: Design**
- **Owner:** UX/UI Agent
- **Input:** `requirements.md`
- **Tasks:**
  - UX flows
  - Wireframes
  - UI designs
  - Design handoff
- **Artifacts:**
  - `docs/artifacts/ux-flows.md`
  - `docs/artifacts/ui-kit.md`
- **Gate:**
  - UX flows approved
  - UI designs complete
  - Handoff checklist signed

---

#### **Stage 3: Build**
- **Owner:** Engineering Agents
- **Input:** `ui-kit.md`, `requirements.md`
- **Tasks:**
  - Architecture
  - Implementation
  - Code review
- **Artifacts:**
  - `docs/artifacts/architecture.md`
  - `docs/artifacts/api-contracts.md`
- **Gate:**
  - All features implemented
  - Code reviews passed
  - Build successful

---

#### **Stage 4: QA**
- **Owner:** QA Agent
- **Input:** Build artifacts
- **Tasks:**
  - Test execution
  - Bug reporting
  - Regression
- **Artifacts:**
  - `docs/artifacts/test-plan.md`
  - `docs/artifacts/test-results.md`
- **Gate:**
  - All critical tests passed
  - No blocking bugs
  - UAT approved

---

#### **Stage 5: Release**
- **Owner:** DevOps Agent
- **Input:** Approved build
- **Tasks:**
  - Deployment
  - Smoke tests
  - Handover
- **Artifacts:**
  - `docs/artifacts/release-checklist.md`
  - `docs/ops/deploy-notes.md`
- **Gate:**
  - Production deployed
  - Smoke tests passed
  - Client signed off

---

## Definition of Done (Global)

**كل Stage لازم:**
1. ✅ كل الـ Artifacts المطلوبة موجودة
2. ✅ Gate Criteria محققة 100%
3. ✅ Review/Approval تمت
4. ✅ Handoff للـ Stage التالي واضح

**ممنوع:**
- ❌ تخطي Stage
- ❌ Artifacts ناقصة
- ❌ "Mental notes" (كل حاجة لازم تتكتب)

---

## Gate Rules

### **Payment Gate (أهم Gate):**
```typescript
function canStartDelivery(project: Project): boolean {
  return project.status.presales.payment_verified === true;
}
```

### **Stage Transition:**
```typescript
function canMoveToNextStage(currentStage: Stage): boolean {
  // كل الـ Gate Criteria لازم true
  return currentStage.gateCriteria.every(c => c.met === true);
}
```

---

## Handoffs

**مين يكتب إيه:**

| Stage | Agent | Input Artifact | Output Artifact |
|-------|-------|---------------|-----------------|
| PS0 | Sales | client message | lead-brief.md |
| PS1 | Sales+BA | lead-brief.md | brief.md |
| PS2 | Presales | brief.md | proposal-*.md |
| PS3 | Sales+Voice | proposal-*.md | proposal-interactive.html |
| PS3.5 | Sales | client response | proposal-acceptance.md |
| PS4 | Legal | proposal-acceptance.md | contract.pdf |
| PS5 | Finance | contract.pdf | invoice-*.pdf |
| S0 | Orchestrator | payment verified | project-brief.md |
| S1 | BA | project-brief.md | requirements.md |
| S2 | UX/UI | requirements.md | ux-flows.md, ui-kit.md |
| S3 | Engineering | ui-kit.md | architecture.md, code |
| S4 | QA | code | test-results.md |
| S5 | DevOps | approved build | deploy-notes.md |

---

## Escalation & Decision Protocol

### **Decision Levels:**

**Level 1: Agent Autonomous**
- Scope: تقني ضمن المعايير
- Resolver: Agent نفسه
- Examples: اختيار component، package معتمد

**Level 2: Orchestrator**
- Scope: تعارض تقني/تنفيذي
- Resolver: Orchestrator
- Timeout: 5 دقائق
- Examples: UX vs Backend conflict, Performance vs Feature

**Level 3: Human (م. محمود)**
- Scope: يغير Scope/Budget/Timeline
- Resolver: م. محمود
- Notification: فوري
- Examples: Feature إضافية، تغيير Stack، Security risk

### **Anti-Deadlock Rule:**
```
لو Decision استغرق > 5 دقائق:
  → Orchestrator يختار Temporary Decision
  → يسجل في decisions.log
  → يصعّد للـ Human لو threshold اتخطى
```

---

## TODO Items

- [ ] TODO (vNext): تفاصيل لكل Pod (E-commerce, Marketplace, SaaS)
- [ ] TODO (examples): أمثلة حقيقية لكل Stage
- [ ] TODO (stack-specific): Laravel vs Node vs WordPress workflows
- [ ] TODO (metrics): KPIs لكل Stage

---

**DoD للملف الآن:**
✅ Stage list كاملة (PS0-PS5 + S0-S5)  
✅ Gates محددة بوضوح  
✅ Artifact mapping واضح  
✅ DoD Global محدد  
✅ Payment Gate إجباري ومكتوب  
✅ Handoffs واضحة  
✅ Decision protocol موجود

_هذا الـ Playbook هو القلب النابض للنظام - كل شيء يمر من هنا._
