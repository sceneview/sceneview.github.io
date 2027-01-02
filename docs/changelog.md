# Changelog

Release highlights, grouped by minor version. Dates and summaries describe the latest patch in each group. On each page, a version number links to its notes on [GitHub Releases](https://github.com/sceneview/sceneview/releases) where the release has them.

- [SceneView 4.89.x](changelog/4.89.md) — 2027-01-02

    A lighter touch on a heavy Android scene.

- [SceneView 4.88.x](changelog/4.88.md) — 2026-12-29

    Play and scrub a camera path with SceneView(cameraPath = player).

- [SceneView 4.87.x](changelog/4.87.md) — 2026-12-29

    Put a Compose button in 3D or AR with ViewNode { Button(onClick = onClick) { Text("Use gold") } }.

- [SceneView 4.86.x](changelog/4.86.md) — 2026-12-29

    Open STL, OBJ and PLY meshes on the web.

- [SceneView 4.85.x](changelog/4.85.md) — 2026-12-28

    Give a splat scan its size and stand it on the floor.

- [SceneView 4.84.x](changelog/4.84.md) — 2026-12-27

    Open Gaussian scans in .splat format.

- [SceneView 4.83.x](changelog/4.83.md) — 2026-12-26

    validate_code finds two bugs that compile and only show on a device.

- [SceneView 4.82.x](changelog/4.82.md) — 2026-12-19

    Zero-upload Android 16 KB & Sceneform readiness checker (sceneview.dev/16kb/) and fictional sample migration diagnostic report.

- [SceneView 4.81.x](changelog/4.81.md) — 2026-12-18

    Android camera auto-fit framed models wrongly since 4.10.0.

- [SceneView 4.80.x](changelog/4.80.md) — 2026-12-17

    Compile four representative cold Gemini and Claude SceneView 2.x answers against the 4.x compatibility layer in :snippets-check.

- [SceneView 4.79.x](changelog/4.79.md) — 2026-12-02

    Record PlacementScene AR sessions by passing a SceneRecorder surface mirrorer to capture the camera feed and placed virtual content together.

- [SceneView 4.78.x](changelog/4.78.md) — 2026-11-30

    Demo app and sample updates; no library change among the highlights. 3D and AR demos now have separate tabs.

- [SceneView 4.77.x](changelog/4.77.md) — 2026-11-30

    Android scenes share one default Filament engine per process.

- [SceneView 4.76.x](changelog/4.76.md) — 2026-11-26

    ModelNode logs a warning when two live nodes show the same ModelInstance: they move the same entities and draw a ghost.

- [SceneView 4.75.x](changelog/4.75.md) — 2026-11-26

    Demo app and sample updates; no library change among the highlights. Ask in AR (beta).

- [SceneView 4.74.x](changelog/4.74.md) — 2026-11-25

    Tube / TubeNode: a radius per point, round caps, and growth without reallocating.

- [SceneView 4.73.x](changelog/4.73.md) — 2026-11-25

    AutoPlacementModel places the model at its real size by default.

- [SceneView 4.72.x](changelog/4.72.md) — 2026-11-23

    SceneView 2.x code written by AI agents compiles on 4.x.

- [SceneView 4.71.x](changelog/4.71.md) — 2026-11-22

    AR placement: one rule for what shows around the object.

- [SceneView 4.70.x](changelog/4.70.md) — 2026-11-20

    Rename ARCameraPermissionRecovery.RequestWithSettings to SettingsWithRequest; the old name is deprecated and still compiles as an alias, with recovery behavior unchanged.

- [SceneView 4.69.x](changelog/4.69.md) — 2026-11-18

    One Android model entry point across mesh formats.

- [SceneView 4.68.x](changelog/4.68.md) — 2026-11-11

    Last release for SwiftUI (iOS, macOS, visionOS), Flutter and React Native: they are [end of life](end-of-life.md) at 4.68.0.

- [SceneView 4.67.x](changelog/4.67.md) — 2026-11-07

    SceneView Web loads a whole scene on a phone budget.

- [SceneView 4.66.x](changelog/4.66.md) — 2026-11-04

    LocalARSessionProbe lets one probe hand a recorded ARCore session to every ARSceneView below it and watch its frames.

- [SceneView 4.65.x](changelog/4.65.md) — 2026-11-01

    glTF and GLB on iOS, macOS and visionOS.

- [SceneView 4.64.x](changelog/4.64.md) — 2026-10-31

    Real-world size for automatically placed models.

- [SceneView 4.63.x](changelog/4.63.md) — 2026-10-29

    Screened Poisson reconstruction for 3D scans.

- [SceneView 4.62.x](changelog/4.62.md) — 2026-10-22

    Demo app and sample updates; no library change among the highlights. 3D Scan can scan one part again and add it to a copy of the scan.

- [SceneView 4.61.x](changelog/4.61.md) — 2026-10-22

    Android AR detector-to-image mapping.

- [SceneView 4.60.x](changelog/4.60.md) — 2026-10-19

    AR Placement: the "No surface found" card keeps its side margins in Wall mode.

- [SceneView 4.59.x](changelog/4.59.md) — 2026-10-19

    Demo app and sample updates; no library change among the highlights. Know what a shared 3D Scan contains.

- [SceneView 4.58.x](changelog/4.58.md) — 2026-10-19

    arsceneview: dig content into the real ground, and keep a placed object at real size.

- [SceneView 4.57.x](changelog/4.57.md) — 2026-10-16

    An AR session that never starts because the phone's gyroscope is silent says so.

- [SceneView 4.56.x](changelog/4.56.md) — 2026-10-13

    Android: a model at rest no longer costs anything on a rendered frame.

- [SceneView 4.55.x](changelog/4.55.md) — 2026-10-10

    Android: a rendered frame no longer calls onFrame on every plain node of the scene.

- [SceneView 4.54.x](changelog/4.54.md) — 2026-10-10

    Android: the render loop no longer walks the whole node tree on every vsync to learn whether a node is active. Includes breaking changes.

- [SceneView 4.53.x](changelog/4.53.md) — 2026-10-08

    The hand-written web viewer (sceneview.js) gains a transparent canvas, a camera API and render on demand. Includes breaking changes.

- [SceneView 4.52.x](changelog/4.52.md) — 2026-10-03

    Android: ARCoachingOverlay(guidance, contentPadding = ...), ArGuidanceState.hint / scanLingering, rememberArGuidanceState(placement, surface, trackingFailureReason), and rememberArGuidanceState(cameraReady =, isTracking =, surfaceFound =, trackingFailureReason =) for scenes without auto-placement. Includes breaking changes.

- [SceneView 4.51.x](changelog/4.51.md) — 2026-09-30

    AR: Plane Renderer V2 draws detected surfaces as soft dots.

- [SceneView 4.50.x](changelog/4.50.md) — 2026-09-30

    SceneViewSwift — rotation in the iOS Simulator: a SceneView now fills the screen after the Simulator rotates.

- [SceneView 4.49.x](changelog/4.49.md) — 2026-09-29

    arsceneview: PlaneRendererV2 builds its depth-driven plane mesh again.

- [SceneView 4.48.x](changelog/4.48.md) — 2026-09-28

    Demo app and sample updates; no library change among the highlights. Rolling Balls is its own demo.

- [SceneView 4.47.x](changelog/4.47.md) — 2026-09-28

    Demo app and sample updates; no library change among the highlights. The iOS demo home now reads like the Android one.

- [SceneView 4.46.x](changelog/4.46.md) — 2026-09-28

    A closed ARCore session is never called again.

- [SceneView 4.45.x](changelog/4.45.md) — 2026-09-27

    CinematicHero: a scroll-driven 3D hero for the top of a Compose screen.

- [SceneView 4.44.x](changelog/4.44.md) — 2026-09-27

    A web viewer below the fold now holds a finished frame of its model instead of an empty canvas or a black silhouette.

- [SceneView 4.43.x](changelog/4.43.md) — 2026-09-27

    Demo app and sample updates; no library change among the highlights. The demo app opens on a live dusk flight.

- [SceneView 4.42.x](changelog/4.42.md) — 2026-09-26

    Flutter: AR tap-to-place with touch manipulation, on Android and iOS.

- [SceneView 4.41.x](changelog/4.41.md) — 2026-09-26

    io.github.sceneview:sceneview now ships its Google Play SDK Console verification token.

- [SceneView 4.40.x](changelog/4.40.md) — 2026-09-26

    AutoPlacementScene now shows an animated AR coaching overlay by default (coaching = true).

- [SceneView 4.39.x](changelog/4.39.md) — 2026-09-22

    ARSceneView.onSessionError { error, arView in }.

- [SceneView 4.38.x](changelog/4.38.md) — 2026-09-19

    A SceneView no longer renders every vsync — render-on-demand is the default. Includes breaking changes.

- [SceneView 4.37.x](changelog/4.37.md) — 2026-09-16

    The AR placement reticle now has three documented states and spends color only on the last one.

- [SceneView 4.36.x](changelog/4.36.md) — 2026-09-11

    Never published; its changes first shipped in 4.37.0.

- [SceneView 4.35.x](changelog/4.35.md) — 2026-09-11

    SceneView opens .3mf — the format AI print flows emit.

- [SceneView 4.34.x](changelog/4.34.md) — 2026-09-03

    Opt-in on-model gesture feedback for editable nodes.

- [SceneView 4.33.x](changelog/4.33.md) — 2026-08-26

    Desktop SceneViewer via filament-kmp.

- [SceneView 4.32.x](changelog/4.32.md) — 2026-08-22

    sceneview: rememberCameraManipulator(orbitRadius = 2.5f) — a distance-first overload (also on createDefaultCameraManipulator and DefaultCameraManipulator).

- [SceneView 4.31.x](changelog/4.31.md) — 2026-08-17

    ViewNode now forwards touch events to its embedded View.

- [SceneView 4.30.x](changelog/4.30.md) — 2026-08-12

    Engine.destroyLight / Engine.safeDestroyLight, and Engine.renderableGeneration().

- [SceneView 4.29.x](changelog/4.29.md) — 2026-08-12

    SceneView(isRendering = false) parks the frame loop on an idle scene.

- [SceneView 4.28.x](changelog/4.28.md) — 2026-08-10

    Flutter: SceneView / ARSceneView now claim taps on Android too.

- [SceneView 4.27.x](changelog/4.27.md) — 2026-08-10

    SceneView.contentID(_:) on Apple platforms — swap a model without re-creating the renderer.

- [SceneView 4.26.x](changelog/4.26.md) — 2026-08-04

    iOS port: Cloud Anchors (ar-cloud-anchor).

- [SceneView 4.25.x](changelog/4.25.md) — 2026-07-21

    Web XR: XRAnchorNode.drive(node) bridges a tracked anchor to the retained scene graph.

- [SceneView 4.24.x](changelog/4.24.md) — 2026-07-20

    WallPlacementScene — a one-call AR flow for placing products on a vertical surface (TV, framed art, mirror, shelf), the vertical-surface sibling of PlacementScene. Includes breaking changes.

- [SceneView 4.23.x](changelog/4.23.md) — 2026-07-18

    sceneview-web: 3D Gaussian Splatting on the web (SplatNode) — the same radiance-field rendering as Android, now on Kotlin/JS + Filament.js (WebGL2).

- [SceneView 4.22.x](changelog/4.22.md) — 2026-07-12

    Public Surface mirroring — clean in-app video recording without MediaProjection.

- [SceneView 4.21.x](changelog/4.21.md) — 2026-07-10

    GestureDetector: move/rotate/scale listeners dispatched the gesture-BEGIN MotionEvent (a stale, framework-recycled reference) to nodes on every mid-gesture callback.

- [SceneView 4.20.x](changelog/4.20.md) — 2026-07-05

    iOS ARSceneView(showPlacementReticle:).

- [SceneView 4.19.x](changelog/4.19.md) — 2026-07-04

    iOS Cloud Anchor lifecycle parity.

- [SceneView 4.18.x](changelog/4.18.md) — 2026-06-06

    SceneViewSwift gains shared preset-polygon helpers — ShapePresets plus ShapeNode.starPoints(...) / ShapeNode.regularPolygonPoints(...).

- [SceneView 4.17.x](changelog/4.17.md) — 2026-05-31

    The transform drift is now fully fixed.

- [SceneView 4.16.x](changelog/4.16.md) — 2026-05-27

    Lint: declare VIBRATE permission in sceneview library manifest so HapticEngine's Vibrator.vibrate() calls no longer generate MissingPermission lint errors in the library and its consumers.

- [SceneView 4.15.x](changelog/4.15.md) — 2026-05-26

    SceneMeshNode adds classified ARCore Streetscape Geometry meshes, alongside iOS camera modes and demo updates.

- [SceneView 4.14.x](changelog/4.14.md) — 2026-05-21

    People Occlusion — ARCameraStream.isPersonOcclusionEnabled occludes virtual objects behind real people using ARCore Scene Semantics' PERSON-class segmentation mask.

- [SceneView 4.13.x](changelog/4.13.md) — 2026-05-21

    AR Augmented Images — on-device runtime registration.

- [SceneView 4.12.x](changelog/4.12.md) — 2026-05-21

    arsceneview: Environment-aware AR fog.

- [SceneView 4.11.x](changelog/4.11.md) — 2026-05-21

    arsceneview: AR depth-of-field driven by ARCore environment depth.

- [SceneView 4.10.x](changelog/4.10.md) — 2026-05-17

    Auto-fit camera framing: a new library-level helper in io.github.sceneview computes the orbit distance at which a model's bounding sphere exactly fills the viewport, regardless of the model's intrinsic glTF size.

- [SceneView 4.9.x](changelog/4.9.md) — 2026-05-16

    rememberPausableHeroYaw gained an opt-in idleResumeMillis parameter: after the user stops interacting with the viewport, the hero auto-rotation gently resumes once the idle timeout elapses.

- [SceneView 4.8.x](changelog/4.8.md) — 2026-05-16

    iOS SceneView now frames multi-model scenes by the union of all loaded content.

- [SceneView 4.7.x](changelog/4.7.md) — 2026-05-16

    Flutter bridge: addGeometry / addLight are now rendered natively on Android.

- [SceneView 4.6.x](changelog/4.6.md) — 2026-05-16

    Unified demo titles and subtitles across Android and iOS, plus fixes for material and environment loader leaks.

- [SceneView 4.5.x](changelog/4.5.md) — 2026-05-15

    visionOS immersive-space skybox. A SceneView pulled into a fully immersive ImmersiveSpace now renders its showSkybox HDR environment as a background.

- [SceneView 4.4.x](changelog/4.4.md) — 2026-05-15

    LightEstimator.update() no longer allocates on the AR render thread. Includes breaking changes.

- [SceneView 4.3.x](changelog/4.3.md) — 2026-05-15

    AR Instant Placement — "Initializing camera" pill overlapped Clear All at startup. Includes breaking changes.

- [SceneView 4.2.x](changelog/4.2.md) — 2026-05-13

    Main / key directional light intensity: 1 000 → 10 000 lux (×10), pointing straight down ((0, -1, 0)). Includes breaking changes.

- [SceneView 4.1.x](changelog/4.1.md) — 2026-05-13

    runCatching around checkAvailability so it can't silently die on OEMs without Play Services. Includes breaking changes.

- [SceneView 4.0.x](changelog/4.0.md) — 2026-05-07

    GeometryConfig.unlit() builder + GeometryConfig.unlit: Boolean field on the web geometry { … } DSL. Includes breaking changes.

- [SceneView 3.6.x](changelog/3.6.md) — 2026-04-07

    3.6.1: Extract SceneRenderer — shared render loop between SceneView and ARSceneView. 3.6.2 fixes a crash in `AugmentedFaceNode` on zero-size mesh buffers and stale face updates, and updates dependencies; its notes are on [GitHub Releases](https://github.com/sceneview/sceneview/releases/tag/v3.6.2).

- [SceneView 3.5.x](changelog/3.5.md) — 2026-03-29

    Native macOS support in SceneViewSwift (all source files + demo app).

- [SceneView 3.4.x](changelog/3.4.md) — 2026-03-26

    Orbit controls: corrected inverted horizontal/vertical camera drag.

- [SceneView 3.3.x](changelog/3.3.md) — 2026-03-24

    All modules aligned to 3.3.0 — sceneview, arsceneview, sceneview-core, MCP server, SceneViewSwift, docs, and all references across the repo are now at a single unified version.

- [SceneView 3.2.x](https://github.com/sceneview/sceneview/releases/tag/v3.2.0) — 2026-03-20

    New node types: PhysicsNode, DynamicSkyNode, FogNode, ReflectionProbeNode, LineNode, PathNode, BillboardNode and TextNode. Release notes on GitHub.

- [SceneView 3.1.x](changelog/3.1.md) — 2026-03-20

    Demo app and sample updates; no library change among the highlights.

- [SceneView 3.0.x](changelog/3.0.md) — 2026-03-15

    Compose-native rewrite: the entire public API is redesigned around Jetpack Compose. Includes breaking changes.

- [SceneView 2.3.x](changelog/2.3.md) — 2026-12-22

    2.3.0: Filament 1.56.0 / ARCore 1.48.0. 2.3.1 to 2.3.5 are maintenance releases of the View-based 2.x line; their notes are on [GitHub Releases](https://github.com/sceneview/sceneview/releases/tag/v2.3.5).
