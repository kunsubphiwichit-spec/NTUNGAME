# Third-party notices

Phase 01 has locally served Inter and Noto Sans Thai variable fonts, distributed under the SIL Open Font License 1.1. The complete font notices are included in the distribution under `licenses/`.

The application uses React, React DOM, React Router, Zustand, and Lucide icons. Development uses Vite, TypeScript, Tailwind CSS, Oxlint, Vitest, and Playwright. Direct dependencies and their versions are recorded in the npm manifest and lockfile. See the corresponding installed packages for their full license texts. The catalog cover images and hero were generated for Motionverse.



## MediaPipe runtime and browser test fixtures

The distribution contains the official versioned Google MediaPipe Hand Landmarker and Pose Landmarker Lite task archives and the matching `@mediapipe/tasks-vision@1.2.3` WASM loaders. The MediaPipe license is in `public/licenses/MediaPipe-Apache-2.0.txt`. Model sources and SHA-256 checksums are listed in [AI architecture](docs/AI_ARCHITECTURE.md).

The browser suite uses small photographs published in the Google MediaPipe test assets bucket. They exercise real on-device model inference with a test-only captured canvas stream. Fixture photos are outside the production public directory. [MediaPipe source repository](https://github.com/google-ai-edge/mediapipe)


## River Adventure renderer

River Adventure uses Three.js under the MIT license. The upstream notice is included as `public/licenses/Three-MIT.txt` and is copied into the production distribution.
