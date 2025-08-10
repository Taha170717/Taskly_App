# Taskly Tudo
A lightweight, fast, and minimal to-do app built with Flutter. Create tasks, mark them as done, and keep your list organized with smooth performance and a clean UI.
## Features
- Add, edit, and delete tasks
- Mark tasks as complete/incomplete
- Fast local persistence for offline usage
- Minimal and responsive UI
- Splash/startup screen

## Demo (Video)
- Watch the demo: [https://drive.google.com/file/d/1C3FRRVzEbO6Lhy-OgQsteBTxJxEysDF7/view?usp=sharing](https://drive.google.com/file/d/1C3FRRVzEbO6Lhy-OgQsteBTxJxEysDF7/view?usp=sharing)

```
## Tech Stack
- Flutter (Dart)
- Local data persistence
- Material Design components

## Getting Started
### Prerequisites
- Flutter SDK: [https://flutter.dev/docs/get-started/install](https://flutter.dev/docs/get-started/install)
- Android Studio or Xcode (for device emulators)
- A connected device or emulator

Confirm your Flutter setup:
``` bash
# bash
flutter --version
flutter doctor
```
### Installation
``` bash
# bash
# 1) Clone
git clone https://github.com/your-username/taskly-tudo.git
cd taskly-tudo

# 2) Fetch packages
flutter pub get
```
### Run
- Android:
``` bash
# bash
flutter run -d android
```
- iOS (on macOS with Xcode):
``` bash
# bash
flutter run -d ios
```
- Web (optional, if enabled):
``` bash
# bash
flutter run -d chrome
```
### Build Releases
- Android APK:
``` bash
# bash
flutter build apk --release
# Output: build/app/outputs/flutter-apk/app-release.apk
```
- Android App Bundle:
``` bash
# bash
flutter build appbundle --release
```
- iOS:
``` bash
# bash
flutter build ios --release
```
## Project Structure (high level)
- lib/ — app source (widgets, pages, models, state)
- assets/ — static assets (fonts, icons, etc.)
- docs/ — documentation files (e.g., demo.mp4)

Note: Actual structure may vary slightly based on your setup.
## Environment Notes
- Use a recent stable Flutter channel for best results
``` bash
# bash
flutter channel stable
flutter upgrade
```
## Troubleshooting
- If packages fail to resolve, run:
``` bash
# bash
flutter clean
flutter pub get
```
- If the app won’t detect a device, ensure an emulator is running or a device is connected and authorized:
``` bash
# bash
adb devices
```
## Contributing
- Fork the repo
- Create a feature branch:
``` bash
# bash
git checkout -b feat/short-description
```
- Commit and push:
``` bash
# bash
git commit -m "feat: short description"
git push origin feat/short-description
```
- Open a Pull Request


## Contact
- Author: Muhamamd Taha Zafar
- Email: tahazafar112@gmail.com
- Project: [https://github.com/Taha170717/taskly-tudo](https://github.com/Taha170717/taskly-tudo)

Replace placeholders like VIDEO_ID_PLACEHOLDER, YEAR, YOUR_NAME, and repository URLs with your own details before publishing.
