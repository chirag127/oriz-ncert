# oriz-ncert agent guide

Free NCERT textbook directory. Users browse, search and download NCERT books
by class, subject and language. PDF links point straight at `ncert.nic.in`;
nothing is re-hosted.

- Live site: <https://ncert.oriz.in>
- Repo: <https://github.com/chirag127/oriz-ncert> (public, MIT)
- Knowledge: [`okf/index.md`](okf/index.md). Read it before larger changes.

## Stack

- Astro static site (SSG) with React islands, Tailwind CSS 4, `@vite-pwa/astro`.
- Optional Clerk sign-in (shared `*.oriz.in` SSO) and Firestore bookmarks.
- Optional AI chapter help through `@chirag127/oz-ai` (no key).
- Hosted on Cloudflare (static assets, `wrangler.toml`).
- Tooling: Biome, Vitest (happy-dom), Playwright.

## Commands

Node `>=22.12`, pnpm `10.34.3` (from `package.json`).

| Job | Command |
| --- | --- |
| Install | `pnpm install --frozen-lockfile` |
| Dev server | `pnpm dev` (http://localhost:4321) |
| Build | `pnpm build` (writes `dist/`) |
| Type check | `pnpm typecheck` (`astro check`) |
| Lint | `pnpm lint` (`biome check src tools astro.config.mjs`) |
| Unit tests | `pnpm test` (`vitest run`, files `src/**/*.test.ts(x)`) |
| E2E tests | `pnpm test:e2e` (Playwright, `tests/e2e/`) |
| Deploy | `pnpm build && wrangler deploy` |

Healthy output looks like this:

```text
pnpm test   ->  Test Files  N passed (N)  /  Tests  N passed (N)
pnpm lint   ->  Checked N files in Nms. No fixes applied.
pnpm build  ->  [build] N page(s) built in N.NNs  /  [build] Complete!
```

Windows: pnpm can skip the `@esbuild/win32-x64` optional binary, and the
Astro build then crashes (exit 3221226505). Use
`npm install --legacy-peer-deps && npm run build` on Windows.

## CI

- `.github/workflows/ci.yml`: shared `chirag127/workflows` Astro PWA job, plus
  a `unit-tests` job (`pnpm install --frozen-lockfile --ignore-scripts`,
  `pnpm test`).
- `.github/workflows/deploy.yml`: after green CI on `main`, builds and runs
  `wrangler pages deploy dist --project-name=oriz-ncert`.
- Other workflows: MegaLinter, Scorecard, PDF merge, GitHub Pages mirror,
  Android TWA and Windows packaging, prerelease.

## Constraints

- Free content stays public. Clerk gates only account features.
- Client code uses only `PUBLIC_*` keys (`PUBLIC_CLERK_PUBLISHABLE_KEY`,
  `PUBLIC_FIREBASE_*`, `PUBLIC_BASE_PATH`). Never ship a secret key.
- Never re-host PDFs. Link to `ncert.nic.in`.
- Book data lives in `data/` and is copied to `public/data/`. Keep both in sync.
- Commit on `main` with conventional commits. Run `pnpm lint && pnpm test`
  before pushing. Scan for secrets before every push (public repo).
- UI follows the workspace kit rules: shadcn/ui default look for React parts.
