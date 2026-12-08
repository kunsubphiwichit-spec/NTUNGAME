# CLAUDE.md — MOTIONVERSE V3 Architecture & Development Guide

This workspace implements **MOTIONVERSE V3**, a browser-based accessible motion gaming platform with five original games (`fruit-sort`, `finger-math`, `river-adventure`, `memory-cups`, `motion-boxing`).

## Authoritative Specifications

- [MOTIONVERSE V3 Specification](docs/MOTIONVERSE_V3.md)
- [Product Specification](docs/PRODUCT_SPEC.md)
- [AI Architecture](docs/AI_ARCHITECTURE.md)
- [Game Design](docs/GAME_DESIGN.md)
- [Performance](docs/PERFORMANCE.md)
- [Accessibility](docs/ACCESSIBILITY.md)

## Key V3 Architectural Rules

1. **Hybrid 2D/3D Rendering**:
   - **Motion Boxing**: Full 3D virtual fitness studio (Three.js) + 2D fallback + minimal 2D HUD. Dynamic descending training bags (`SPAWN` → `DROP_IN` → `SETTLE` → `READY` → `SUCCESS` → `EXIT` → `RECYCLE` → `NEXT`); no static light-based target selection.
   - **Fruit Sort**: 2.5D illustrated orchard environment with depth, animated baskets, circular carousel, and fruit emergence/arc animations.
   - **Finger Math**: 3D articulated virtual hands (Three.js) + lightweight 2D articulated fallback + clean 2D HUD.
   - **River Adventure**: Full 3D first-person environment (Three.js) with wooden boat bow, pooled segments, instanced/shared scenery + 2D Canvas fallback.
   - **Memory Cups**: 3D animated cups on a warm wooden tabletop (Three.js) + 2D fallback with fixed camera, curved swap paths, and stable cup IDs.

2. **Shared Core Services**:
   - `AnimationEngine`: Frame-rate-independent tweening, easing, sequences, pause/resume, cancellation, and reduced-motion support.
   - `AudioManager`: Categorized audio (`music`, `ui`, `sfx`, `voice`) unlocked on user gesture with mute and per-category volume controls.
   - `PerformanceManager`: Adaptive quality (`auto`, `low`, `medium`, `high`) using measured frame & inference windows with cooldowns.
   - `InputManager`: Semantic actions (`SELECT_LEFT`, `SELECT_CENTER`, `SELECT_RIGHT`, `GRAB`, `RELEASE`, `POINTER_MOVE`, `ANSWER_NUMBER`, `TARGET_LEFT`, `TARGET_RIGHT`, `TARGET_BOTH`, `PAUSE`, `RESUME`, etc.) decoupled from camera/DOM events, preventing duplicate or stale carryover.
   - `VoiceGuide`: Short Thai phrases with replay, mute, volume, and non-overlapping speech.

3. **Shared Stage, Camera & Onboarding**:
   - Six-layer stage (`GameStage`), keeping website navigation hidden during active play and respecting mobile safe-area insets.
   - Universal upper-right live camera preview (`UniversalCameraOverlay` + `CameraStudio`) sharing one `CameraManager` stream and `TrackingScheduler` inference pipeline.
   - **WATCH → TRY → PLAY** onboarding inside the actual game world, preceded by unique full-viewport Thai title screens (`เริ่มเล่น`, `วิธีเล่น`, `กลับหน้าหลัก`).

4. **Verification**:
   - Always run `npm run typecheck`, `npm run lint`, `npm test`, and `npm run build` after changes, plus Playwright E2E tests (`npm run test:e2e`).
   - Dispose all Three.js geometries, materials, textures, renderers, animation frames, audio nodes, and camera tracks on teardown.
