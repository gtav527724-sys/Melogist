# Google Play Console Upload Guide

This project is pre-configured to meet Google Play Console technical requirements (`compileSdk = 35`, `targetSdk = 35`, 64-bit compatible, HTTPS-only `usesCleartextTraffic="false"`, and `FOREGROUND_SERVICE_MEDIA_PLAYBACK` declared).

## Option A — Upload the Pre-Built Signed `.aab` Directly
1. Sign in to [Google Play Console](https://play.google.com/console).
2. Click **Create app**, enter **`𝑹𝑨𝒁𝑨'𝑺 𝑷𝒓𝒐𝒋𝒆𝒄𝒕`**, select **App**, and choose **Free** (or Paid).
3. Complete the **App content** questionnaires:
   - **Privacy Policy**: Host `PRIVACY_POLICY.md` (e.g., on GitHub Pages or Google Sites) and paste the URL.
   - **Foreground Service Permission (`FOREGROUND_SERVICE_MEDIA_PLAYBACK`)**: Select *Audio / Music playback while the app is in the background or screen is off*.
   - **Data Safety**: The app stores playlists, favorites, and settings locally on the device and does not sell personal user data.
4. Go to **Test and release -> Production -> Create new release**.
5. Enable **Play App Signing** and upload **`RAZAS_PROJECT-PlayStore.aab`**.

## Option B — Build or Customize in Android Studio
1. Extract **`RAZAS_PROJECT_Ownership_SourceCode.zip`**.
2. Open the extracted folder in **Android Studio Ladybug (or newer)** with **JDK 17**.
3. *(Optional)* If you want to use a brand-new Application ID on Play Store (for example `com.raza.musicplayer`), update `applicationId` in `app/build.gradle.kts`.
4. *(Optional)* To generate your own private upload keystore in Android Studio: **Build -> Generate Signed App Bundle / APK -> Android App Bundle -> Create new...**, then update `keystore.properties`.
5. Run `./gradlew bundleRelease` to generate a fresh signed `.aab`.
