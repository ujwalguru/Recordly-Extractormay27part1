# Recordly

An open-source screen recorder and editor for walkthroughs, demos, and product videos — with auto-zoom, cursor effects, styled backgrounds, webcam overlays, and timeline editing.

## Run & Operate

- `cd recordly && PORT=3000 npx vite --config vite.web.config.ts` — run the Recordly web frontend (port 3000)
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

### Recordly (`recordly/`)
- React 18 + Vite 5 frontend
- Tailwind CSS 3 + Radix UI + shadcn/ui components
- Pixi.js 8 for canvas rendering (cursor effects, zoom compositions)
- GSAP + Motion for animations
- FFmpeg (static) for video export
- Electron 39 desktop app (Mac/Windows/Linux) — desktop build only

### Monorepo (workspace)
- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `recordly/src/` — React frontend (421 source files)
  - `recordly/src/App.tsx` — root component
  - `recordly/src/components/` — all UI components
  - `recordly/src/contexts/` — React contexts (app state)
  - `recordly/src/hooks/` — custom hooks
  - `recordly/src/lib/` — core logic (recording, export, effects)
  - `recordly/src/i18n/` — translations
  - `recordly/src/utils/` — shared utilities
- `recordly/electron/` — Electron main process (IPC, media server, native helpers)
- `recordly/vite.web.config.ts` — Vite config for web-only (no Electron) preview
- `lib/api-spec/openapi.yaml` — API contract source of truth
- `lib/db/src/schema/index.ts` — DB schema entry point

## Architecture decisions

- Electron IPC bridges the React renderer and the Node main process; screen capture, file I/O, and native cursor hooks live in the main process only.
- Pixi.js handles all real-time canvas composition (zoom regions, cursor overlays, background frames) in the renderer.
- FFmpeg-static bundles the binary; export pipelines are kicked off via IPC to the main process.
- The extension system allows community plugins to inject cursor sounds, device frames, wallpapers, and render hooks without touching core code.
- `.recordly` project files preserve full editor state for resumable sessions.
- `vite.web.config.ts` runs the React frontend without Electron for web previews.

## Product

Recordly records an entire display or single app window, then presents an editor with: drag-and-drop timeline trimming, manual and auto-zoom regions, cursor polishing, webcam bubble overlays, styled background frames, speed regions, text/image/figure annotations, and one-click export. Projects save as `.recordly` files.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Electron-specific APIs (`window.api.*`, IPC calls, native capture) are only available when running inside Electron — they will be undefined in the web dev server.
- The full Electron build requires native compilation (uiohook-napi, ffmpeg, platform capture helpers) — platform-specific, won't run in this Linux container.
- Use `vite.web.config.ts` (not `vite.config.ts`) for the web-only preview.
- `npm install --ignore-scripts` was used to skip native Electron module compilation.
- `package-lock.json` is used by Recordly (npm), not pnpm — keep them separate.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- Recordly README: `recordly/README.md`
- Extension system docs: `recordly/EXTENSIONS.md`
- Release process: `recordly/RELEASING.md`
