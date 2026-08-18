# Un-bundle the portfolio's inlined assets

**Date:** 2026-08-18
**Status:** approved, ready for implementation plan
**Branch:** `unbundle-assets`

## Problem

`index.html` is a 1.46 MB single file produced by a custom asset bundler. All 27
assets — 17 woff2 fonts and 10 webp screenshots — are base64-inlined into a
`<script type="__bundler/manifest">` tag, and the real page lives JSON-stringified
in a `<script type="__bundler/template">` tag. A loader decodes every asset to a
Blob URL, string-replaces UUIDs in the template, and swaps the document.

Nothing of the real page can exist until the whole megabyte has downloaded and
been parsed. Measured on the live site with CPU throttling:

| | desktop, 5 Mbps, 4× CPU | mobile, 1.6 Mbps, 6× CPU |
|---|---|---|
| Hero visible | 5.08 s | **11.83 s** |
| Bytes to show the hero | 1,018 KB | 1,018 KB |
| Bytes for the whole page | 1,018 KB | 1,018 KB |

The bundling actively defeats three browser optimisations:

- **`unicode-range` is inert.** All 17 font files are paid for unconditionally.
- **`loading="lazy"` is inert.** Screenshots inside inactive tab panels are
  downloaded even though they are never displayed.
- **Caching is inert.** Changing one word of copy invalidates the whole
  megabyte for returning visitors.

The bundler's source does not exist on this machine, so `index.html` is a
generated artifact that can only be edited through an extract/rebuild dance
(`JSON.parse` the template line, edit, re-stringify, escape `</` → `<\/`).

## Measured target

A throwaway un-bundled build (same page, assets as normal files) was measured
under identical conditions:

| | bundled | un-bundled | change |
|---|---|---|---|
| `index.html` | 1.46 MB | 88 KB | −94% |
| Bytes to show hero | 1,018 KB | 374 KB | −63% |
| Bytes, whole page | 1,018 KB | 464 KB | −54% |
| Hero visible, desktop | 5.08 s | 3.20 s | −37% |
| Hero visible, mobile | 11.83 s | 3.02 s | **−74%** |

The un-bundled build renders correctly: 16/16 reveals fire, tabs, lightbox and
mobile menu work, no console errors, no horizontal overflow.

## Scope

### Phase 1 — Un-bundle

Extract the 27 manifest assets to real files and delete the bundler machinery.

- `assets/fonts/*.woff2` (17) and `assets/img/*.webp` (10), renamed from UUIDs
  to meaningful names (`fraunces-400-500-latin.woff2`,
  `packlog-analytics.webp`). Font names are disambiguated by unicode subset;
  several currently share a family+weight and differ only by subset.
- `index.html` becomes the current template with rewritten asset paths. The
  host page, `#__bundler_thumbnail`, `#__bundler_loading`, the
  `__bundler/manifest`, `__bundler/ext_resources` and `__bundler/template`
  script tags, and the entire loader are deleted.
- Everything shipped in `aa6eb01` is preserved: instant above-the-fold reveal,
  `#boot-splash`, the font hold, dark `color-scheme`.

`#boot-splash` is kept. Its job changes from covering the unpack wait to
covering the font wait, which still exists.

### Phase 2 — Fonts

Once the megabyte of HTML is gone, fonts are the bottleneck. Measured on the
un-bundled build at 1.6 Mbps: 8 files, 357 KB, first discovered at 658 ms
(only after CSS parse), last finishing at **4,653 ms**.

1. **Preload the above-the-fold faces.** `<link rel="preload" as="font"
   type="font/woff2" crossorigin>` in the head starts them at ~50 ms instead of
   658 ms.
2. **Drop unused faces.** The page renders English and Croatian only. The
   Vietnamese subsets (~57 KB) and the unidentified greek/cyrillic subsets
   (~47 KB) are never used — roughly 104 KB removable before any subsetting.
3. **Subset to the glyphs actually used.** The site's copy is fixed and known,
   which makes aggressive subsetting safe. Target: 357 KB → under 100 KB.
   Tooling is `fontTools` + `brotli`, which are **not** installed. They will run
   in a scratchpad virtualenv; only the resulting `.woff2` files enter the repo.
4. **Re-tune the boot-splash hold.** The 1200 ms JS cap and 1.6 s CSS
   auto-dismiss were chosen for in-memory Blob URLs, not network fetches.

### Out of scope

**Image re-encoding.** Measured CLS is already 0, and only ~90 KB of screenshots
load for a realistic visit because lazy loading plus hidden tab panels do their
job once un-bundled. No evidence of a problem, so no change.

## Risks

| Risk | Mitigation |
|---|---|
| New asset files stay untracked; live site 404s every font and image while looking perfect locally. This repo has hit this before. | `git status --untracked-files=all` before commit, and curl **every** asset URL against the live site after deploy — not just confirm the push. |
| Subsetting silently drops a glyph (e.g. `č`, `ć`, `—`, `→`, `↓`). | Build the subset character set from the rendered page text, not by hand. Visually diff hero and section headings before/after. |
| Losing a fix from `aa6eb01` during the rewrite. | `index.html` is generated from the *current* template, which already contains those fixes. Re-run the full interaction suite after. |
| Page becomes unrecoverable mid-change. | Work on `unbundle-assets`; `main` stays deployable throughout. |

## Verification

Reuse the harness built and proven during the `aa6eb01` work:

- Load-sequence screencast (CDP `Page.startScreencast`, CPU-throttled) — must
  still show only splash → finished page.
- Time-to-hero and bytes-transferred, before vs after, on both throttling
  profiles.
- Reflow check — geometry at reveal must equal settled geometry.
- Full interaction suite at 1440 px and 390 px: reveals, tabs, lightbox, Esc,
  hamburger, overflow, console errors.
- Failure paths: script-throws and `prefers-reduced-motion`.
- Post-deploy: every asset URL returns 200 with the right content-type.

## Documentation

`CLAUDE.md`'s "Architecture: index.html is a bundle, not hand-editable HTML"
section becomes wrong the moment this ships and must be rewritten — including
the editing workflow, the `</` → `<\/` escaping rule, and the warning about
locating the template line. The runtime gotchas about the reveal split and
`#boot-splash` stay; they still apply.
