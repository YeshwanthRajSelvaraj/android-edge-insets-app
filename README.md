# Edge-to-edge Starter

Check that an Android layout remains visible around status and navigation bars.

[Download debug APKs](https://github.com/YeshwanthRajSelvaraj/android-edge-insets-app/releases/tag/debug-1) &middot; [Architecture](#end-to-end-architecture) &middot; [Tech stack](#tech-stack) &middot; [Build and install](#build-and-install)

## End-to-End Architecture

Insets describe areas occupied by system UI. Applying them as padding keeps content clear of the system bars.

```mermaid
flowchart LR
    subgraph Sys["System Bars"]
        SB["Status & Navigation Bars"]
    end
    subgraph UI["Layout Layer"]
        E2E["EdgeToEdge.enable()"]
        WIC["WindowInsetsCompat Listener"]
        CL["Padded ConstraintLayout"]
    end
    SB --> WIC --> CL
    E2E --> WIC
```

## Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Java 21 |
| **UI Framework** | XML + ConstraintLayout |
| **Core APIs & Libraries** | EdgeToEdge, ViewCompat.setOnApplyWindowInsetsListener, WindowInsetsCompat |
| **Build System** | Gradle Kotlin DSL + JDK 21 |

## Annotated UI Walkthrough

Each numbered red circle highlights the interactive component and its role in the end-to-end flow.
| Annotated Screen | Result State |
|---|---|
| ![MyApplication annotated](docs/MyApplication-annotated.png) | Verified on Android 14 emulator |

| Step | Component | Behavior |
|---|---|---|
| **1** | Edge-to-Edge Content | Centers primary content inside WindowInsetsCompat-padded bounds. |


## Build and Install

Use **JDK 21**, Android Studio, and an Android SDK with the target platform installed. Gradle downloads dependencies automatically on the first build, and no API key is required for the default build.

| Module | Application ID | Minimum API | Compile API | Source |
|---|---|---|---|---|
| `app` | `com.yesh.myapplication` | 24 | 36.1 | [Java](app/src/main/java) |

```sh
git clone https://github.com/YeshwanthRajSelvaraj/android-edge-insets-app.git
cd android-edge-insets-app
./gradlew assembleDebug testDebugUnitTest
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

On Windows, use `gradlew.bat` instead of `./gradlew`. Connect a physical device or boot an emulator before running `adb`.

## End-to-End Verification

Check Hello World! in portrait, rotate to landscape and inspect the margins. Compare gesture and button navigation. This is a single-screen layout exercise.

### Verification Checklist

- Record the Android API level, granted runtime permissions, test inputs, expected outcome, and observed behavior.
- Restart the activity or process to confirm state persistence where applicable.
- Distinguish denied permissions or unavailable emulator sensors from application logic errors.

Debug builds are provided for local testing and verification.

---

If you find this project useful, please consider giving it a ⭐ star!
