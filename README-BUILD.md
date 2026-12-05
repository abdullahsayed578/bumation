# Bumation — APK Build Guide

## Requirements
- Node.js 18+
- JDK 17
- Android Studio with SDK 34 installed
- Android SDK Platform-Tools

## One-time setup
    npm install
    npx cap add android
    npm run copy:www
    npx cap sync android

## Generate Android icons and splash screens
Place two source images in the `resources/` folder:
    resources/icon.png     (1024×1024, transparent background)
    resources/splash.png   (2732×2732, centered artwork on the #1E2025 background)

Then run:
    npm run icons

## Everyday workflow
`index.html`, `manifest.json`, `icon.svg` and `sw.js` in the project root are the source of truth.
`npm run sync` copies them into `www/` and runs `cap sync android`.

    npm run sync

## Build
Debug APK (installable straight away):
    npm run build:debug
    # android/app/build/outputs/apk/debug/app-debug.apk

Release APK (must be signed before it can be installed):
    npm run build:apk
    # android/app/build/outputs/apk/release/app-release-unsigned.apk

Sign the release build with your own keystore:
    keytool -genkey -v -keystore bumation.keystore -alias bumation -keyalg RSA -keysize 2048 -validity 10000
    zipalign -v -p 4 app-release-unsigned.apk app-release-aligned.apk
    apksigner sign --ks bumation.keystore --out app-release.apk app-release-aligned.apk
    apksigner verify app-release.apk

`zipalign` and `apksigner` live in `<Android SDK>/build-tools/<version>/`.

## Landscape lock
After `npx cap add android`, make sure the activity is locked to landscape:
    sed -i 's/<activity /<activity android:screenOrientation="landscape" /' android/app/src/main/AndroidManifest.xml
(The GitHub Actions workflow already does this for CI builds.)
