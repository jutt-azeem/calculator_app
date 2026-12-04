Calculator App

A simple calculator app built with Flutter. It runs on Android, and the project also includes the default Flutter folders for iOS, web, Windows, Linux and macOS.

Features
Basic arithmetic: add, subtract, multiply, divide
Clear and delete buttons
Reusable button widget (MyButton)
Project Structure
lib/
├── components/
│   └── my_button.dart    # Reusable calculator button
├── constant.dart         # Colors and shared constants
├── home_screen.dart      # Calculator screen and logic
└── main.dart             # App entry point
Requirements
Flutter SDK (stable channel)
Android Studio with the Android SDK
A physical Android device with USB debugging on, or an emulator
Getting Started
Clone or download the project.
Open a terminal in the project folder and install packages:
flutter pub get
Connect your device and check that Flutter can see it:
flutter devices
Run the app:
flutter run
Troubleshooting

Build fails with a Gradle or Android Gradle Plugin version error

Flutter checks the build tool versions. If the error says a version is too low:

Gradle version: edit android/gradle/wrapper/gradle-wrapper.properties and update the version in the distributionUrl line.
Android Gradle Plugin (AGP) version: edit android/settings.gradle.kts and update the version of com.android.application.

Then run:

flutter clean
flutter pub get
flutter run
Author

Made by azeemcoder

License

This project is for learning purposes.# calculator_app

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
