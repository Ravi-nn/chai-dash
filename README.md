# Chai Dash

A small offline-first 2D endless runner with an Indian street theme.

## Run
Open `web/index.html` in a modern browser, or build the Android app with the GitHub Actions workflow.

## Controls
- Keyboard: A/D or Left/Right arrows
- Touch: tap the left or right half of the screen

## Security notes
- The game uses only local HTML/CSS/JavaScript assets.
- No analytics, ads, trackers, remote scripts, API keys, or network requests.
- Android manifest does not request Internet, storage, contacts, location, camera, microphone, or other sensitive permissions.
- WebView JavaScript is enabled only for the bundled local game. File-to-file and universal file access are disabled; content access and debugging are disabled.
- This project is provided as source. A release build and device testing are still required before Play Store submission.

## Build
The workflow in `.github/workflows/android-build.yml` runs static security checks and builds a debug APK plus an unsigned release AAB. The AAB must be signed with a securely managed upload key before Play Console upload.
