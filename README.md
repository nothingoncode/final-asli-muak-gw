# FilmCamX — Native Android Camera & Retro Film App

A native Android camera application built with **Kotlin**, **Jetpack Compose**, **CameraX 1.5.3**, **Camera2 Interop**, **MediaStore**, and a shared **OpenGL ES 2.0** GPU film-grading pipeline.

- **Minimum SDK:** Android 10 (API 29)
- **Compile / Target SDK:** Android 16 (API 36)
- **Language / Toolchain:** Kotlin 2.2.20 · AGP 8.13.1 · Gradle 8.13 · JDK 17

## Project Structure

```
FilmCamX/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle/libs.versions.toml
└── app/src/main/java/com/filmcamx/app/
    ├── FilmCamXApplication.kt
    ├── MainActivity.kt                  # Edge-to-edge host & runtime permission flow
    ├── camera/
    │   ├── CameraCapabilities.kt        # Hardware capability & manual settings models
    │   ├── CameraCapabilitiesDetector.kt# Queries Camera2 characteristics & Recorder video caps
    │   └── CameraController.kt          # CameraX lifecycle binding, Camera2Interop, Photo/Video
    ├── filters/
    │   ├── FilmFilterPreset.kt          # ORIGINAL + 10 retro film stock color profiles
    │   ├── FilmEffectSettings.kt        # Intensity, grain, vignette, halation, fade, leak, stamp
    │   ├── FilmShaderProgram.kt         # Shared GLSL ES 2.0 shader (live preview & photo export)
    │   ├── FilmGlRenderer.kt            # Real-time GLSurfaceView OES SurfaceTexture renderer
    │   ├── OffscreenGlFilterRenderer.kt # Full-res EGL14 pbuffer photo export (GL_MAX_TEXTURE_SIZE safe)
    │   └── DateStampRenderer.kt         # Analog quartz amber/orange date stamp overlay
    ├── media/
    │   └── MediaStoreSaver.kt           # Atomic MediaStore writes (IS_PENDING), EXIF copy, _ORIG backup
    ├── settings/
    │   └── SettingsRepository.kt        # Jetpack DataStore Preferences persistence
    └── ui/
        ├── CameraUiState.kt
        ├── CameraViewModel.kt
        ├── CameraScreen.kt
        ├── theme/Theme.kt
        └── components/
            ├── FilmPreviewView.kt       # GLSurfaceView + pinch zoom, tap focus, grid, split compare
            ├── TopControlsBar.kt        # Flash, resolution badge, grid, compare, pro controls
            ├── FilterCarousel.kt        # Horizontal carousel with ORIGINAL + 10 film stocks
            ├── FilterEffectsSheet.kt    # Intensity (0–100%), texture sliders, date stamp, save original
            ├── ManualControlsBar.kt     # Hardware-gated ISO, shutter, focus, WB, EV, zoom
            ├── ResolutionPanel.kt       # Dynamic photo resolution & video quality/FPS selector
            └── BottomShutterArea.kt     # Mode tabs, gallery thumbnail, animated shutter/rec, flip lens
```

## Included Retro Film Presets

1. **ORIGINAL** — No filter applied.
2. **Kodak Gold 200** — Warm golden highlights, slightly saturated colors, soft contrast.
3. **Kodak Portra 400** — Natural skin-tone protection, soft contrast, warm muted highlights.
4. **Fujifilm 400** — Organic greens, balanced color response, subtle film character.
5. **Fuji Superia 400** — Cool shadows, vibrant greens, nostalgic consumer-film look.
6. **Kodak Ultramax 400** — Punchy colors, warm tones, stronger contrast.
7. **Cinestill 800T** — Tungsten cool shadows, warm highlights, red-orange halation scatter.
8. **Vintage 70s** — Faded colors, warm brown tones, lifted matte blacks.
9. **Classic 90s** — Nostalgic point-and-shoot look with slightly faded colors and natural grain.
10. **Black & White Film** — Silver-gelatin inspired monochrome response with grain.
11. **Disposable Camera** — Warm center-flash falloff, subtle grain, vignette, and light leak.

All presets keep exposure neutral so the device's hardware AE/AWB handles lighting automatically without forcing exposure compensation.

## Hardware-Gated Manual Controls

`CameraCapabilitiesDetector` dynamically inspects `CameraCharacteristics` and `Recorder.getVideoCapabilities`:
- **ISO & Shutter Speed:** Shown only when `REQUEST_AVAILABLE_CAPABILITIES_MANUAL_SENSOR` and `CONTROL_AE_MODE_OFF` are supported.
- **Manual Focus:** Shown only when `LENS_INFO_MINIMUM_FOCUS_DISTANCE > 0` and `CONTROL_AF_MODE_OFF` are supported.
- **Manual Kelvin White Balance:** Shown only when `REQUEST_AVAILABLE_CAPABILITIES_MANUAL_POST_PROCESSING` and `CONTROL_AWB_MODE_OFF` are supported.
- **Flash / Zoom / Exposure Compensation / Photo Sizes / Video Qualities & FPS:** Dynamically queried per active lens.

## How to Build & Run in Android Studio

1. Open **Android Studio** (Meerkat / Narwhal / Otter 2025+ recommended).
2. Extract `FilmCamX-Android-Project.zip` and choose **Open** → select the `FilmCamX` folder.
3. Wait for Gradle Sync (requires internet access to download CameraX 1.5.3, Compose BOM 2025.12.00, DataStore, ExifInterface, and Coil).
4. Ensure **JDK 17** and **Android SDK Platform 36** are installed in **Settings → Languages & Frameworks → Android SDK**.
5. Connect a physical Android 10+ (API 29+) device with USB debugging enabled (physical hardware is strongly recommended to test real Camera2 sensors, manual controls, and GPU shaders).
6. Press **Run** (`Shift+F10`) to install and launch **FilmCamX**.
7. Captured photos are saved to `Pictures/FilmCamX` (with optional `_ORIG` backup) and videos to `Movies/FilmCamX`.

## Known Limitations

- **Live Filter Application on Video:** Real-time OpenGL ES film filters are rendered on the live preview and applied at full resolution to captured **photos** via `OffscreenGlFilterRenderer`. Recorded **videos** use CameraX `VideoCapture<Recorder>` directly for smooth hardware encoding and do not yet bake the custom GLSL film filter into the MP4 stream (a future upgrade can attach a CameraX `SurfaceProcessor` / Media3 `Effect` pipeline).
- **Build Verification:** This project was generated in an offline Linux sandbox without the Android SDK, Gradle binary, or a physical Android device; Gradle compilation (`./gradlew assembleDebug`) and on-device Camera2/OpenGL ES testing must be run in Android Studio.
