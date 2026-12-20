# Dead Depot Android wrapper

This project packages the latest `dead_depot_riley_rebuilt.html` game as a landscape, immersive Android WebView app.

## Build an APK with GitHub Actions
1. Create a new GitHub repository and upload the contents of this folder (not the enclosing folder).
2. Open the repository's **Actions** tab.
3. Select **Build Dead Depot APK** and click **Run workflow** (or push to `main`).
4. When the run finishes, open it and download the **Dead-Depot-APK** artifact.
5. Extract `app-debug.apk` and install it on your Android phone. You may need to allow installs from your browser/file manager.

The game uses Three.js from jsDelivr, so the first launch and gameplay need an internet connection. This APK includes the HTML game locally but does not bundle the Three.js CDN library.

This is a debug APK for personal installation/testing, not a Play Store release build. The game was not runtime-tested on an Android device in this environment.
