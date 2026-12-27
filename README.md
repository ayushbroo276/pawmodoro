# Pawmodoro

Pawmodoro is a cozy focus timer and virtual cat companion. This repository packages the existing website as an Android app.

## Features

- Focus and break timers, including adjustable session lengths
- A study cat, tasks, progress tracking, and an in-app fish shop
- Six illustrated backgrounds and built-in rain and brown-noise sounds
- Offline images, sounds, and Nunito/Lora fonts bundled with the app
- Responsive layout that adapts to phone screens and rotation

## Folders

- `www/images/` contains the cat illustrations.
- `www/backgrounds/` contains the selectable scenes.
- `www/audio/` contains the bundled rain sound.
- `www/fonts/` contains the offline Nunito and Lora font files.
- `assets/icon.png` is the source app icon; Android icon sizes are in `android/`.

## Screenshots

Add screenshots of the app here.

## Install on Android

1. Open the repository's **Releases** page and download `Pawmodoro.apk`.
2. Copy the downloaded APK to your Android phone.
3. Open the APK on your phone and follow Android's prompts to allow installation from that source.
4. Open Pawmodoro. Its bundled features work without an internet connection.

This is a direct-install build, not a Play Store release.

## Build

GitHub Actions builds the app on pushes to `main`, pull requests, or a manual run from the **Actions** tab. Pushing a version tag such as `v1.0.0` also builds the app and publishes `Pawmodoro.apk` in a GitHub Release.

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
