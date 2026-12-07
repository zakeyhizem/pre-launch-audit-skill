# Track A: Application Security Audit Checklist (16 Checks)

Perform a comprehensive, adversarial security audit across **Frontend, Backend, Database/Schemas, and Configuration**. Assume all client-side inputs, headers, and requests are untrusted (**Zero Trust**).

---

## A. Secrets, Config & Supply Chain

1. **Exposed Secrets & Frontend API Keys:**
   Scan all frontend/client files for hardcoded API keys, tokens, or private credentials. Move any sensitive calls to backend proxies.
2. **Git & `.env` Hygiene:**
   Verify `.env` and secret files are in `.gitignore` and not committed in Git history. Flag any exposed secrets that require immediate rotation.
3. **CORS & Production Hardening:**
   Ensure `Access-Control-Allow-Origin` is strictly restricted to allowed domains (never `*` with credentials). Verify `DEBUG` mode and verbose stack traces are disabled in production responses.
4. **Dependency Verification (Slopsquatting):**
   Check package manifests (`package.json`, `go.mod`, `pubspec.yaml`, `composer.json`, `requirements.txt`, `Cargo.toml`, etc.) for hallucinated, unverified, typosquatted, or suspicious third-party packages.

---

## B. Authorization & Data Access

5. **Database Row Level Security (RLS):**
   If using Supabase/PostgreSQL RLS, verify RLS is enabled on all tables with strict, least-privilege policies.
6. **IDOR (Broken Object Level Authorization):**
   Verify every endpoint that reads, updates, or deletes a resource explicitly checks ownership (`user_id` / `tenant_id` from the authenticated session), not just whether the user is logged in.
7. **Mass Assignment:**
   Ensure request bodies are never bound directly to database models. Enforce strict allowlists / input DTOs so users cannot inject restricted fields (e.g., `role`, `is_admin`, `balance`, `status`).
8. **Excessive Data Exposure:**
   Verify API responses use explicit response DTOs/serializers and never return raw database records (e.g., `password_hash`, internal tokens, or other users' data).

---

## C. Input Validation, Injection, XSS & Network

9. **Server-Side Validation:**
   Never rely on frontend/HTML5 validation. Enforce strict server-side validation for types, ranges, prices, quantities, and business rules.
10. **Rate Limiting & Brute-Force Protection:**
    Ensure strict rate limiting is applied to authentication endpoints (login, register, password reset, OTP) and sensitive APIs.
11. **Injection & Unsafe File Uploads:**
    Verify all database queries use parameterized statements (including allowlists for dynamic `ORDER BY` or table/column names). For file uploads, validate file content (Magic Bytes), restrict dangerous types (such as SVG/HTML/executables), rename files randomly, and store them outside executable paths.
12. **XSS Protection — Strict Output Encoding & Safe Rendering (Stored & Reflected XSS):**
    - Review all places where user-supplied data, URL query parameters, or database values are rendered in the UI.
    - Replace unsafe HTML injection methods (`innerHTML`, `outerHTML`, `document.write`, `dangerouslySetInnerHTML`, `v-html`, or unescaped template variables) with safe text rendering (`textContent`, auto-escaped templates).
    - If rich text/HTML input is genuinely required, sanitize it strictly on **both backend and frontend** using a proven library (`DOMPurify` for JS, `bluemonday` for Go, `HTML Purifier` for PHP, `nh3`/`bleach` for Python) — never regex or keyword blacklists.
    - Validate and encode all URL parameters reflected in the page or used in redirects, and explicitly block `javascript:` and `data:` protocols in `href` / `src` attributes.
13. **Content Security Policy (CSP) & Security Headers (Defense in Depth):**
    - Add a strong `Content-Security-Policy` HTTP response header in backend middleware or web server configuration, restricting `script-src` to `'self'` (plus only explicitly trusted domains required by the project) and blocking unauthorized inline/external script execution.
    - Enforce supporting security headers: `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin`.
14. **SSRF Protection:**
    For any feature fetching external URLs or webhooks, block private/internal IP ranges (`127.0.0.1`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.169.254`, IPv6 loopback/link-local, etc.).

---

## D. Authentication & Business Logic

15. **Session, JWT & Secure Authentication Cookies:**
    - Verify strong signing secrets, short token lifetimes, and proper token/session invalidation on logout or password change.
    - Audit all cookie creation logic (login, session, JWT storage) and enforce `HttpOnly`, `Secure` (in production/HTTPS), and `SameSite=Lax` (or `Strict`) flags on all authentication/session cookies so JavaScript cannot access them.
    - Flag any sensitive auth tokens stored in `localStorage` or `sessionStorage` and recommend migrating them to `HttpOnly` cookies.
16. **Race Conditions & Concurrency:**
    Inspect financial operations, balances, inventory, and coupon/redeem logic for TOCTOU (Time-of-Check to Time-of-Use) flaws. Enforce atomic database transactions, row-level locking (`SELECT ... FOR UPDATE`), or idempotency keys.
