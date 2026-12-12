# SIM activation check (Flutter, Dart)

Verifies the buyer during SIM activation. Written in Dart, targeting Flutter.

The customer takes a selfie that is matched to the ID scan before the number goes live.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Setup

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Gotchas

The gallery lives on the device, so enrolled faces are gone after an uninstall.

## Full pipeline

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Lift whatever's useful here into your own project.
