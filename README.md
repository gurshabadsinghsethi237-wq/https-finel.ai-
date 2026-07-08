# finel.ai — Live Site Mirror

This is a **build-output mirror** of https://finel.ai/, downloaded on 2026-07-08
because the original pre-build source could not be located in the owner's
GitHub account. It contains the compiled/minified Vite bundle served in
production, not editable source code.

## Contents

- `index.html` — the single HTML shell served for every route (SPA)
- `assets/` — all JS chunks (main bundle + one per route/page) and the CSS bundle
- `robots.txt`, `sitemap.xml` — as served in production
- `favicon.svg`, `favicon.png`

## Confirmed SEO issues (matches prior audit)

1. Every route (e.g. `/tax`, `/bookkeeping`) serves byte-identical
   `index.html` — same `<title>`, meta description, and
   `<link rel="canonical" href="https://finel.ai">`. Verified: `diff` between
   `/` and `/tax` responses showed no HTML differences (only a Cloudflare
   bot-challenge token varies).
2. No SSR/prerendering: `<div id="root">` is empty in the raw HTML; content
   only appears after `assets/index-*.js` executes client-side.
3. Unknown routes return **HTTP 200** with the homepage/app shell instead of
   a 404 status, even though a `NotFound-*.js` chunk exists client-side
   (i.e. React Router likely renders a 404 UI, but the server never sets a
   404 status code).

## Limitation

Because this is minified build output, it is **not practical to edit
directly** to fix the issues above (per-route metadata, prerendering, status
codes). Real fixes need the pre-build source (React Router route config,
build/deploy pipeline) — this mirror is a snapshot/reference only.
