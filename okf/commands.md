---
type: Reference
description: Build, test, lint and deploy commands for oriz-ncert and how CI runs them.
tags: [commands, ci, pnpm, windows]
generated: { by: claude-code, at: 2026-12-10 }
sources:
  - id: pkg
    resource: package.json
    title: package.json scripts
  - id: ci
    resource: .github/workflows/ci.yml
    title: CI workflow
  - id: deploy
    resource: .github/workflows/deploy.yml
    title: Deploy workflow
---

# Commands

Requires Node `>=22.12` and pnpm `10.34.3`.[^pkg]

| Script | Runs |
| --- | --- |
| `pnpm dev` | `astro dev` |
| `pnpm build` | `astro build` to `dist/` |
| `pnpm preview` | `astro preview` |
| `pnpm typecheck` | `astro check` |
| `pnpm lint` | `biome check src tools astro.config.mjs` |
| `pnpm format` | `biome format --write .` |
| `pnpm test` | `vitest run` (happy-dom, `src/**/*.{test,spec}.{ts,tsx}`) |
| `pnpm test:e2e` | `playwright test` (`tests/e2e/`) |
| `pnpm test:coverage` | `vitest run --coverage` (v8) |
| `pnpm deploy` | `wrangler deploy` |

## CI

- `ci.yml` calls `chirag127/workflows/.github/workflows/ci-astro-pwa.yml@main`
  and runs a `unit-tests` job: `pnpm install --frozen-lockfile --ignore-scripts`
  then `pnpm test`.[^ci]
- `deploy.yml` runs after a green `ci` on `main` (or by hand): `pnpm build`,
  then `wrangler pages deploy dist --project-name=oriz-ncert`.[^deploy]

## Windows

- pnpm can skip the `@esbuild/win32-x64` optional binary and the Astro build
  crashes (exit 3221226505). Use `npm install --legacy-peer-deps && npm run build`.
- 2026-12-10: with the local `node_modules` as found, `vitest run` failed with
  `ERR_MODULE_NOT_FOUND` and `biome check` reported errors. Reinstall
  dependencies before trusting local results; CI is the reference.

[^pkg]: package.json
[^ci]: .github/workflows/ci.yml
[^deploy]: .github/workflows/deploy.yml
