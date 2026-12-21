# AbsentMotion reverse engineering

## Target

- Repository: [Comett1225/AbsentMotion](https://github.com/Comett1225/AbsentMotion)
- Main branch: `main`
- License: Apache-2.0
- Application: cross-platform motion graphics and video editor
- Platforms: Android, iOS, macOS, Windows, Linux, and shared desktop code

## Current findings

### Application entry points

- Android: `android/src/main/kotlin/app/absentmotion/MainActivity.kt`
- Android import sink: `android/src/main/kotlin/app/absentmotion/ImportActivity.kt`
- Desktop: `pc/src/main/kotlin/app/absentmotion/pc/Main.kt`
- Desktop window/application state:
  `pc/src/main/kotlin/app/absentmotion/pc/engine/DesktopEngine.kt`

### Shared architecture

- UI and editor logic are primarily shared Kotlin:
  `shared/kotlin/app/absentmotion`
- Native rendering and media code are primarily C/C++:
  `shared/cpp`
- Android uses a JNI bridge to the native engine:
  `android/src/main/kotlin/app/absentmotion/engine/NativeEngine.kt`
- Desktop loads native functions through
  `pc/src/main/kotlin/app/absentmotion/pc/engine/DesktopNative.kt`

### Native engine boundary

The Kotlin layer calls `libamengine` for scene setup, preview rendering,
image/video attachment, hit testing, transforms, text, effects, and export.

Android loads `amengine` and declares external methods in `NativeEngine.kt`.
The native implementations are registered in `shared/cpp/jni.cpp`.

Examples of the bridge boundary:

- `nativeCreate`
- `nativeSetScene`
- `nativeSetSceneFile`
- `nativeAttach`
- `nativeRenderScene`
- `nativeSetPicture`
- `nativeSetVideoFrame`
- `nativeInterpolateVideo`
- `nativeLoadEffect`

Desktop native loading is centralized in `DesktopNative.kt`. The desktop entry
point selects non-GUI child modes for GPU probing and encoder guarding before
starting the Compose window.

### Project format

Scenes are stored as XML.

- Parsing: `shared/kotlin/app/absentmotion/model/XmlNode.kt`
- Scene wrapper: `shared/kotlin/app/absentmotion/model/Scene.kt`
- Native transfer: `shared/kotlin/app/absentmotion/engine/SceneFile.kt`

The native transfer code keeps scene children below an 8 MiB memory budget and
falls back to a temporary XML file for larger scenes.

Likely project extensions from the Android manifest include:

- `.absproj`
- `.amproj`
- `.fla`
- `.xml`
- `.abmfx`
- `.json`

### Major subsystems

Evidence for the following subsystems is present in the shared source tree:

| Area | Evidence |
| --- | --- |
| Editor state | `shared/kotlin/app/absentmotion/editor/EditorState.kt` |
| Timeline/UI | `shared/kotlin/app/absentmotion/ui/editor` |
| Project storage | `shared/kotlin/app/absentmotion/library/ProjectStore.kt` |
| Scene model | `shared/kotlin/app/absentmotion/model/Scene.kt` |
| Keyframes/easing | `shared/kotlin/app/absentmotion/model/Keyframes.kt` |
| Effects catalog | `shared/kotlin/app/absentmotion/effects/EffectCatalog.kt` |
| Native engine | `shared/cpp/engine.cpp`, `shared/cpp/scene.h` |
| Audio DSP | `shared/cpp/audio_dsp.cpp` |
| Tracking | `shared/cpp/tracker`, `shared/cpp/motion.cpp` |
| Face/object tools | `shared/cpp/faces`, `shared/cpp/*tracker*` |
| Export | `shared/kotlin/app/absentmotion/export`, `shared/cpp/ffamp_jni.cpp` |
| Import compatibility | `shared/kotlin/app/absentmotion/compat/FlaImport.kt` |

## Reverse-engineering questions to target next

This is the initial map, not a feature reconstruction. The next pass should
start with one measurable behavior, for example:

- How keyframe easing is evaluated and serialized.
- How a media layer is decoded, attached, and rendered at a timeline time.
- How a named effect is resolved from the catalog to native XML.
- How project saving, recovery, and backup work.
- How Android and desktop share the same scene model.
- How export determines format, dimensions, frame rate, and encoder.

## Scope and trust notes

- Source is openly available, so this is source-level reverse engineering,
  not binary extraction.
- Third-party submodules include `whisper.cpp`, `ncnn`, and `FFamp`.
- The Android manifest requests camera, microphone, storage, network, update,
  and foreground media/export permissions.
- No runtime APK, IPA, desktop binary, or recorded behavior has been examined
  yet. Findings that depend on the running application should be marked as
  unverified until runtime evidence is collected.
