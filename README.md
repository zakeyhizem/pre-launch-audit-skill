# Pre-Launch Audit Skill (`pre-launch-audit`)

A unified **36-point Agent Skill** for **Claude Code** and **Antigravity** (and any Agent Skills–compatible IDE/CLI) that combines:
- **Track A — Zero-Trust Application Security Audit (14 checks):** Secrets, `.env`/Git hygiene, CORS/hardening, supply chain/slopsquatting, RLS, IDOR, Mass Assignment, Excessive Data Exposure, server-side validation, rate limiting, injection & file upload safety, SSRF, JWT/session security, and race conditions (TOCTOU).
- **Track B — Legal Compliance, UX Transparency & WCAG AA Accessibility Audit (15 checks):** Privacy Policy, Terms of Service, Refund Policy, Cookie Policy, real blocking Cookie Consent Banner, explicit form consents, third-party script audit, no dark patterns, price transparency, no fake reviews, alt text, color contrast (light & dark), keyboard navigation, business info, and email unsubscribe / data deletion rights.
- **Track C — UI/UX & Professional Design Standards (7 checks):** No default purple AI-template palettes (refined professional color design), admin profile & site settings editing, Light / Dark / System theme support, full responsiveness across all viewports, Add button + Modal/Drawer for creation forms (no permanently open forms), clear Actions controls (Edit & Delete with confirmation), and a strict **no-emoji UI policy** using **[Hugeicons](https://hugeicons.com/)** for all icons.

> **مهارة موحّدة (Agent Skill) لفحص ما قبل الإطلاق** لـ **Claude Code** و **Antigravity** تجمع بين **الفحص الأمني الشامل (14 بنداً)**، **التدقيق القانوني وإمكانية الوصول WCAG AA (15 بنداً)**، و**معايير التصميم الاحترافي وواجهات الإدارة (7 بنود — تشمل منع الإيموجي نهائياً واعتماد Hugeicons)** — بإجمالي **36 بنداً** في سير عمل واحد من مرحلتين (تقرير مفصّل ← إصلاح وتنفيذ مباشر).

---

## Quick Install / التثبيت السريع

### Using `npx skills` (Recommended — Works for Claude Code & Antigravity)

```bash
# Claude Code (project-level)
npx skills add zakeyhizem/pre-launch-audit-skill --agent claude-code

# Claude Code (global — all projects)
npx skills add zakeyhizem/pre-launch-audit-skill -g --agent claude-code

# Antigravity (project-level)
npx skills add zakeyhizem/pre-launch-audit-skill --agent antigravity

# Antigravity (global — all projects)
npx skills add zakeyhizem/pre-launch-audit-skill -g --agent antigravity
```

### Manual Installation / التثبيت اليدوي

Copy the `skills/pre-launch-audit/` directory into your tool's skills folder:

| Tool / الأداة | Project Scope (نطاق المشروع) | Global Scope (نطاق الجهاز بالكامل) |
|---|---|---|
| **Claude Code** | `.claude/skills/pre-launch-audit/` | `~/.claude/skills/pre-launch-audit/` |
| **Antigravity** | `.agents/skills/pre-launch-audit/` | `~/.gemini/config/skills/pre-launch-audit/` |

---

## How to Use / طريقة الاستدعاء

### In Claude Code
- **Slash command:** Type `/pre-launch-audit`
- **Natural language:** Ask in English or Arabic:
  - *"Run a full pre-launch audit on this project"*
  - *"Run a security audit on the backend"*
  - *"نفّذ فحص ما قبل الإطلاق لهذا المشروع"*
  - *"افحص الامتثال القانوني وإمكانية الوصول"*

### In Antigravity
Antigravity automatically discovers and loads the skill via progressive disclosure when you ask for:
- *"Run a pre-launch audit"* / *"فحص ما قبل الإطلاق"*
- *"Perform a security audit"* / *"فحص أمني للمشروع"*
- *"Check legal compliance and WCAG accessibility"* / *"التدقيق القانوني وإمكانية الوصول"*

---

## Execution Modes / أوضاع التشغيل

1. **Full Pre-Launch Audit (Default):** Runs all **36 checks** (Track A + Track B + Track C).
2. **Security Audit Only:** Runs Track A (**14 checks**) with severity-ranked findings (**Critical / High / Medium / Low**) and direct remediation of Critical/High issues.
3. **Legal & Accessibility Only:** Runs Track B (**15 checks**) with a status table (`✅` / `❌` / `⚠️` / `➖`), asks for missing business data without inventing anything, and implements fixes matching your project's language (`RTL`/`LTR`) and design system.
4. **UI/UX & Design Only:** Runs Track C (**7 checks**) covering professional non-purple palettes, admin self-editing, Light/Dark/System themes, full responsiveness, modal-based Add forms, Edit/Delete row actions, strict no-emoji UI policy, and Hugeicons icons.

---

## Repository Structure / هيكل المستودع

```text
pre-launch-audit-skill/
├── README.md
├── LICENSE
└── skills/
    └── pre-launch-audit/
        ├── SKILL.md                              # Main skill definition & 2-phase workflow
        └── references/
            ├── security-checklist.md             # Track A: 14 Zero-Trust security checks
            ├── legal-ux-a11y-checklist.md        # Track B: 15 Legal, UX & WCAG AA checks
            └── ui-ux-design-checklist.md         # Track C: 7 UI/UX & professional design checks
```

---

## Contributing / المساهمة

Issues and Pull Requests are welcome! If you want to suggest new checks or framework-specific improvements, feel free to open an issue or submit a PR.

## License

MIT License — see [LICENSE](./LICENSE).
