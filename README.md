# صندوق قرض‌الحسنه خانوادگی کوهیار

این پوشه شامل فایل‌های آماده برای انتشار روی GitHub Pages و اتصال به Supabase است:

- `index.html`: فایل اصلی برنامه (با اصلاحات اتصال ایمن به Supabase و لینک manifest)
- `manifest.json`: تنظیمات PWA برای نصب روی صفحه اصلی گوشی (فارسی / RTL)
- `supabase_tables.sql`: اسکریپت ساخت ۷ جدول، باکت Storage (`kouhyar-files`) و سیاست‌های RLS

## مراحل راه‌اندازی
1. در Supabase وارد **SQL Editor** شوید، محتوای `supabase_tables.sql` را اجرا کنید.
2. فایل‌های `index.html` و `manifest.json` را در ریشه مخزن گیت‌هاب آپلود کنید.
3. در مخزن گیت‌هاب به مسیر **Settings > Pages** بروید و شاخه `main` و پوشه `/ (root)` را انتخاب کنید.
