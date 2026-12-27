# Pawmodoro

Pawmodoro is a cozy focus timer and virtual cat companion. This repository packages the existing website as an Android app.

## Features

- Focus and break timers, including adjustable session lengths
- A study cat, tasks, progress tracking, and an in-app fish shop
- Six illustrated backgrounds and built-in rain and brown-noise sounds
- Offline images, sounds, and Nunito/Lora fonts bundled with the app
- Responsive layout that adapts to phone screens and rotation

## Screenshots

Add screenshots of the app here.

## Install on Android

1. Download `pawmodoro-debug-apk` from the **Artifacts** section of a successful run in the repository's **Actions** tab.
2. Unzip the downloaded file and copy `app-debug.apk` to your Android phone.
3. Open the APK on your phone and follow Android's prompts to allow installation from that source.
4. Open Pawmodoro. Its bundled features work without an internet connection.

This is a debug APK for testing, not a Play Store release.

## Build

The Android APK is built by GitHub Actions on pushes to `main`, pull requests, or a manual run from the **Actions** tab. The workflow installs dependencies, prepares the Android project, and uploads the debug APK as an artifact for 30 days.

To prepare and build locally, install Node.js and the Android SDK, then run:

```sh
npm ci
npx cap sync android
cd android
./gradlew assembleDebug
```

On Windows, run `gradlew.bat assembleDebug` from the `android` folder. No local Android build is needed when using GitHub Actions.

## Credits

- Illustrations and app icon: supplied by the project owner.
- Rain sound: recorded by the project owner.
- Nunito and Lora fonts: Google Fonts; each font's SIL Open Font License is included in `fonts/`.

## License

The project code is licensed under the MIT License; see [LICENSE](LICENSE). The bundled Nunito and Lora fonts have their own SIL Open Font Licenses in `fonts/`.
