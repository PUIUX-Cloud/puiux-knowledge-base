# PUIUX Engineering Standards

**Version:** 1.0.0  
**Owner:** Engineering Team  
**Status:** active  
**Last updated:** 2026-02-07

---

## Overview

**الهدف:**
- كود نظيف وقابل للصيانة
- Security by design
- Performance baseline محترم
- Deploy آمن ومنظم

**القاعدة:**
> "No deploy to production unless: PS5 payment_verified=true AND PR approved AND CI green"

---

## Repo Conventions

### **Branching Strategy:**
```
main        → Production (protected)
develop     → Staging (protected)
feature/*   → New features
hotfix/*    → Emergency fixes
```

### **Branch Protection Rules:**
**main:**
- ❌ Direct pushes forbidden
- ✅ PR required
- ✅ 1+ review required
- ✅ CI must pass
- ✅ Up-to-date with base

**develop:**
- ❌ Direct pushes forbidden
- ✅ PR required
- ✅ CI must pass

---

### **Commit Messages:**
```
Format: <type>(<scope>): <subject>

Types:
- feat:     New feature
- fix:      Bug fix
- docs:     Documentation
- style:    Formatting (no code change)
- refactor: Code restructure
- test:     Add/update tests
- chore:    Build/tooling

Examples:
feat(auth): add password reset flow
fix(checkout): handle empty cart edge case
docs(readme): update deployment instructions
```

---

### **Pull Request Template:**
```markdown
## Description
[What does this PR do?]

## Type
- [ ] Feature
- [ ] Bug Fix
- [ ] Refactor
- [ ] Documentation

## Checklist
- [ ] Code follows style guide
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No console.log/dd() left
- [ ] Secrets not hardcoded

## Related Issues
Closes #[issue-number]

## Screenshots (if UI changes)
[Add screenshots]
```

---

## Code Quality

### **Linting & Formatting:**
**Required tools:**
- **JavaScript/TypeScript:** ESLint + Prettier
- **PHP:** PHP CS Fixer / Laravel Pint
- **CSS:** Stylelint

**Pre-commit hooks:**
```bash
# .husky/pre-commit
npm run lint
npm run format:check
```

---

### **Code Review Checklist:**
**Reviewer must verify:**
- [ ] Code follows project structure
- [ ] No hardcoded values (use env/config)
- [ ] Error handling present
- [ ] No sensitive data in logs
- [ ] No TODO comments without ticket
- [ ] Tests cover main paths
- [ ] Performance considerations (N+1 queries, etc.)
- [ ] Security review (SQL injection, XSS, CSRF)

---

## Environment Management

### **Environments:**
```
development  → Local machine
staging      → staging.{client}.puiux.cloud
production   → {client}.puiux.cloud (or custom domain)
```

### **Environment Variables:**
**Required in all environments:**
```env
APP_ENV=production|staging|development
APP_DEBUG=false (production/staging)
APP_URL=https://...

DB_HOST=...
DB_DATABASE=...
DB_USERNAME=...
DB_PASSWORD=...

# Never commit .env files to Git
```

---

## Secrets Management

**Rules:**
1. ❌ **Never** commit secrets to Git
2. ❌ **Never** hardcode API keys in code
3. ✅ Use GitHub Secrets for CI/CD
4. ✅ Use environment variables
5. ✅ Rotate secrets regularly

**GitHub Secrets:**
```
Required secrets for deploy:
- SERVER_HOST
- SERVER_USER
- SSH_PRIVATE_KEY
- (stack-specific: DB credentials, API keys, etc.)
```

---

## Logging & Error Handling

### **Logging Levels:**
```
ERROR   - Critical errors (500s, exceptions)
WARNING - Recoverable issues
INFO    - General info (user actions)
DEBUG   - Development only (never in production)
```

### **Error Handling:**
**User-facing errors:**
```javascript
// ❌ Bad
throw new Error("Database connection failed");

// ✅ Good
throw new UserFacingError("Unable to save your changes. Please try again.");
```

**Backend logging:**
```php
// Laravel example
Log::error('Payment processing failed', [
    'user_id' => $user->id,
    'order_id' => $order->id,
    'error' => $exception->getMessage()
]);
```

**Never log:**
- Passwords
- API keys
- Credit card numbers
- Personal sensitive data

---

## API Standards

### **REST Conventions:**
```
GET    /api/users         → List users
GET    /api/users/{id}    → Get user
POST   /api/users         → Create user
PUT    /api/users/{id}    → Update user (full)
PATCH  /api/users/{id}    → Update user (partial)
DELETE /api/users/{id}    → Delete user
```

### **Response Format:**
```json
// Success
{
  "success": true,
  "data": { ... },
  "message": "User created successfully"
}

// Error
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": { ... }
  }
}
```

### **Status Codes:**
```
200 - OK (success)
201 - Created
400 - Bad Request (validation)
401 - Unauthorized
403 - Forbidden
404 - Not Found
422 - Unprocessable Entity
500 - Internal Server Error
```

---

## Security Baseline

### **OWASP Top 10 Protection:**

**1. Injection (SQL, NoSQL, etc.):**
```php
// ❌ Bad
$users = DB::select("SELECT * FROM users WHERE email = '$email'");

// ✅ Good
$users = DB::table('users')->where('email', $email)->get();
```

**2. Broken Authentication:**
- Use framework auth (Laravel/Passport, NextAuth)
- Enforce strong passwords
- Rate limiting on login
- Session timeout

**3. Sensitive Data Exposure:**
- HTTPS only (force redirect)
- Encrypt sensitive DB fields
- No sensitive data in URLs

**4. XSS (Cross-Site Scripting):**
```javascript
// ❌ Bad
element.innerHTML = userInput;

// ✅ Good
element.textContent = userInput;
// OR use framework escaping (React/Vue auto-escape)
```

**5. CSRF:**
```html
<!-- Laravel example -->
<form method="POST">
  @csrf
  <!-- form fields -->
</form>
```

**6. Security Misconfiguration:**
- Disable debug mode in production
- Remove default credentials
- Keep dependencies updated

**7-10:** TODO (vNext) - detailed guides

---

### **Rate Limiting:**
```
API endpoints:
- Auth: 5 requests/min
- General: 60 requests/min
- Writes: 30 requests/min
```

---

## Performance Baseline

### **Response Times:**
```
API:        < 200ms (p95)
Page load:  < 3s (Lighthouse)
TTFB:       < 600ms
```

### **Optimization Checklist:**
- [ ] Database indexes on frequent queries
- [ ] Eager loading (avoid N+1)
- [ ] Caching (Redis/Memcached)
- [ ] Image optimization (WebP, lazy loading)
- [ ] CDN for static assets
- [ ] Minify CSS/JS
- [ ] Gzip/Brotli compression

### **Database:**
```sql
-- ❌ Bad (N+1)
foreach ($users as $user) {
    $user->posts; // Query per user
}

-- ✅ Good (Eager loading)
$users = User::with('posts')->get();
```

---

## Deployment Rules

### **Critical Deployment Gate:**
```
⛔ NO DEPLOY TO PRODUCTION unless:

1. ✅ PS5 payment_verified = true (من Presales)
2. ✅ PR approved (من reviewer)
3. ✅ CI pipeline green (tests passed)
4. ✅ Staging tested successfully
```

### **Deployment Checklist:**
**Pre-deploy:**
- [ ] Backup database
- [ ] Run migrations on staging first
- [ ] Test critical flows
- [ ] Check environment variables
- [ ] Verify SSL certificate

**Deploy:**
- [ ] Pull latest code
- [ ] Install dependencies
- [ ] Run migrations
- [ ] Clear caches
- [ ] Restart services

**Post-deploy:**
- [ ] Smoke test (login, main flows)
- [ ] Check error logs
- [ ] Monitor performance
- [ ] Notify team

---

### **Rollback Plan:**
```bash
# Keep previous release
/var/www/{domain}/
  ├── current -> releases/20260207-1234
  ├── releases/
  │   ├── 20260207-1234/
  │   ├── 20260206-5678/  (previous)
  └── shared/

# Rollback command
ln -sfn releases/20260206-5678 current
systemctl reload php-fpm nginx
```

---

## Stack-Specific Standards

### **Laravel:**
```php
// Use Form Requests for validation
class StoreUserRequest extends FormRequest {
    public function rules() {
        return [
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8'
        ];
    }
}

// Use Eloquent ORM (not raw queries)
// Use Jobs for long tasks
// Use Events for decoupling
```

### **Node.js/Express:**
```javascript
// Use middleware for validation
// Use async/await (not callbacks)
// Use environment variables
// Use helmet.js for security headers
```

### **WordPress:**
```php
// Sanitize all inputs
$safe = sanitize_text_field($_POST['field']);

// Escape all outputs
echo esc_html($user_input);

// Use nonces for forms
wp_nonce_field('action_name');

// Keep plugins/themes updated
```

---

## TODO Items

- [ ] TODO (stack-specific): React/Next.js standards
- [ ] TODO (stack-specific): Vue/Nuxt standards
- [ ] TODO (examples): Code review examples (good/bad)
- [ ] TODO (vNext): OWASP 7-10 detailed guides
- [ ] TODO (metrics): Performance monitoring setup

---

**DoD للملف الآن:**
✅ Repo conventions (branching, commits, PRs)  
✅ Code quality rules (lint, review checklist)  
✅ Environment management  
✅ Secrets management (GitHub Secrets)  
✅ Logging & error handling  
✅ API standards (REST)  
✅ Security baseline (OWASP basics)  
✅ Performance baseline  
✅ **Deployment gate rule (payment_verified)**  
✅ Rollback plan

_هذه المعايير تحمي الكود والعملاء - لا استثناءات._
