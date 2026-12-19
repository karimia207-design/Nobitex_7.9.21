# فهرست بسته کامل نسخه ۷٫۹٫۲۰

این مخزن شامل سورس وب/PWA و ساخت اندروید با Capacitor است.

- `web/index.html`: نمای دسکتاپ دسته‌بندی‌شده.
- `web/mobile-index.html`: نمای موبایل دسته‌بندی‌شده.
- `web/app.js`: موتور تحلیل، فرصت‌یابی، جلسات، فیلترها و اعلان‌ها.
- `web/trading-session-core.js`: منطق جلسه و چرخش نامزدها.
- `web/sw.js`: Service Worker با کلید `nobitex-v7920-shell-v1`.
- `SOURCE-BOOK-NOTE-FA.md`: تطبیق استنادی و شکاف‌های پیاده‌سازی؛ اصل آرشیو آموزشی داخل بسته نیست.
- `scripts/`: ساخت وب، آماده‌سازی اندروید و آزمون‌های انتشار.
- `native/android/`: پل بومی اندروید.
- `.github/workflows/build-android.yml`: گردش‌کار ساخت APK.
- `package-lock.json`: نسخه‌های دقیق وابستگی‌های ساخت برای `npm ci`.
- `CHANGELOG-FA.md`, `AUDIT-FA.md`, `web/VALIDATION-FA.md`, `reports/REPORT-FA.md`: مستندات و شواهد آزمون.

فایل APK از پیش کامپایل‌شده در بسته نیست؛ GitHub Actions برای ساخت نسخه Debug پیکربندی شده است.
