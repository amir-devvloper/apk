# Chamran Admin App (Flutter)

Android admin panel for Chamran car wash. It talks to the site's PHP API
(`/api/index.php`): server-side login, orders from SQLite, price entry,
weekly / monthly / yearly revenue report.

## Build the APK with GitHub Actions
1. Create a repo and upload the CONTENTS of this folder so that the repo root
   has `pubspec.yaml`, `lib/` and `.github/workflows/build-apk.yml`.
   (Do NOT upload the `api/` folder or `.env.php`.)
2. Open the **Actions** tab -> **Build Android APK** -> **Run workflow**.
3. Download the `chamran-admin-apk` artifact and install `app-release.apk`.

## Use
Enter the site address (https://...), the admin username and password
(the same ones as the web admin panel; they live only in `api/.env.php`).
