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

- `PRO-APK-Project-mobile-fixes7.zip` (fixes7, 79,478,317 bytes,
  SHA-256 `eb9c5529663114af4bb0f2012faeca55bdad7548682779e51940b20ed1ec6afd`)
