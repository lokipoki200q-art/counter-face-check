# Branch teller assist (Android, Kotlin)

Compares a live capture with one reference photo for the customer and says pass or fail, with the reason.

Still being filled in. The roadmap below is what I intend to do next.

## Run it

- **SDK:** Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
- **Licence:** You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- **Build:** Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
- **Device:** Plug in an arm64 phone and run the `app` configuration.
- **Try it:** Pick a reference photo and a live photo; the result shows up under the buttons.

## Before you use this for real

- [ ] Get consent and write down how long you keep each customer's face
- [ ] Measure the threshold on your own devices and lighting (the numbers here are a first guess)
- [ ] Provide a path for people the camera fails; a face check should never be the only way in
- [ ] Remove `allowBackup`-style leaks: check where the gallery and logs end up on the device
- [ ] Re-test after every SDK update, and pin the aar version you ship
- [ ] Treat a pass as supporting evidence, never as authorisation by itself.

## Credits

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android

This app only does the face. For a full ID verification flow, take a look at https://github.com/faceonlive/idv-agent.
