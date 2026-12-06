# Track C: UI/UX & Professional Design Standards (7 Checks)

قائمة البنود الـ 7 لضمان احترافية التصميم، تناسق الألوان، الأيقونات، التجاوب، وسهولة إدارة البيانات في المواقع والتطبيقات ولوحات التحكم.

---

## Professional UI/UX & Admin Interface Standards / معايير التصميم الاحترافي وواجهات الإدارة

1. **No Default Purple — Professional Color Palette / تجنّب اللون البنفسجي واختيار ألوان احترافية:**
   Avoid generic AI-template purple/violet/indigo palettes as the primary brand color (unless explicitly mandated by the client's brand identity). Choose a refined, domain-appropriate, and visually balanced color palette with strong hierarchy.
2. **Admin Profile & Site Settings Editing / إمكانية تعديل بيانات المدير والموقع:**
   Provide a dedicated, secure settings/profile area allowing the site administrator to edit their own account details (name, email, password, avatar) and core site/business information directly from the dashboard without touching code.
3. **Light, Dark & System Theme Modes / الوضع الفاتح والداكن وحسب النظام:**
   Support three theme modes — **Light (فاتح)**, **Dark (داكن)**, and **System (حسب النظام)** — with a clean theme switcher, persisted preference, and properly tuned surface/text tokens in every mode (no flash of unstyled theme on reload).
4. **Full Responsive Design / التجاوب الكامل مع كافة الشاشات:**
   Ensure every page, navigation bar, dashboard, table, and modal adapts cleanly across all viewports (mobile, tablet, desktop, and ultrawide screens) with no layout breaks, clipped buttons, or unintended horizontal overflow.
5. **Add Button + Modal for Creation Forms / إدخال البيانات عبر زر إضافة ونافذة منبثقة:**
   Do **not** leave creation/add input forms permanently open on list or dashboard pages. Instead, provide a clear **Add button (`+ إضافة` / `+ Add`)** that opens a clean, focused **Modal / Dialog** (or slide-over Drawer) for entering and submitting new records.
6. **Item Actions (Edit & Delete) / زر إجراءات للتعديل والحذف:**
   Provide a clear **Actions** button or action menu on every manageable item/table row containing **Edit (`تعديل`)** (opening an edit modal/drawer pre-filled with the item's data) and **Delete (`حذف`)** (protected by a confirmation dialog before destructive removal).
7. **Strict No-Emoji Policy & Hugeicons Standard / منع الإيموجي نهائياً واستخدام مكتبة Hugeicons للأيقونات:**
   **Strictly prohibit emojis** anywhere in the UI/design (navigation, buttons, headings, cards, alerts, badges, tables, empty states, toasts, or footers). Use **[Hugeicons](https://hugeicons.com/)** consistently for all interface icons (e.g., `@hugeicons/react` + `@hugeicons/core-free-icons` or official Hugeicons SVGs) with uniform stroke width, consistent sizing, and theme-aware colors.
