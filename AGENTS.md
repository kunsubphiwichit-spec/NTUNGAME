# NTUNGAME workspace guide

## Work in phases

- For portal and library UI work, read [NTUNGAME V6.1 Design](docs/NTUNGAME_V6_DESIGN.md) first; it overrides earlier portal visual direction. Also read [V5](docs/NTUNGAME_V5.md), [V4](docs/MOTIONVERSE_V4.md), [V3](docs/MOTIONVERSE_V3.md), [the product specification](docs/PRODUCT_SPEC.md), and relevant domain docs before changing gameplay, onboarding, tracking or persistence behavior. Newer instructions supersede older visual requirements where they conflict.
- Execute phases sequentially without skipping verification. Run TypeScript, lint, applicable tests, and a production build before closing a phase. Record actual measurements and unverified platforms.
- Preserve working dependencies and avoid new cloud/physics services unless the specification calls for them.

## Architecture

- Use strict TypeScript, React function components, React Router, Tailwind, and semantic CSS variables. Keep app routes separate from engine code and lazy-load engine assets for the selected game.
- Hybrid 2D/3D rendering: use Three.js for 3D scenes (Finger Math articulated hands, River Adventure first-person 3D, Memory Cups 3D tabletop, Motion Boxing 3D fitness studio) with lightweight 2D fallbacks where needed, and 2.5D illustrated/Canvas rendering for Fruit Sort. Keep gameplay state machines decoupled from rendering.
- Keep the shared game registry authoritative for game IDs, input support, tracking requirements, and accessibility options. Game engines consume semantic actions through a shared `InputManager` without stale carryover or duplicate scoring.
- Shared Player & Systems: 6-layer `GameStage` (background, 3D/2D objects, effects, 2D HUD, upper-right live camera overlay, tutorial/pause/result overlays), shared `AnimationEngine` (pause-aware, reduced-motion aware), shared `AudioManager`, shared `PerformanceManager` (`LOW`/`MEDIUM`/`HIGH`/`AUTO`), and shared Thai `VoiceGuide`.
- Onboarding: separate tutorial pages at `/tutorial/:gameId` (watch-and-listen, no camera required, centralized manifest with future MP4/MP3 slots under `public/assets/tutorials/<gameId>/step-NN.*`) with unique full-viewport game title screens (`เริ่มเล่น`, `วิธีเล่น`, `คะแนนสูงสุด`, `กลับหน้าหลัก`). In-game guided lessons are optional only (replayable from pause/ready), never compulsory, and carry zero penalties.
- Keep high-frequency game and tracking state outside React and Zustand. Publish coarse HUD updates. Keep lifecycle transitions explicit and dispose of resources, Three.js geometries/materials/renderers, audio, and listeners on teardown, including under React Strict Mode.
- Request camera access only after explicit interaction. Use one shared `CameraManager` stream and local MediaPipe inference (`HandLandmarker` / `PoseLandmarker` loaded per game). Keep raw frames transient. Pause on tracking loss or interruption without deducting lives, and provide manual controls throughout.
- Store anonymous session summaries in Dexie (excluding tutorial and practice runs). Save low-frequency user preferences locally.

## Coding standards

- Use readable names, focused modules, accessible native controls, and explicit ownership of asynchronous work. Avoid speculative abstractions.
- Use visible focus, useful accessible names, reduced-motion support, responsive reflow, safe-area insets, and touch targets of at least 48px. Validate color pairs using the shared contrast service.
- Write tests against observable behavior. Separate synthetic/mocked tests from real-device verification. Record benchmarks with environment, procedure, and results.

## Current portal design
- Follow [NTUNGAME V6.1 Design](docs/NTUNGAME_V6_DESIGN.md) for portal UI work. Keep functioning game routes and gameplay services separate from portal styles.
- Track phase progress and verification gaps in [V6.1 progress](docs/NTUNGAME_V6.1_PROGRESS.md); keep [V6 progress](docs/NTUNGAME_V6_PROGRESS.md) as historical notes.
