# ساخت APK آنلاین نسخه 43.1

این پروژه یک Workflow آماده GitHub Actions دارد. با هر Push به شاخه `main`/`master` یا اجرای دستی Workflow، APK Debug ساخته می‌شود.

## مراحل با گوشی
1. وارد GitHub شوید و یک Repository جدید بسازید.
2. فایل ZIP را Extract کنید و همه فایل‌های داخل آن را در Repository قرار دهید.
3. به تب **Actions** بروید.
4. Workflow با نام **Build Dezfouri APK** را انتخاب کنید.
5. روی **Run workflow** بزنید.
6. پس از سبز شدن Build، وارد همان اجرای موفق شوید.
7. در پایین صفحه بخش **Artifacts**، فایل `dezfouri-v43-1-debug-apk` را دانلود کنید.
8. ZIP مربوط به Artifact را باز کنید؛ APK داخل آن است.

این Build نسخه Debug است و برای نصب و تست روی گوشی مناسب است. برای انتشار در Google Play یا امضای Release، باید keystore و تنظیمات انتشار جداگانه اضافه شود.
