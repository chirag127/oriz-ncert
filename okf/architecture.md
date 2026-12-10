---
type: Architecture
description: How the oriz-ncert static site is built, what it serves and which optional services it uses.
tags: [astro, cloudflare, pwa, ncert]
generated: { by: claude-code, at: 2026-12-10 }
sources:
  - id: readme
    resource: README.md
    title: Repository README
  - id: astro
    resource: astro.config.mjs
    title: Astro config
  - id: wrangler
    resource: wrangler.toml
    title: Cloudflare Wrangler config
---

# Architecture

## Build and data

- Astro builds static pages from `data/books.json` and `data/metadata/`
  (books, classes, subjects, languages, book codes) and
  `data/search-index/documents.json`.[^readme]
- The same JSON files are copied under `public/data/` for client-side use.
- Data helpers: `src/lib/books.ts`, `src/lib/catalog.ts`, `src/lib/types.ts`.

## Routes (`src/pages/`)

- `/` catalogue, `/browse`, `/search` (client-side search island).
- `/[class]/`, `/[class]/[subject]/[lang]` listings.
- `/book/[bookCode]` detail page with chapter and whole-book PDF links.
- Legal pages under `/legal/*` plus `about`, `contact`, `privacy`, `terms`,
  `refunds`, `disclaimer`; `robots.txt.ts` and a generated sitemap.

## Client features

- React islands: `BookSearch`, `BookDetail`, `BookGrid`, `SaveBook`,
  `ChapterAI`, `Shelf`, `AccountButton`.
- PWA via `@vite-pwa/astro`: auto update, offline shell, navigation fallback
  that skips `/api/`, `/account`, sitemaps and `robots.txt`.[^astro]
- Optional Clerk sign-in and Firestore bookmark sync (`src/lib/firebase.ts`).
  Bookmark sync is marked WIP in the README.

## Hosting

- Cloudflare Worker static assets from `./dist`, `404-page` not-found
  handling, project `oriz-ncert`, custom domain `ncert.oriz.in` bound in the
  dashboard.[^wrangler]
- `astro.config.mjs` sets `site` to `https://oriz-ncert.pages.dev` and allows
  `PUBLIC_BASE_PATH` to change the base path (used for the GitHub Pages mirror).
- PDFs are never re-hosted; links go to `ncert.nic.in`.

## Other tooling

- `tools/python/pdf_utils.py` merges PDFs (used by the `merge-pdfs` workflow).

[^readme]: README.md
[^astro]: astro.config.mjs
[^wrangler]: wrangler.toml
