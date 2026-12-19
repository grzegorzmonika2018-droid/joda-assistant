# JODA recovery and 3D migration

## Product requirements (do not regress)
- The home screen is the animated JODA character only; no control dashboard or text-entry panel.
- The target character is a realistic, futuristic adult female digital human, not a cartoon or a flat Canvas drawing.
- The target renderer is a real-time glTF/GLB renderer on Android (SceneView backed by Filament).
- Character requirements: head/eye movement, blinking, facial expressions, and mouth animation driven by speech.
- Preserve Polish voice interaction, wake phrase "Joda", local AI, and offline model support. Do not silently remove these features to make a demo build pass.
- Correctness and stability take priority over APK size.

## Current known state
- BUILD 178: Canvas 2.5D face; black screen/freezing reported on device.
- BUILD 179: simplified Canvas renderer; on-device crash reported.
- BUILD 180: diagnostic build with voice/model startup deferred.
- BUILD 181: Canvas face was connected as the launch view. User confirmed the visible result is an unacceptable cartoon-like blue avatar.
- CI success is not proof of on-device correctness. Every release candidate needs an actual device check.

## Required migration work
1. Remove the workflow step that overwrites JodaFaceView with a Canvas renderer. Do not replace it with another 2D face.
2. Inspect the actual Android project archive before editing Gradle, Activity, or Compose code. Preserve its existing app ID, permissions, voice, and local AI components.
3. Check the project's Compose, Kotlin, AGP, compileSdk, and minSdk compatibility before selecting a SceneView release. Current SceneView 4.x requirements may require a coordinated toolchain upgrade; do not add the dependency blindly.
4. Add a licensed, visually suitable adult female GLB character asset to app/src/main/assets/models and verify that it actually loads. A neutral base mesh is only a starting point, not the finished JODA appearance.
5. Verify the GLB has usable facial blendshapes or a face rig. If it does not, facial animation and lip sync require a separate rigging/asset step; do not claim these features are complete.
6. Implement a full-screen 3D home screen with a visible loading/error fallback. Keep controls out of the normal home screen.
7. Build, inspect the APK contents, and test launch/rendering on the target Samsung device before calling the build successful.

## Release rule
Never describe a 2D Canvas face as 3D. Never claim the GLB is integrated, the face is realistic, or lip sync works until those facts have been verified in the APK and on device.
