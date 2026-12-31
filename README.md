# SmallBall Club Kit — Android WebView app

This Android app opens SmallBall in a WebView and loads the latest Club Kit userscript from GitHub when the game page finishes loading. The downloaded script is cached locally; if the network fetch fails, the app injects the last cached copy.

## Script source

`https://raw.githubusercontent.com/slipnsliders/smallball-tools/main/downloads/SmallBall-Club-Kit.user.js`

## Build an APK online with GitHub Actions

1. Upload/extract the project files into the root of your `Smallball-Android` repository (keep the `.github/workflows/android-build.yml` path).
2. Push the files to the repository's `main` branch, or open **Actions → Build SmallBall Android APK → Run workflow**.
3. Wait for the workflow to finish successfully.
4. Open the completed workflow run and download the **SmallBall-Club-Kit-APK** artifact.
5. Extract the artifact ZIP to get `app-debug.apk`, then install it on your Android device. Android may ask you to allow installation from your browser or file manager.

## Build locally

Install Android Studio with Android SDK and Java 17, open this project, then run `gradle assembleDebug`. APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## Notes

- This is a debug APK produced by CI, not a Play Store release-signed build.
- The app needs an internet connection to load the game and fetch updates.
- The game site may change its login/session behavior or restrict WebView use; this wrapper cannot override site-side restrictions.
