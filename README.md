
# Seamless Loop Editor

Professional Android Seamless Loop Video Editor.

## Features

- Android video editor
- Video selection from gallery
- Video preview using Media3
- Repeat playback preview
- Automatic seamless loop detection (planned)
- Video crossfade (planned)
- Audio crossfade (planned)
- MP4 H.264 export up to 1080p (planned)

## Requirements

- Android 8.0 or newer
- Kotlin
- Jetpack Compose
- AndroidX Media3
- JDK 17

## Build APK

This project uses GitHub Actions to build the Android APK.

1. Upload `SeamlessLoopEditor.zip` to the repository root.
2. Add `.github/workflows/build.yml`.
3. Open the Actions tab.
4. Run the Build Android APK workflow.
5. Download the generated APK artifact.

## Development Status

This is an early development baseline.

Video selection and preview are implemented in the initial source.
Automatic loop analysis, crossfade processing, and final video export
must still be implemented and tested.

## Package

`com.seamlessloop.editor`

## License

All rights reserved.
