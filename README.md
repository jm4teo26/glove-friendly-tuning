# Warehouse shift login (Android, Kotlin)

![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![license](https://img.shields.io/badge/license-MIT-green)

## Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Policy reference](#policy-reference)
- [Build and run](#build-and-run)
- [See also](#see-also)

## Overview

Helps you pick a match threshold for the pickers from your own photos instead of guessing.

Select a batch of photos named `person_1.jpg`, `person_2.jpg` and so on. The app compares every pair, treats pairs with the same prefix as the same person, and sweeps thresholds to show false accept and false reject rates plus the equal-error point.

## Architecture

```
  photos --> FaceDetector templates --> every pair --> TunerMath.sweep --> FAR / FRR table + equal-error point
```

Files:

- `(unit test) TunerMathTest.kt`
- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Tuner.kt`
- `TunerMath.kt`
- `Ui.kt`

## Policy reference

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.78 | similarity needed to count as the same picker |
| `Policy.LIVENESS` | 0.50 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 5 | seconds before the same picker can trigger again |
| `Policy.MAX_FAILS` | 4 | failed tries before it hands over to a person |

## Build and run

Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`. Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24. Run it on a real arm64 phone. The emulator camera is not good enough for liveness. Select a folder's worth of photos named `person_1.jpg`, `person_2.jpg`... and read the table.

## See also

- FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.
- Related: [idv-agent](https://github.com/faceonlive/idv-agent) runs ID document reading, liveness and 1:1 matching end to end if you want more than the on-device check.
