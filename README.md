# Bumation
Offline 2D SVG vector animation studio (no external dependencies). All app code lives in `www/index.html`.

## Run in a browser
Open `www/index.html` (or serve `www/` with any static server).

## Build the Android APK (Capacitor)
```
npm install
npx cap add android
npx cap sync android
npx cap open android    # Build > Build APK(s) in Android Studio
```
Icons: `npx @capacitor/assets generate --android` (needs `assets/icon.png`, 1024px, exported from `www/icon.svg`).

## Saving files on Android
Export uses `@capacitor/filesystem` + `@capacitor/share` (system share sheet) when present, otherwise a standard Blob download. **Copy SVG / Copy JSON** always work as a fallback.

## Shortcuts
Space play/pause · Ctrl/Cmd+Z undo · Ctrl+Y or Ctrl+Shift+Z redo · wheel / pinch zoom · drag to pan

## v3 features
Canvas presets/custom size (+aspect lock, clip), multi-SVG layers (move/scale/rotate, opacity, lock, persistent background vs per-frame), PNG/SVG export, Color Studio (wheel, opacity, eyedropper, swatches, drag-drop fill, paint bucket `G`, close-and-fill, sync fill), undo/redo, ping-pong loop, frame hold, flip.
Shortcuts: V edit · G bucket · I eyedropper · M move layer.

## GitHub Actions
`.github/workflows/android.yml` builds `app-debug.apk` on every push (download it from the run's Artifacts).

## v4 — Landscape studio
Layout: top bar (File/Export, Illustration|Animation switch, canvas size + Clip) · tool dock (V select/transform, A nodes, + add SVG, G bucket, I eyedropper, flip) · artboard · inspector drawer (Layers / Color / Properties / Code, collapsible with ») · right thumb bar (undo, redo, zoom dial, fit, Alt, pan).
Landscape is enforced by `manifest.json`, a rotate-prompt overlay, `screen.orientation.lock`, and the CI step that sets `android:screenOrientation="landscape"`. For local builds run after `npx cap add android`:
`sed -i 's/<activity /<activity android:screenOrientation="landscape" /' android/app/src/main/AndroidManifest.xml`

## GitHub CI/CD
The pipeline lives in `.github/workflows/`. Source files (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) stay in the repository root; `www/` and `android/` are generated on every run by `npm run copy:www` and `npx cap add android`, and are git-ignored. Commit `package-lock.json` (run `npm install` once) because the workflows use `npm ci`.

### 1. Repository setup
1. Create a new GitHub repository and push the project.
2. Settings → Actions → General → Workflow permissions = **Read and write permissions**.
3. Settings → Pages → Source = **GitHub Actions**.

### 2. Required secrets
Needed only for release (tag) builds. Add each under Settings → Secrets and variables → Actions → New repository secret.

| Secret | Description |
| --- | --- |
| `KEYSTORE_BASE64` | base64 of `bumation.keystore` |
| `KEYSTORE_PASSWORD` | keystore password |
| `KEY_ALIAS` | key alias (e.g. `bumation`) |
| `KEY_PASSWORD` | key password |

Generate the keystore and its base64 value:
```
keytool -genkey -v -keystore bumation.keystore -alias bumation \
  -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 bumation.keystore > keystore.b64
# macOS: base64 -i bumation.keystore -o keystore.b64
```
Paste the contents of `keystore.b64` into `KEYSTORE_BASE64`. Keep `bumation.keystore` somewhere safe and backed up (it is git-ignored); you cannot publish updates with a different key. Delete `keystore.b64` afterwards.

### 3. How to trigger each workflow
- **PWA deployment** (`deploy-pages.yml`): any push to `main`.
- **Debug APK** (`build-apk.yml`): any push to `main` or pull request (PRs build but upload nothing).
- **Release APK + GitHub Release** (`build-apk.yml` then `release.yml`): push a tag.
  ```
  git tag v1.0.0
  git push origin v1.0.0
  ```
- **Manual**: Actions → pick the workflow → Run workflow.

### 4. Versioning
`versionCode` and `versionName` are derived from the git tag:
```
v1.2.3  →  versionCode 1002003,  versionName "1.2.3"
```
versionCode = major × 1,000,000 + minor × 1,000 + patch (minor and patch must be ≤ 999). Builds that are not tags use `0.0.0-<short-sha>` and versionCode 1.

To bump: `git tag v1.2.4 && git push origin v1.2.4`.

**versionCode must always increase.** If a tag is deleted and re-created pointing at a lower version, the Play Store (and Android itself, on update) will reject the APK.

### 5. Where to find outputs
- PWA: `https://<user>.github.io/<repo>/`
- Debug APK: Actions run → Artifacts (7-day retention)
- Release APK: the repository's Releases page (`Bumation-<version>.apk`)

### 6. Troubleshooting
- **"versionCode not found"** → the Capacitor template changed; check the `sed` pattern in the "Set versionCode and versionName" step of `build-apk.yml`.
- **"Keystore was tampered with"** → wrong `KEYSTORE_PASSWORD`.
- **"Pages deploy: not authorized"** → missing `pages: write` permission, or Settings → Pages → Source is not "GitHub Actions".
- **"Service worker failed to register"** → wrong `start_url`/`scope` in `manifest.json` for the Pages subpath (the workflow patches `www/manifest.json`; for a custom domain at the root set the repository variable `PAGES_BASE_PATH` to `/`).
- **"Missing package-lock.json"** → run `npm install` locally and commit `package-lock.json`.

### 7. Rolling back a bad release
```
git tag -d v1.2.3
git push origin :refs/tags/v1.2.3
git tag v1.2.3 <older-commit>
git push origin v1.2.3
```
This does **not** delete the already-published GitHub Release; delete or edit it manually on the Releases page. Prefer shipping a new, higher version (`v1.2.4`) over re-using a tag, because of the versionCode rule above.
