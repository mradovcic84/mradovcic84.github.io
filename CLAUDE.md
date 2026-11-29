# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal portfolio site for Mate Radovčić, deployed via GitHub Pages from the `main` branch root of `mradovcic84/mradovcic84.github.io`. Live at https://mradovcic84.github.io/. Pushing to `main` publishes immediately.

There is no build system, package.json, linter, or test suite in the repo. `index.html` is hand-editable HTML; assets sit beside it in `assets/`.

## Architecture

`index.html` is plain, directly editable HTML — one file with an inline `<style>` and one inline `<script>` at the end of `<body>`. Edit it like any HTML file.

Assets are normal files:

- `assets/fonts/*.woff2` — 8 files: Fraunces (roman + italic) and Geist and Geist Mono, each in `latin` and `latin-ext`.
- `assets/img/*.webp` — 2 ShiftBridge screenshots.

It used to be a 1.46 MB single file produced by a custom asset bundler, with every asset base64-inlined and the real page JSON-stringified inside a `<script>` tag. That is gone (see `docs/superpowers/specs/2026-08-18-unbundle-assets-design.md`). If you find instructions anywhere about `__bundler/manifest`, `__bundler/template`, or escaping `</` → `<\/`, they are stale — the bundler's source never existed in this repo and the format is no longer used.

### Fonts are subsetted — this constrains new copy

The woff2 files contain only the glyphs this page needs: everything rendered on the page, plus printable ASCII, the full Croatian alphabet, common European accents, and typographic punctuation. Full charset lives in the design spec's history; it was derived from the rendered DOM, not hand-written.

**If you add copy with a character outside that set, it silently falls back to a system font.** Nothing errors, nothing warns — the glyph just looks wrong. Greek, Cyrillic, Vietnamese and box-drawing characters are all absent. If new copy needs them, re-subset from unsubsetted sources (Google Fonts) rather than editing the woff2 files.

The files are also **instanced to the weights the page uses**: Fraunces roman 400–500, Fraunces italic a static 400 (there is no italic 500 face), Geist 300–600, Geist Mono 400–500. Copy set in a weight outside those ranges is faux-bolded or snapped — re-instance from the unsubsetted sources if a design needs it.

Note that `→`, `✉` and `✕` already render from a system font — they fall outside every subset's `unicode-range`, and did so before subsetting too.

### Adding or changing a screenshot

Drop the webp into `assets/img/` and point the `<img src>` at it. Keep `loading="lazy"`, so a screenshot below the fold is not downloaded until the visitor scrolls near it.

## Runtime gotchas

- The inline script runs at the end of `<body>`; keep the readyState guard (`if (document.readyState === 'loading') addEventListener('DOMContentLoaded', init); else init();`).
- Never hide content with plain CSS that depends on JS to un-hide. Gate hiding behind a JS-added class (e.g. `html.reveal-ready [data-reveal]{opacity:0}`) so a script failure leaves everything visible.
- Hover effects are pure CSS. Don't reintroduce JS hover handlers — a past version wiped each card's per-accent border color on mouseleave.
- The page must appear **in one step**. Three mechanisms keep it that way; don't remove any:
  - `init()` splits `[data-reveal]` elements into above/below the fold **before** adding `.reveal-ready`, and marks the above-fold ones `.in` in the same style recalc. Measuring the fold *after* adding `.reveal-ready` flushes styles, lets the browser compute `opacity:0`, and re-arms the very stagger this avoids — the site then opens as a bare nav bar and assembles the hero over ~1s.
  - `#boot-splash` covers the page until the webfonts resolve (`document.fonts.load()` → `document.fonts.ready`, JS cap 2500 ms), otherwise the hero paints in fallback faces and reflows. It also dismisses itself from CSS at 3 s so no script failure can strand the page behind it. **The CSS delay must stay above the JS cap** — when it was below, the backstop cleared the splash while fonts were still loading, which is the exact flash the splash exists to prevent. Both are main-thread timers, so under heavy font decode they fire later than nominal; treat them as an upper bound, not a schedule.
  - Six font files are `<link rel="preload">`ed: the four latin files plus Geist and Geist Mono latin-ext, which carry the Č/Ć of the name. The Fraunces latin-ext files are deliberately not preloaded because no Fraunces copy uses latin-ext glyphs — if that changes, preload them again and add the text to the `init()` font probe. Keep `crossorigin` on every one — fonts fetch in CORS mode, and omitting it causes a silent *duplicate* download rather than an error.
- Page background and the `#boot-splash` background must stay `#08090A`, and `color-scheme: dark` must stay on `html`. Without it the browser paints a white canvas before the CSS lands.

## Validating changes

Serve the folder over HTTP and load it with Playwright using `channel: 'msedge'` (this machine has Edge, not Chrome). Check at desktop (1440px) and mobile (390px):

- No console errors, page errors, or any response >= 400. A stale `assets/` path 404s silently and the page still looks almost right.
- Serve with correct MIME types for `.woff2` and `.webp`; a plain static server that guesses `application/octet-stream` will make fonts fail in ways that do not reproduce on GitHub Pages.
- The load sequence shows only: splash → finished page. Screencast it (CDP `Page.startScreencast` with CPU throttling) and check no frame shows partial content, fallback fonts, or a nav bar on an empty body.
- All images load — scroll through the page first, screenshots are `loading="lazy"`.
- Interactive features: mobile hamburger menu (`#menu-btn`/`#mnav`, ≤820px), screenshot lightbox (`#lightbox`, opens from any `img.shot-img`), nav scroll-spy (`a.nl` + `aria-current`).
- No horizontal overflow on mobile.

## Other files

- `og-image.png` — referenced by the OG/Twitter meta tags in `index.html`; keep 1200×630, saved as opaque RGB (well under 300 KB so chat apps show the preview).
- `apple-touch-icon.png` (180×180) and `favicon.ico` — linked from both `index.html` and `404.html`.
- `docs/superpowers/` — the design spec and implementation plan for the un-bundling.
