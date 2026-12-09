# پرامپت‌های مقاله‌نویسی

کتابچه‌ی پرامپت هوش مصنوعی برای مقاله‌نویسی؛ وب‌اپ تک‌فایل (فارسی، راست‌به‌چپ) که هم روی وب منتشر می‌شود و هم به‌صورت APK اندروید ساخته می‌شود.

## فایل‌ها
- `index.html` برنامه‌ی اصلی
- `manifest.webmanifest` و `sw.js` برای نصب و کار آفلاین (PWA)
- `icon-*.png` آیکون‌ها
- `.github/workflows/android.yml` ساخت و امضای APK
- `.github/workflows/pages.yml` انتشار روی GitHub Pages
- `.github/workflows/unzip.yml` باز کردن خودکار zip آپلودشده
- `test-release.jks` کلید تستی امضا
- `package.json` و `capacitor.config.json` تنظیمات ساخت اپ اندروید

## انتشار وب (GitHub Pages)
Settings ← Pages ← Source را روی **GitHub Actions** بگذار. بعد از هر تغییر در شاخه‌ی main خودکار منتشر می‌شود.

## ساخت APK
Actions ← Build Android APK ← Run workflow. بعد از چند دقیقه، فایل APK در پایین صفحه‌ی اجرا (Artifacts) آماده است.

## امضای APK
APK با کلید تستی `test-release.jks` امضا می‌شود (رمز و alias داخل `android.yml`). این کلید فقط برای تست است و چون داخل ریپو است، برای انتشار واقعی باید کلید جدید ساخته و از طریق GitHub Secrets استفاده شود.
با هر ساخت، `versionCode` برابر شماره‌ی اجرا می‌شود و کلید ثابت است؛ پس نسخه‌ی جدید روی قبلی نصب می‌شود و داده‌ها پاک نمی‌شوند.

## آپلود با zip (ورک‌فلو باز‌کننده)
1. یک‌بار فایل `unzip.yml` را در مسیر `.github/workflows/unzip.yml` بساز (Add file ← Create new file و مسیر را تایپ کن).
2. برای اینکه فایل‌های `.github/workflows` هم از zip جابه‌جا شوند، در Settings ← Secrets and variables ← Actions یک secret با نام `PAT_TOKEN` بساز. مقدارش یک Personal Access Token با دسترسی `repo` و `workflow` است. بدون آن، بقیه‌ی فایل‌ها باز می‌شوند ولی فایل‌های ورک‌فلو رد می‌شوند و باید دستی آپلود شوند.
3. zip را در ریشه‌ی ریپو آپلود کن. ورک‌فلو آن را باز می‌کند، فایل‌ها را سر جایشان می‌گذارد و zip را پاک می‌کند.
