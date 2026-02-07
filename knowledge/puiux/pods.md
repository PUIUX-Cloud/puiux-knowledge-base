# PUIUX Pods & Stack Selection

**Version:** 1.0.0  
**Owner:** Delivery Team  
**Status:** active  
**Last updated:** 2026-02-07

---

## Overview

**الهدف:**
- اختيار Pod المناسب لكل مشروع
- اختيار Stack الأمثل
- Spawn الـ Agents الصح

**القاعدة:**
> "Pod = نوع المشروع، Stack = التقنية، Agents = الفريق"

---

## Pod Catalog

### **1. Corporate (مواقع تعريفية)**
**الوصف:**
- مواقع شركات
- مواقع شخصية
- Portfolios
- Landing pages

**الميزات الشائعة:**
- صفحات ثابتة (Home, About, Services, Contact)
- نموذج تواصل
- معرض صور/أعمال
- مدونة (اختياري)
- متعدد اللغات

**Stack المفضل:**
- **Simple:** WordPress / Static (Next.js)
- **Medium:** Laravel
- **Complex:** Laravel + React

**Agents Required:**
- PM/BA
- UX/UI
- Frontend (or WP Dev)
- Backend (optional for static)
- QA

---

### **2. E-commerce (متجر إلكتروني)**
**الوصف:**
- متجر بائع واحد
- منتجات + سلة + دفع

**الميزات الشائعة:**
- كتالوج منتجات
- سلة تسوق
- Checkout
- Payment gateway
- إدارة طلبات
- تتبع شحن

**Stack المفضل:**
- **Simple:** WooCommerce
- **Medium:** Laravel + Ecommerce package
- **Custom:** Laravel custom

**Agents Required:**
- PM/BA
- UX/UI
- Frontend
- Backend (Laravel/WP)
- QA
- **Micro-Specialist:** E-commerce Specialist (payments, shipping)

---

### **3. Marketplace (منصة متعددة البائعين)**
**الوصف:**
- عدة بائعين
- Commission system
- Vendor dashboards

**الميزات الشائعة:**
- Vendor registration
- Vendor dashboards
- Commission & payouts
- Order management (multi-vendor)
- Reviews & ratings
- Disputes handling

**Stack المفضل:**
- **Laravel** (recommended for control)
- Custom multi-vendor logic

**Agents Required:**
- PM/BA
- UX/UI
- Frontend
- Backend (Laravel)
- QA
- DevOps
- **Micro-Specialist:** Marketplace Specialist (commission, payouts)

---

### **4. SaaS (منصة خدمية)**
**الوصف:**
- تطبيق ويب
- اشتراكات
- Multi-user

**الميزات الشائعة:**
- User registration
- Subscription billing
- Role-based permissions
- Dashboards
- APIs
- Webhooks

**Stack المفضل:**
- **Laravel** + Billing (Cashier)
- **Node.js** + Stripe
- **Next.js** (frontend) + API backend

**Agents Required:**
- PM/BA
- UX/UI
- Frontend (React/Vue)
- Backend (Laravel/Node)
- QA
- DevOps
- **Micro-Specialist:** SaaS Specialist (subscriptions, billing)

---

### **5. WordPress/WooCommerce**
**الوصف:**
- مشاريع WordPress-based
- Themes + Plugins

**الميزات الشائعة:**
- Custom theme
- Custom plugins
- WooCommerce customization
- Page builders (Elementor, etc.)

**Stack:**
- **WordPress** (core)
- **WooCommerce** (for e-commerce)

**Agents Required:**
- PM/BA
- UX/UI
- **WordPress Specialist**
- QA

---

### **6. Mobile Apps**
**الوصف:**
- تطبيقات iOS/Android

**الميزات الشائعة:**
- Native or Cross-platform
- Push notifications
- Offline sync
- API integration

**Stack المفضل:**
- **Cross-platform:** Flutter / React Native
- **Native:** Swift (iOS) + Kotlin (Android)

**Agents Required:**
- PM/BA
- UX/UI
- Mobile Dev (iOS/Android/Flutter)
- Backend (API)
- QA
- **Micro-Specialist:** Mobile Specialist

---

### **7. Custom Projects**
**الوصف:**
- مشاريع غير معيارية
- احتياجات خاصة

**Stack:**
- حسب المتطلبات

**Agents:**
- يتحدد حسب المشروع

---

## Stack Selection Rules

### **Decision Matrix:**

| Project Type | Complexity | Best Stack | Alternative |
|--------------|-----------|------------|-------------|
| Corporate | Simple | WordPress | Static (Next.js) |
| Corporate | Medium | Laravel | WordPress |
| Corporate | Complex | Laravel + React | Next.js + API |
| E-commerce | Simple | WooCommerce | Shopify |
| E-commerce | Medium | Laravel Ecom | Custom Laravel |
| E-commerce | Custom | Laravel Custom | Node.js |
| Marketplace | Any | Laravel | Custom Node |
| SaaS | Any | Laravel + React | Node + Next.js |
| Mobile | Cross-platform | Flutter | React Native |
| Mobile | Native | Swift + Kotlin | - |

---

### **When to use Laravel:**
✅ Complex business logic  
✅ Custom requirements  
✅ Multi-vendor systems  
✅ SaaS platforms  
✅ Need full control  

### **When to use WordPress:**
✅ Simple corporate sites  
✅ Blog-heavy sites  
✅ Client needs WP admin  
✅ Quick turnaround  
✅ Budget-conscious  

### **When to use Node.js:**
✅ Real-time features (chat, live updates)  
✅ Microservices architecture  
✅ JavaScript-heavy team  
✅ API-first approach  

### **When to use Static (Next.js/Gatsby):**
✅ Content-focused  
✅ No dynamic backend needed  
✅ Maximum performance  
✅ Headless CMS  

---

## Complexity Levels

### **Low Complexity:**
**Indicators:**
- < 10 pages
- No user authentication
- No payments
- No custom features
- Static content

**Example:** Simple corporate website

**Estimated Time:** 2-4 weeks

---

### **Medium Complexity:**
**Indicators:**
- 10-30 pages
- User authentication
- Basic payments
- Some custom features
- Dynamic content

**Example:** E-commerce store, Corporate with member area

**Estimated Time:** 4-8 weeks

---

### **High Complexity:**
**Indicators:**
- > 30 pages
- Multi-role authentication
- Complex payments (multi-vendor, subscriptions)
- Heavy custom features
- Integrations (APIs, third-party)
- Real-time features

**Example:** Marketplace, SaaS platform

**Estimated Time:** 8-16+ weeks

---

## Spawn Rules (Micro-Specialists)

### **E-commerce Specialist:**
**Trigger:**
```
pod = "ecommerce" OR pod = "marketplace"
AND features includes ["payments", "shipping", "multi-vendor"]
```

**Knowledge:**
- Payment gateways (Stripe, PayPal, Mada, Tabby)
- Shipping integrations (Aramex, SMSA, etc.)
- Tax calculations
- Inventory management
- Commission systems (for marketplace)

---

### **Laravel Specialist:**
**Trigger:**
```
stack = "laravel"
AND complexity = "high"
```

**Knowledge:**
- Laravel architecture
- Eloquent advanced
- Queue/Jobs
- Event/Listeners
- Multi-tenancy (if needed)

---

### **WordPress Specialist:**
**Trigger:**
```
stack = "wordpress"
```

**Knowledge:**
- WordPress core
- Theme development
- Plugin development
- WooCommerce customization
- Gutenberg blocks

---

### **Security Specialist:**
**Trigger:**
```
sensitive_data = true
OR payment_handling = true
OR user_data_heavy = true
```

**Knowledge:**
- OWASP Top 10
- Penetration testing
- Security audits
- Compliance (PCI-DSS if payments)

---

### **DevOps Specialist:**
**Trigger:**
```
complexity = "high"
OR deployment_mode = "docker"
OR scaling_required = true
```

**Knowledge:**
- CI/CD setup
- Docker/Kubernetes
- Server optimization
- Monitoring/Alerts
- Auto-scaling

---

### **Performance Specialist:**
**Trigger:**
```
traffic_expected = "high"
OR performance_critical = true
```

**Knowledge:**
- Caching strategies
- Database optimization
- CDN setup
- Load balancing

---

## Required Artifacts per Pod

### **Corporate:**
- brief.md
- requirements.md (pages, features)
- ux-flows.md (navigation)
- ui-kit.md (design)
- content.md (text, images)

### **E-commerce:**
- brief.md
- requirements.md (products, features)
- ux-flows.md (user journey, checkout flow)
- ui-kit.md
- payment-integration.md (gateway details)
- shipping-integration.md (shipping providers)

### **Marketplace:**
- brief.md
- requirements.md
- ux-flows.md (buyer flow, vendor flow)
- ui-kit.md
- payment-integration.md
- commission-rules.md
- vendor-onboarding.md

### **SaaS:**
- brief.md
- requirements.md
- architecture.md (system design)
- ux-flows.md
- ui-kit.md
- api-contracts.md
- subscription-billing.md

---

## Examples (3 Scenarios)

### **Scenario 1: Simple Corporate Site**
**Input:**
- Client needs: 5-page corporate website
- Budget: Low
- Timeline: 2 weeks

**Decision:**
- **Pod:** Corporate
- **Complexity:** Low
- **Stack:** WordPress
- **Agents:** PM/BA, UX/UI, WordPress Dev, QA
- **No micro-specialists needed**

---

### **Scenario 2: E-commerce Store**
**Input:**
- Client needs: Online store, 50 products, Mada payments
- Budget: Medium
- Timeline: 6 weeks

**Decision:**
- **Pod:** E-commerce
- **Complexity:** Medium
- **Stack:** WooCommerce (or Laravel if custom)
- **Agents:** PM/BA, UX/UI, Frontend, Backend, QA
- **Micro-specialists:** E-commerce Specialist (payments)

---

### **Scenario 3: Multi-Vendor Marketplace**
**Input:**
- Client needs: Marketplace for vendors, commission system
- Budget: High
- Timeline: 12 weeks

**Decision:**
- **Pod:** Marketplace
- **Complexity:** High
- **Stack:** Laravel
- **Agents:** PM/BA, UX/UI, Frontend, Laravel Specialist, QA, DevOps
- **Micro-specialists:** Marketplace Specialist, Security Specialist

---

## TODO Items

- [ ] TODO (vNext): Add more pod types (Education, Healthcare, etc.)
- [ ] TODO (examples): Real project examples per pod
- [ ] TODO (pricing): Cost estimation per pod/complexity

---

**DoD للملف الآن:**
✅ Pod catalog (7 types)  
✅ Stack selection matrix  
✅ Complexity levels (low/medium/high)  
✅ Spawn rules for micro-specialists  
✅ Required artifacts per pod  
✅ 3 real-world scenarios

_هذا الدليل يضمن اختيار Pod وStack صحيح لكل مشروع._
