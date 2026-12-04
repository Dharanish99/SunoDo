# SunoDo project guide
SunoDo is Dharanish's solo Android voice-to-action prototype. It converts a voice input into a structured packet, persists that packet through Room, and presents actions in a Compose interface.
## Demonstrate the implemented flow
Follow the [Android setup](../android/README.md) and start with the model-free path. Show a synthetic input, a saved packet and a platform action. Then explain what model and device setup the optional extraction path needs. The [browser tool](../demo) is a separate test aid for validating structured output.
## Source and next steps
See the [Android app](../android) and [blueprint](blueprint.md). A reproducible demo should identify the phone, build and extraction path used. Keep real messages and recordings out of shared captures. Verify model licensing, device compatibility and failure behavior before a general release.
