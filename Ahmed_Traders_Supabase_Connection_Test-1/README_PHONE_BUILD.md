# Ahmed Traders — Android Offline APK project

This project packages the self-contained offline shop page inside an Android WebView. The app does not need a website, hosting, login server, or internet connection to open and record local sales.

## What the app includes
- Dashboard and low-stock summary
- POS / new sale screen
- Product and stock management
- Sales history and invoice view
- Invoice printing through Android's print service
- JSON backup and restore
- PKR currency (₨), no VAT configured
- Starter oil/ghee product list from the supplied project

## Build using only an Android phone (GitHub Actions)
You do not need Android Studio or a computer. You will need a free GitHub account and an internet connection just for the one-time cloud build.

1. In your phone browser, sign in at https://github.com/ and create a **new private repository** named `ahmed-traders-apk`.
2. Upload this downloaded ZIP file itself to the repository root: `Ahmed_Traders_Android_Phone_Build.zip`.
3. In GitHub, choose **Add file → Create new file**. Name it exactly `.github/workflows/build-apk.yml`.
4. Download/open the separate `build-apk.yml` file supplied with this package, copy all its text, and paste it into the new GitHub file. Commit the file to the `main` branch.
5. Open the repository's **Actions** tab, select **Build Ahmed Traders APK**, and tap **Run workflow**.
6. Wait for the green successful run. Open that run, scroll to **Artifacts**, and download `Ahmed-Traders-debug-apk`.
7. Extract the downloaded artifact ZIP on your Android phone. Tap `app-debug.apk` to install it. If Android asks, allow your browser/files app to install unknown apps, then install.

The cloud workflow builds the project contained inside the ZIP; you do not need to upload individual source folders.

## Important data warning
Products, stock and invoices are stored on this phone inside the app's WebView storage. They do not sync to another phone or website. Use Backup & Restore regularly. Uninstalling the app or clearing its app storage can erase data; export a JSON backup first.

## Signing
The cloud workflow creates a debug APK for personal installation/testing. It is not a Play Store release. Keep the APK and repository private. Do not share a debug APK as a public commercial release.


## Supabase connection test (this build)
- Includes the supplied Supabase Project URL and publishable key.
- The **Test connection** button checks whether the Android app can reach the Supabase Auth settings endpoint.
- This is only a connectivity test. It does **not** yet provide in-app sign-in, cloud data sync, or offline queue synchronization.
- The publishable key is intended for client apps; keep Row Level Security enabled and never put a `service_role` or secret key in the app.
