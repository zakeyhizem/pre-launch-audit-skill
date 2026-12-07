# Pre-Launch Audit Skill (`pre-launch-audit`)

A unified **38-point Agent Skill** built on the open **Agent Skills** standard — compatible with **all AI coding agents** including **Claude Code**, **Antigravity**, **Cursor**, **OpenAI Codex**, **GitHub Copilot**, **Windsurf**, **Gemini CLI**, **Cline**, **Roo Code**, **OpenCode**, **Amp**, and more.

It combines three comprehensive audit & remediation tracks:
- **Track A — Zero-Trust Application Security Audit (16 checks):** Secrets, `.env`/Git hygiene, CORS/hardening, supply chain/slopsquatting, RLS, IDOR, Mass Assignment, Excessive Data Exposure, server-side validation, rate limiting, injection & file upload safety, **Stored & Reflected XSS protection** (safe rendering, `DOMPurify`/`bluemonday`/`HTML Purifier`, blocking `javascript:`/`data:` URLs), **CSP & security headers** (`Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`), SSRF, **JWT/session & `HttpOnly` cookie security** (flagging `localStorage`/`sessionStorage` tokens), and race conditions (TOCTOU).
- **Track B — Legal Compliance, UX Transparency & WCAG AA Accessibility Audit (15 checks):** Privacy Policy, Terms of Service, Refund Policy, Cookie Policy, real blocking Cookie Consent Banner, explicit form consents, third-party script audit, no dark patterns, price transparency, no fake reviews, alt text, color contrast (light & dark), keyboard navigation, business info, and email unsubscribe / data deletion rights.
- **Track C — UI/UX & Professional Design Standards (7 checks):** No default purple AI-template palettes (refined professional color design), admin profile & site settings editing, Light / Dark / System theme support, full responsiveness across all viewports, Add button + Modal/Drawer for creation forms (no permanently open forms), clear Actions controls (Edit & Delete with confirmation), and a strict **no-emoji UI policy** using **[Hugeicons](https://hugeicons.com/)** for all icons.

> **مهارة موحّدة (Agent Skill) لفحص ما قبل الإطلاق** مبنية على المعيار المفتوح وتدعم **جميع وكلاء البرمجة بالذكاء الاصطناعي** (**Claude Code، Antigravity، Cursor، OpenAI Codex، GitHub Copilot، Windsurf، Gemini CLI، Cline، Roo Code، OpenCode** وغيرها). تجمع بين **الفحص الأمني الشامل (16 بنداً — يشمل الحماية من XSS و CSP وكوكيز الجلسات الآمنة)**، **التدقيق القانوني وإمكانية الوصول WCAG AA (15 بنداً)**، و**معايير التصميم الاحترافي ومنع الإيموجي واعتماد Hugeicons (7 بنود)** — بإجمالي **38 بنداً** في سير عمل واحد من مرحلتين (تقرير مفصّل ← إصلاح وتنفيذ مباشر).

---

## Quick Install / التثبيت السريع (لجميع الوكلاء)

### Universal Install via `npx skills` (Recommended / الموصى به)

```bash
# Auto-detect and select from your installed agents (project-level)
npx skills add zakeyhizem/pre-launch-audit-skill

# Install globally across ALL supported agents on your machine
npx skills add zakeyhizem/pre-launch-audit-skill -g --all

# Target a specific agent (project-level or add -g for global)
npx skills add zakeyhizem/pre-launch-audit-skill -g --agent claude-code
npx skills add zakeyhizem/pre-launch-audit-skill -g --agent antigravity
npx skills add zakeyhizem/pre-launch-audit-skill -g --agent cursor
npx skills add zakeyhizem/pre-launch-audit-skill -g --agent codex
npx skills add zakeyhizem/pre-launch-audit-skill -g --agent github-copilot
npx skills add zakeyhizem/pre-launch-audit-skill -g --agent windsurf
npx skills add zakeyhizem/pre-launch-audit-skill -g --agent gemini-cli
npx skills add zakeyhizem/pre-launch-audit-skill -g --agent cline
npx skills add zakeyhizem/pre-launch-audit-skill -g --agent opencode
```

### Manual Installation / التثبيت اليدوي

Copy the `skills/pre-launch-audit/` folder into your agent's skills directory:

| Agent / الوكيل | Project Scope (نطاق المشروع) | Global Scope (نطاق الجهاز بالكامل) |
|---|---|---|
| **Universal Standard (Open Agent Skills)** | `.agents/skills/pre-launch-audit/` | `~/.agents/skills/pre-launch-audit/` |
| **Claude Code** | `.claude/skills/pre-launch-audit/` | `~/.claude/skills/pre-launch-audit/` |
| **Antigravity** | `.agents/skills/pre-launch-audit/` | `~/.gemini/config/skills/pre-launch-audit/` |
| **Cursor** | `.cursor/skills/pre-launch-audit/` | `~/.cursor/skills/pre-launch-audit/` |
| **OpenAI Codex** | `.codex/skills/pre-launch-audit/` | `~/.codex/skills/pre-launch-audit/` |
| **GitHub Copilot** | `.github/skills/pre-launch-audit/` | `~/.copilot/skills/pre-launch-audit/` |
| **Windsurf** | `.windsurf/skills/pre-launch-audit/` | `~/.codeium/windsurf/skills/pre-launch-audit/` |
| **Gemini CLI** | `.gemini/skills/pre-launch-audit/` | `~/.gemini/skills/pre-launch-audit/` |
| **Cline / Roo Code** | `.cline/skills/pre-launch-audit/` | `~/.cline/skills/pre-launch-audit/` |

---

## How to Use / طريقة الاستدعاء

- **Slash command (in agents that support it, e.g. Claude Code / Cursor / Codex):**
  ```text
  /pre-launch-audit
  ```
- **Natural language (works automatically across ALL agents via Progressive Disclosure):**
  - *"Run a full pre-launch audit on this project"*
  - *"Run a security audit on the backend"*
  - *"Audit UI/UX design, themes, modals, and replace emojis with Hugeicons"*
  - *"نفّذ فحص ما قبل الإطلاق لهذا المشروع"*
  - *"افحص الامتثال القانوني وإمكانية الوصول"*
  - *"افحص التصميم والألوان والوضع الداكن"*

---

## Execution Modes / أوضاع التشغيل

1. **Full Pre-Launch Audit (Default):** Runs all **38 checks** (Track A + Track B + Track C).
2. **Security Audit Only:** Runs Track A (**16 checks**, including XSS, CSP & secure cookies) with severity-ranked findings (**Critical / High / Medium / Low**), direct remediation of Critical/High issues, and an XSS verification checklist.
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
            ├── security-checklist.md             # Track A: 16 Zero-Trust security, XSS & CSP checks
            ├── legal-ux-a11y-checklist.md        # Track B: 15 Legal, UX & WCAG AA checks
            └── ui-ux-design-checklist.md         # Track C: 7 UI/UX & professional design checks
```

---

## Contributing / المساهمة

Issues and Pull Requests are welcome! If you want to suggest new checks or framework-specific improvements, feel free to open an issue or submit a PR.

## License

MIT License — see [LICENSE](./LICENSE).
