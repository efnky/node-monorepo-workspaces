# node-monorepo-workspaces 🔴

An npm **workspaces** monorepo. The root has **no framework** — the actual app
lives in a workspace subdir.

- Root `package.json` declares `workspaces: ["packages/*"]` and nothing else
  (no framework dependency, no entry point, no start script).
- The real app is `packages/web` — an Express server (`server.js` + `start`).

## Expected on deploy
**Detection is ROOT-ONLY: it inspects the root `package.json` and never
descends into `packages/*`. The root has no framework / no entry point, so the
Express app in `packages/web` is missed. Verify the GAP.**

See the **monorepo section** of the platform README: workspace subdirectories
are not scanned for framework detection — only the repo root is.

Local install hoists workspace deps to the root `node_modules` (so `npm install`
succeeds), but that does not change root-only *detection*.

## Run (real app)
```bash
npm install
node packages/web/server.js
```
