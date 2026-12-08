# Motionverse

Motionverse is a local-first motion gaming prototype. All five games are playable with camera and manual controls.

## Run locally

Use a Node.js version supported by the installed Vite release. The foundation was developed with Node 26.

```sh
npm ci
npm run dev
```

## Verify

```sh
npm run typecheck
npm run lint
npm test
npm run build
npx playwright install chromium
npm run test:e2e
```

The browser suite runs against the production preview. Configure an SPA fallback to `index.html` when hosting the distribution so direct route URLs resolve.

## Workspace

- `src/core` holds the game registry, persisted preferences, theme application, and contrast calculations.
- `src/pages` contains route views and the native game setup dialog.
- `public/art` contains original, locally served cover art.
- `docs` contains the full product specification and the implementation notes for each area.

Open a game from the catalog to choose camera or manual controls. Camera access is optional and starts only when you select Enable camera in Camera Studio. Finished sessions are saved in local IndexedDB and appear in Activity. Live camera compatibility on physical devices is still pending.


