# Track B: Pre-Launch Legal, UX & Accessibility Audit Checklist (15 Checks)

قائمة البنود الـ 15 للفحص والتنفيذ لضمان الامتثال القانوني، الشفافية، وإمكانية الوصول (WCAG AA) قبل إطلاق أي مشروع ويب.

---

## A. Legal Pages & Cookies / أ. الصفحات القانونية وملفات الارتباط

1. **Privacy Policy / سياسة الخصوصية:**
   Dedicated page clearly explaining what personal data is collected, how it is used, stored, shared, and protected.
2. **Terms of Service / شروط الاستخدام:**
   Dedicated page defining user rights, obligations, acceptable use, intellectual property, and limitations of liability.
3. **Refund Policy / سياسة الاسترجاع:**
   Clear cancellation, refund eligibility, and timeline terms (required for e-commerce, commercial, or SaaS projects; mark `➖ N/A` if non-commercial).
4. **Cookie Policy / سياسة الكوكيز:**
   Detailed breakdown of cookies and storage mechanisms used (essential, analytics, marketing) and their purposes.
5. **Cookie Consent Banner / بانر موافقة الكوكيز:**
   Functional consent banner (**Accept / Reject / Customize** — قبول / رفض / تخصيص) that actively **blocks non-essential tracking scripts** until explicit user consent is granted.

---

## B. Forms, Third-Party & Transparency / ب. النماذج والأدوات الخارجية والشفافية

6. **Form Consents / موافقات النماذج:**
   Explicit, **unchecked-by-default** consent checkboxes on registration, checkout, newsletter, and contact forms linking to Privacy Policy / Terms.
7. **Third-Party Audit / تدقيق الأدوات الخارجية:**
   Inventory every external script, SDK, or API (Analytics, Pixels, Fonts, Chat widgets, Payment gateways), document necessary ones in the Privacy/Cookie Policy, and remove unnecessary trackers.
8. **No Dark Patterns / إزالة الأنماط الخادعة:**
   Eliminate deceptive UI patterns that trick users into subscribing, obscure opt-outs, use confirm-shaming, or complicate cancellation.
9. **Price Transparency (No Hidden Fees) / شفافية الأسعار:**
   Ensure all costs, taxes, recurring billing terms, and fees are clearly disclosed upfront with no surprise charges at checkout.
10. **No Fake Reviews / تقييمات حقيقية:**
    Remove fabricated testimonials, fake ratings, or placeholder social proof; replace with a clean data-driven structure for real reviews or hide the section until real reviews exist.

---

## C. Accessibility (WCAG AA) / ج. إمكانية الوصول

11. **Alt Text / النصوص البديلة:**
    Add descriptive `alt` attributes to all meaningful images and accessible labels (`aria-label` / `sr-only`) to non-decorative icons; mark purely decorative elements with `alt=""` or `aria-hidden="true"`.
12. **Color Contrast / تباين الألوان:**
    Ensure WCAG AA contrast ratios (at least `4.5:1` for normal text and `3:1` for large text and UI controls) across both **light mode and dark mode**.
13. **Keyboard Navigation / التصفح بلوحة المفاتيح:**
    Support full keyboard navigation (`Tab`, `Shift+Tab`, `Enter`, `Space`, `Esc`) across menus, forms, dialogs, and modals, with a clearly visible `focus-visible` indicator and proper focus trapping/restoration in modals.

---

## D. Business Info & User Rights / د. بيانات النشاط وحقوق المستخدم

14. **Business Information / بيانات النشاط التجاري:**
    Display verified business details (name, official email, address/jurisdiction, support channel) clearly in the **Footer** and **Contact** page.
15. **Email & Data Rights / حقوق البريد والبيانات:**
    - Include a working **Unsubscribe** (`إلغاء الاشتراك`) link in all marketing/notification email templates.
    - Provide a clear, accessible mechanism for users to request **Account & Data Deletion** (`طلب حذف الحساب والبيانات`).
