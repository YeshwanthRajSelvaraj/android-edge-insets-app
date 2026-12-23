# Edge-to-edge Starter

Check that an Android layout remains visible around status and navigation bars.

[Download debug APKs](https://github.com/YeshwanthRajSelvaraj/edge-to-edge-starter-android-app/releases/tag/debug-1) &middot; [Build instructions](#build-and-install) &middot; [End-to-end verification](#end-to-end-verification)

## End-to-End Architecture

Insets describe areas occupied by system UI. Applying them as padding keeps content clear of the system bars.

```mermaid
flowchart TD
    A["Activity launch"] -->|User Input / Trigger| B["EdgeToEdge and XML inflation"]
    B -->|Validation & Processing| C["WindowInsetsCompat listener"]
    C -->|Persistence / System Output| D["Padded ConstraintLayout"]
    classDef input fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef core fill:#f1f5f9,stroke:#475569,color:#0f172a
    classDef result fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    class A input
    class B,C core
    class D result
```

## Annotated UI Walkthrough

Each numbered red circle highlights the interactive component and its role in the end-to-end flow.
| Annotated Screen | Result State |
|---|---|
| ![MyApplication annotated](docs/MyApplication-annotated.png) | Verified on Android 14 emulator |

| Step | Component | Behavior |
|---|---|---|
| **1** | Edge-to-Edge Content | Centers primary content inside WindowInsetsCompat-padded bounds. |


## Build and install

Use JDK 21, Android Studio and an Android SDK. Install the SDK platform listed below, accept its licenses and set ANDROID_HOME. Gradle downloads dependencies on the first build. No API key is required for the default build.

| Module | Application ID | Minimum API | Compile API | Source |
|---|---|---|---|---|
| app | `com.yesh.myapplication` | 24 | 36.1 | [Java](app/src/main/java) |

```sh
git clone https://github.com/YeshwanthRajSelvaraj/edge-to-edge-starter-android-app.git
cd edge-to-edge-starter-android-app
./gradlew assembleDebug testDebugUnitTest
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

On Windows use `gradlew.bat` instead of `./gradlew`. Connect one test device or boot an emulator before running adb. Locally generated debug keys can differ from the release key. Uninstalling a mismatched build removes its local data.

## End-to-End Verification

Check Hello World! in portrait, rotate to landscape and inspect the margins. Compare gesture and button navigation. This is a single-screen layout exercise.

### Verification Checklist

Record the Android API level, granted permissions, test inputs, expected result, and observed result. Repeat after restarting the activity to confirm state persistence. Distinguish a denied permission or unavailable sensor from a logic error. Gradle reports `NO-SOURCE` when a module has no unit tests.

Debug builds are provided for local testing and verification.
