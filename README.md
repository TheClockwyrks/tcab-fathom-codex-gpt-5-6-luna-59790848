# Fathom

Fathom is a browser-only bioluminescent deep-sea maze chase. Explore by light, reveal bends with sonar, manage your brightness, and survive three hunters with different senses.

## Run

```sh
npm install
npm run dev
```

For a static production build:

```sh
npm ci
npm run build
```

Serve `dist/` with any static file server. The build uses relative URLs and works from a nested base path.

## Controls

Arrow keys or WASD move. Space emits sonar, Shift drops ink, P/Esc pauses, M toggles mute, and Backtick toggles the diagnostic overlay. Menus use arrows/WASD and Enter/Space.

The deterministic `window.__fathom` API is available for inspection and automation; see `specs/instrumentation.md`.
