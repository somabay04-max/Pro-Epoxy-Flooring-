# PRO Epoxy Flooring — APK build

Builds the PRO ERP Android app (APK) with GitHub Actions.

## How it works

- The workflow is `.github/workflows/build-apk.yml` (`Build APK`).
- It downloads the mobile project bundle (a zip containing the prebuilt
  `www/` and all assets), runs `npm ci`, `npx cap sync android`,
  and `./gradlew assembleDebug`.
- The built APK is uploaded as the `PRO-Epoxy-debug-apk` artifact
  (file `app-debug.apk`).

## Starting a build

- Push any commit to `main`, or use **Run workflow** on the Actions page.
- Note: the workflow file cannot be written to `.github/workflows/`
  directly by automation, so a new workflow version is first created as
  `build-apk.yml` in the repo root, then moved into
  `.github/workflows/` from the GitHub web UI (delete the old file,
  then rename the root file). Creating the root file triggers one extra
  run of the old workflow — ignore it.

## Current bundle

- `PRO-APK-Project-mobile-fixes7.zip` (fixes7, 79,478,540 bytes,
  SHA-256 `1acbf7d2f751a1a619aa692a46a24d2c6e7c77fe0fa84a30f3cd23c2fb3e83e4`)
- Lock file fixed 2026-12-03: `package-lock.json` now includes the two
  Drive-upload plugins (`@capacitor/browser`, `capacitor-secure-storage-plugin`)
  so `npm ci` passes.
