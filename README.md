# Hazard 7007 — Android Offline App

The full single-file web app is bundled in `app/src/main/assets/index.html`. Android opens it locally from the APK. No internet permission is declared, and the bundled app is intended to work offline.


## Build APK automatically (GitHub Actions)
This project includes a workflow at `.github/workflows/build-apk.yml` that builds an APK in the cloud.

1. Sign in to GitHub and create a **new private repository**.
2. Upload all files and folders from this project ZIP to that repository (keep `.github/workflows/build-apk.yml`).
3. Open the repository's **Actions** tab. Choose **Build Hazard 7007 APK** and click **Run workflow** (or push to `main` to trigger it automatically).
4. Wait for the green check. Open the completed workflow run, scroll to **Artifacts**, and download **Hazard7007-debug-apk**.
5. Extract the downloaded ZIP, open `app-debug.apk` on your Android phone, and install it. If prompted, allow installing apps from that source.


## Build locally with Android Studio
1. Install Android Studio (with Android SDK).
2. Open this folder as a project.
3. Wait for Gradle sync to finish.
4. Build → Build APK(s).
5. APK location: `app/build/outputs/apk/debug/app-debug.apk`.
