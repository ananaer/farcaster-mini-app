## Cursor Cloud specific instructions

This is a Farcaster Mini App called "Sheep a Sheep" — a tile-matching puzzle game. It is a client-side-only React SPA with no backend, no database, and no environment variables.

### Project layout

All source code lives under `farcaster-miniapp-pray/mini-app/`. All npm commands must be run from that directory.

### Common commands

See `farcaster-miniapp-pray/mini-app/package.json` for scripts:
- `npm run dev` — start Vite dev server (default port 5173)
- `npm run build` — TypeScript check + Vite production build
- `npm run lint` — Biome linter (`biome check src`)
- `npm run preview` — serve production build locally

### Known issues

- `biome.json` uses `root` and `assist` keys from Biome 2.x, but `package.json` pins `@biomejs/biome` to `^1.8.0` (installs 1.9.x). Running `npm run lint` fails with a deserialization error on these unknown keys. This is a pre-existing config mismatch in the repo.

### Dev server

- `npm run dev -- --host 0.0.0.0` to expose the dev server outside localhost (needed for Cloud Agent browser testing).
- The game is fully playable in a regular browser without the Farcaster client.
