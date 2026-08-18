# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal portfolio site for Mate Radovčić, deployed via GitHub Pages from the `main` branch root of `mradovcic84/mradovcic84.github.io`. Live at https://mradovcic84.github.io/. Pushing to `main` publishes immediately.

There is no build system, package.json, linter, or test suite in the repo. The whole site is one file.

## Architecture: index.html is a bundle, not hand-editable HTML

`index.html` (~900 KB, ~180 lines) is produced by a custom asset bundler. It contains:

- A minimal host page (thumbnail SVG, "Unpacking..." indicator, loader script).
- `<script type="__bundler/manifest">` — one giant JSON line: `{uuid: {mime, compressed, data(base64)}}` holding all assets (webp app screenshots + woff2 fonts).
- `<script type="__bundler/template">` — one giant line: the JSON-stringified real HTML page. Image `src` and font `url()` values reference manifest UUIDs.

At load, the loader decodes each manifest entry to a `Blob` URL, string-replaces every UUID in the template with its blob URL, then swaps the document via `document.documentElement.replaceWith(parsedDoc)` and re-creates each `<script>` so it executes.

### Editing workflow

1. Extract: find the line matching `<script type="__bundler/template">`; the next line is the content. `JSON.parse` it to get plain HTML. Edit that.
2. Rebuild: `JSON.stringify` the edited HTML, then **escape `</` → `<\/`** before writing it back, otherwise an embedded `</script>` terminates the host script tag and the page dies with `Unterminated string in JSON`. (`\/` is a valid JSON escape, so `JSON.parse` restores the markup unchanged.) Same rule applies to the manifest line.
3. **Do not locate the template/manifest lines by searching for the substring `__bundler/template`** — the loader JS also contains that string in a `querySelector` call, and writing there corrupts the loader. Anchor on the full script tag.

New/changed images go into the manifest as base64 webp (sharp, quality ~80) under new or reused UUIDs.

### Runtime gotchas inside the template

- Template scripts run **after** `DOMContentLoaded` has already fired. Never rely on `addEventListener('DOMContentLoaded', ...)` alone; use the readyState guard: `if (document.readyState === 'loading') addEventListener('DOMContentLoaded', init); else init();`
- Never hide content with plain CSS that depends on JS to un-hide. Gate hiding behind a JS-added class (e.g. `html.reveal-ready [data-reveal]{opacity:0}`) so a script failure leaves everything visible.
- Project-card hover is pure CSS (`[data-card]:hover` with `!important` border-color). Don't reintroduce JS hover handlers — a past version wiped each card's per-accent border color on mouseleave.
- The favicon `<link>` must exist in the **template** head (not just the host head) to survive the document swap.
- The page must appear **in one step**. Two mechanisms keep it that way; don't remove either:
  - `init()` splits `[data-reveal]` elements into above/below the fold **before** adding `.reveal-ready`, and marks the above-fold ones `.in` in the same style recalc. Measuring the fold *after* adding `.reveal-ready` flushes styles, lets the browser compute `opacity:0`, and re-arms the very stagger this avoids — the site then opens as a bare nav bar and assembles the hero over ~1s.
  - `#boot-splash` in the template body is a pixel match for the host loader splash, so the document swap is invisible. It covers the page until the webfonts resolve (`document.fonts.load()` → `document.fonts.ready`, capped at 1200ms), otherwise the hero paints in fallback faces and reflows. It also dismisses itself from CSS at 1.6s, so no script failure can strand the page behind it.
- Host splash and page background must both stay `#08090A`. The host page was cream (`#faf9f5`), which flashed light on every load and put cream letterbox bars beside the thumbnail.

## Validating changes

Serve the folder over HTTP and load it with Playwright using `channel: 'msedge'` (this machine has Edge, not Chrome). Check at desktop (1440px) and mobile (390px):

- No console errors or page errors (the loader also paints a red on-page error sink if anything throws).
- The load sequence shows only: splash → finished page. Screencast it (CDP `Page.startScreencast` with CPU throttling) and check no frame shows partial content, fallback fonts, or a nav bar on an empty body.
- All images load — scroll through the page first, screenshots are `loading="lazy"`.
- Interactive features: mobile hamburger menu (`#menu-btn`/`#mnav`, ≤820px), screenshot lightbox (`#lightbox`, opens from any `img.shot-img`), nav scroll-spy (`a.nl` + `aria-current`).
- No horizontal overflow on mobile.

## Other files

- `og-image.png` — referenced by the OG/Twitter meta tags in the template; keep 1200×630.
