# SmallBall Club Kit Android app

A minimal Android WebView wrapper for `https://play.smallball.com/`. When the game page loads, the app downloads the latest SmallBall Club Kit userscript from GitHub, caches it locally, and injects it into the page. If the download fails, it uses the last cached script.

## Build the APK online with GitHub Actions

1. Extract the contents of this ZIP file.
2. Upload the **contents** (not the ZIP itself) to the root of `Jforte20/Smallball-Android` on the `main` branch. The repository root should directly contain `settings.gradle`, `build.gradle`, `gradle.properties`, `app/`, and `.github/`.
3. In the repository, open **Actions** and select **Build SmallBall Android APK**.
4. Choose **Run workflow** on `main`, or let the workflow start after the push.
5. When the run succeeds, open it and download the `SmallBall-Club-Kit-APK` artifact. Extract the artifact ZIP to get `app-debug.apk`.

## Build configuration

The workflow installs Gradle 8.9 explicitly and runs `gradle :app:assembleDebug`. It does not invoke `./gradlew`, does not require a Gradle Wrapper, and does not create a separate dependency-submission job. It uses the basic Gradle cache provider.

## Notes

- This project produces a **debug APK**, not a Play Store-signed release APK.
- The app requires an internet connection for the game and initial script download.
- The userscript is fetched from the URL configured in `MainActivity.kt`.
