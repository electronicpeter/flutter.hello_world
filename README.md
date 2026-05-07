# hallo_app

## Getting Started

  cd flutter.hallo_world
  flutter create --project-name hallo_app .
  flutter pub get

  flutter build apk --release

## Mit Handy verbinden
  Handy -> Einstellungen -> Entwickleroptionen -> Debug und Debug WLAN
  Debug WLAN -> mit Code verbinden
  da steht dann eine ip mit einem port. darauf den adb pair befehl absetzen:

  adb pair 192.168.171.43:32987
  
  dabei dann den code angeben

  danach adb connect mit derselben IP aber einem anderen port

## Read

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

