# PUIUX Design System

**Version:** 1.0.0  
**Owner:** Design Team (UX/UI)  
**Status:** active  
**Last updated:** 2026-02-07

---

## Overview

**الهدف:**
- تصميم موحد عبر كل المشاريع
- تقليل وقت التصميم والتطوير
- Handoff سلس بين Design و Engineering

**القاعدة:**
> "كل component له specification واضحة - مفيش 'شوف كده وطبق'"

---

## Brand Principles

**PUIUX Design Pillars:**
1. **احترافي** - تصميم نظيف وواضح
2. **سهل الاستخدام** - UX بسيط ومباشر
3. **موثوق** - يعطي ثقة للعميل
4. **سريع** - Performance أولوية

**Tone:**
- رسمي لكن ودود
- واضح بدون تعقيد
- يخدم الهدف

---

## Layout & Grids

### **Grid System:**
- **Desktop:** 12 columns
- **Tablet:** 8 columns
- **Mobile:** 4 columns

### **Spacing Scale:**
```
4px  - xs  (tight spacing)
8px  - sm  (small gaps)
16px - md  (default spacing)
24px - lg  (section spacing)
32px - xl  (large gaps)
48px - 2xl (major sections)
64px - 3xl (page sections)
```

### **Breakpoints:**
```
mobile:  < 640px
tablet:  640px - 1024px
desktop: > 1024px
wide:    > 1440px
```

---

## Typography Rules

### **Font Family:**
- **Primary:** System fonts (SF Pro/Segoe UI/Roboto)
- **Arabic:** Cairo / Tajawal
- **Code:** Fira Code / JetBrains Mono

### **Scale:**
```
h1: 48px / 3rem   (Hero titles)
h2: 36px / 2.25rem (Page titles)
h3: 28px / 1.75rem (Section titles)
h4: 24px / 1.5rem  (Subsections)
h5: 20px / 1.25rem (Cards/panels)
h6: 16px / 1rem    (Small headings)

body: 16px / 1rem  (Default)
small: 14px / 0.875rem
xs: 12px / 0.75rem
```

### **Line Height:**
- Headings: 1.2 - 1.4
- Body: 1.6
- Small: 1.5

### **Font Weight:**
```
400 - regular (body text)
500 - medium (emphasis)
600 - semibold (headings)
700 - bold (strong emphasis)
```

---

## Color Tokens

### **Brand Colors:**
```
Primary:   #0066CC (PUIUX Blue)
Secondary: #00C896 (Success Green)
Accent:    #FF6B35 (Call-to-action Orange)
```

### **Neutrals:**
```
Gray-50:  #FAFAFA (Backgrounds)
Gray-100: #F4F4F5 (Subtle backgrounds)
Gray-200: #E4E4E7 (Borders)
Gray-300: #D4D4D8 (Disabled)
Gray-400: #A1A1AA (Placeholders)
Gray-500: #71717A (Secondary text)
Gray-600: #52525B (Body text)
Gray-700: #3F3F46 (Headings)
Gray-800: #27272A (Dark headings)
Gray-900: #18181B (Black)
```

### **Semantic Colors:**
```
Success: #10B981 (Green)
Warning: #F59E0B (Amber)
Error:   #EF4444 (Red)
Info:    #3B82F6 (Blue)
```

### **TODO (vNext):**
- [ ] Dark mode palette
- [ ] Accessibility contrast ratios
- [ ] Brand color variations

---

## Components List

### **Core Components:**

#### **1. Buttons**
**Variants:**
- Primary (filled, brand color)
- Secondary (outlined)
- Ghost (text only)
- Danger (destructive actions)

**States:**
- Default
- Hover
- Active
- Disabled
- Loading

**Sizes:**
- sm (32px height)
- md (40px height)
- lg (48px height)

---

#### **2. Forms**
**Elements:**
- Text input
- Textarea
- Select dropdown
- Checkbox
- Radio
- Toggle switch
- File upload

**States:**
- Default
- Focus
- Error
- Disabled
- Success

**Validation:**
- Inline error messages (below field)
- Success indicators
- Required field markers (*)

---

#### **3. Cards**
**Structure:**
- Header (optional)
- Body
- Footer (optional)

**Variants:**
- Default (with shadow)
- Outlined
- Flat

---

#### **4. Tables**
**Features:**
- Sortable headers
- Pagination
- Row selection
- Action buttons
- Empty state
- Loading state

---

#### **5. Modals**
**Structure:**
- Overlay (backdrop)
- Container
- Header (with close button)
- Body
- Footer (actions)

**Sizes:**
- sm (400px)
- md (600px)
- lg (800px)
- full (responsive)

---

#### **6. Alerts/Notifications**
**Types:**
- Success
- Warning
- Error
- Info

**Placements:**
- Inline (within content)
- Toast (top-right corner)
- Banner (top of page)

---

### **TODO (examples):**
- [ ] Component library links (Figma/Storybook)
- [ ] Code snippets for each component
- [ ] Interactive examples

---

## UX Rules

### **Validation:**
- Show errors **after** user leaves field (onBlur)
- Never block submit - show all errors after attempt
- Success indicators for correct inputs

### **Empty States:**
```
Required elements:
- Icon/illustration
- Clear message: "No items yet"
- Action: "Add your first item"
```

### **Loading States:**
```
Short actions (<2s): Spinner
Long actions (>2s): Progress bar + message
Background: Skeleton loaders
```

### **Error States:**
```
User-facing errors:
- Clear message (what went wrong)
- Why it happened
- How to fix it
- Retry button (if applicable)

Never show technical errors to users.
```

---

## Handoff Checklist

**قبل تسليم التصميم للـ Engineering:**

### **Design Files:**
- [ ] All screens/states designed
- [ ] Components documented
- [ ] Spacing/sizing specified
- [ ] Colors from design tokens
- [ ] Fonts specified
- [ ] Icons exported

### **Assets:**
- [ ] Images optimized (WebP/AVIF)
- [ ] Icons in SVG
- [ ] Logos in multiple formats
- [ ] Favicon set

### **Documentation:**
- [ ] UX flows documented
- [ ] Interactions specified
- [ ] Animations described
- [ ] Responsive behavior defined

### **Handoff Artifact:**
```markdown
# Handoff: [Project Name]

## Design Files
- Figma: [link]
- Assets: [folder]

## Key Interactions
1. [Interaction 1]
2. [Interaction 2]

## Notes
- [Special considerations]

## Approval
- [x] UX approved
- [x] UI approved
- [ ] Engineering reviewed
```

---

## TODO Items

- [ ] TODO (vNext): Links to Figma library
- [ ] TODO (examples): Component showcase
- [ ] TODO (stack-specific): Tailwind/Bootstrap mappings
- [ ] TODO (a11y): Accessibility guidelines (WCAG)

---

**DoD للملف الآن:**
✅ Brand principles واضحة  
✅ Layout & spacing محددين  
✅ Typography scale كاملة  
✅ Color tokens موجودة  
✅ Components list شاملة  
✅ UX rules واضحة (validation, empty, loading, error states)  
✅ Handoff checklist جاهزة للاستخدام

_هذا النظام هو لغة التصميم الموحدة - كل مشروع يبدأ من هنا._
