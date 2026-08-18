# Un-bundle Assets Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the 1.46 MB single-file asset bundle with normal asset files, then fix the font loading that becomes the bottleneck afterwards.

**Architecture:** `index.html` today is a host page plus a loader plus two giant JSON payload lines. We extract the 27 base64 assets from the manifest into `assets/fonts/` and `assets/img/`, promote the embedded template to be the real `index.html` with rewritten asset paths, and delete the loader entirely. Then we preload, prune and subset the fonts.

**Tech Stack:** Static HTML/CSS/JS on GitHub Pages. No build system, no package.json, no test framework in the repo — verification is a Playwright harness that lives in the scratchpad and never enters the repo. Font subsetting uses `fontTools` + `brotli` in a scratchpad virtualenv.

**Spec:** `docs/superpowers/specs/2026-08-18-unbundle-assets-design.md`

## Global Constraints

- Branch is `unbundle-assets`. `main` must stay deployable at every point.
- Playwright must launch with `channel: 'msedge'` — this machine has Edge, not Chrome.
- Verify at desktop **1440×900** and mobile **390×844**.
- Throttling profiles for all before/after numbers: desktop **4× CPU, 5 Mbps**; mobile **6× CPU, 1.6 Mbps**; both 70 ms latency.
- Baseline to beat (measured on `aa6eb01`): hero visible **5.08 s** desktop / **11.83 s** mobile; whole page **1,018 KB**.
- Preserve every fix from `aa6eb01`: instant above-the-fold reveal, `#boot-splash`, the font hold, `color-scheme: dark`.
- Bash heredocs on this machine collapse `\\` to `\`. Never write a literal backslash into a heredoc — build it with `String.fromCharCode(92)` or use the Write tool.
- The site is served from repo root; asset paths in HTML are relative (`assets/img/foo.webp`), no leading slash.

---

### Task 1: Extract the 27 assets to real files

**Files:**
- Create: `assets/fonts/*.woff2` (17 files), `assets/img/*.webp` (10 files)
- Read only: `index.html` (the manifest line)
- Tooling (scratchpad, not committed): `extract-assets.js`

**Interfaces:**
- Consumes: nothing.
- Produces: a JSON map `uuid -> relative asset path` written to the scratchpad as `asset-map.json`, consumed by Task 2.

- [ ] **Step 1: Write the extraction script**

Scratchpad `extract-assets.js`. Font names come from the `@font-face` block that references each UUID, so they are self-describing; image names come from an explicit table because two SatnicaPro shots share a family name.

```js
const fs = require('fs'), path = require('path');
const REPO = process.argv[2], OUT = process.argv[3]; // OUT = scratchpad asset-map.json

const IMG_NAMES = {
  '5a1c9e00-d1a2-4b3c-9e4f-0a1b2c3d0001': 'satnicapro-dashboard',
  '5a1c9e00-d1a2-4b3c-9e4f-0a1b2c3d0002': 'satnicapro-roster-matrix',
  'ac899015-899d-4fea-a6b2-3ef39673658d': 'materialbook-batch-management',
  '1bce5f2f-4c2b-4437-b4a5-5e869e4d2926': 'materialbook-audit-log',
  '7a1f9c20-3e44-4b88-9d12-0a1b2c3d4e5f': 'shiftbridge-dashboard',
  '2b7c9d10-4e55-4a99-b0c3-1d2e3f4a5b6c': 'shiftbridge-handover-items',
  '3df30ce4-d7be-4209-a9ec-d8a1378d0d06': 'packlog-session-detail',
  '818e3b9d-62d4-4e9c-8473-4c5c81f279ef': 'packlog-analytics',
  '1352687a-a992-4947-865d-9ef2103d6189': 'vialops-run-summary',
  '5d18cd1d-a76c-4c3d-9ebb-52c234f35a97': 'vialops-opex-excel-report',
};

const lines = fs.readFileSync(path.join(REPO, 'index.html'), 'utf8').split('\n');
const mi = lines.findIndex(l => l.trim() === '<script type="__bundler/manifest">');
const ti = lines.findIndex(l => l.trim() === '<script type="__bundler/template">');
if (mi < 0 || ti < 0) throw new Error('bundler script tags not found');
const manifest = JSON.parse(lines[mi + 1]);
const template = JSON.parse(lines[ti + 1]);

// Derive a self-describing name for each font from its @font-face block.
const faces = {};
const re = /@font-face\s*\{([^}]*)\}/g;
let m;
while ((m = re.exec(template))) {
  const body = m[1];
  const get = k => {
    const r = new RegExp(k + ':\\s*([^;]+);').exec(body);
    return r ? r[1].trim().replace(/['"]/g, '') : '';
  };
  const url = /url\("([^"]+)"\)/.exec(body);
  if (!url) continue;
  const range = get('unicode-range');
  const subset = range.includes('U+1EA0') ? 'vietnamese'
    : range.includes('U+0100-02BA') ? 'latin-ext'
    : range.includes('U+0000-00FF') ? 'latin'
    : range.includes('U+0370') ? 'greek'
    : range.includes('U+0400') ? 'cyrillic'
    : 'other';
  const f = faces[url[1]] || (faces[url[1]] = {
    fam: get('font-family'), style: get('font-style'), subset, weights: new Set(), ranges: new Set(),
  });
  f.weights.add(get('font-weight'));
  f.ranges.add(range);
}

const map = {};
const usedNames = new Set();
let nFont = 0, nImg = 0, bytes = 0;
fs.mkdirSync(path.join(REPO, 'assets/fonts'), { recursive: true });
fs.mkdirSync(path.join(REPO, 'assets/img'), { recursive: true });

for (const [uuid, entry] of Object.entries(manifest)) {
  const buf = Buffer.from(entry.data, 'base64');
  bytes += buf.length;
  let rel;
  if (entry.mime === 'font/woff2') {
    const f = faces[uuid];
    if (!f) throw new Error('font ' + uuid + ' has no @font-face block');
    const w = [...f.weights].sort().join('-');
    let base = [f.fam.replace(/\s+/g, ''), f.style === 'italic' ? 'italic' : null, w, f.subset]
      .filter(Boolean).join('-').toLowerCase();
    // "other" subsets are not unique on their own — disambiguate with a counter.
    let name = base, n = 2;
    while (usedNames.has(name)) name = base + '-' + n++;
    usedNames.add(name);
    rel = 'assets/fonts/' + name + '.woff2';
    nFont++;
  } else if (entry.mime === 'image/webp') {
    const nm = IMG_NAMES[uuid];
    if (!nm) throw new Error('image ' + uuid + ' has no name in IMG_NAMES');
    rel = 'assets/img/' + nm + '.webp';
    nImg++;
  } else {
    throw new Error('unexpected mime ' + entry.mime + ' for ' + uuid);
  }
  fs.writeFileSync(path.join(REPO, rel), buf);
  map[uuid] = rel;
}
delete map.__used;

if (nFont !== 17) throw new Error('expected 17 fonts, wrote ' + nFont);
if (nImg !== 10) throw new Error('expected 10 images, wrote ' + nImg);
fs.writeFileSync(OUT, JSON.stringify(map, null, 1));
console.log('wrote ' + nFont + ' fonts + ' + nImg + ' images, ' + (bytes / 1024).toFixed(0) + 'KB total');
```

- [ ] **Step 2: Run it**

```bash
node extract-assets.js "<repo>" asset-map.json
```

Expected: `wrote 17 fonts + 10 images, 997KB total`. Any thrown error means a UUID is unaccounted for — fix the table rather than loosening the assertion.

- [ ] **Step 3: Verify the files are real and well-formed**

```bash
cd "<repo>"
ls assets/fonts | wc -l          # expect 17
ls assets/img   | wc -l          # expect 10
file assets/img/*.webp | grep -c "Web/P"   # expect 10
head -c 4 assets/fonts/fraunces-400-500-latin.woff2 | xxd | head -1  # expect "wOF2"
du -sh assets                    # expect ~1.0M
```

- [ ] **Step 4: Commit**

```bash
git add assets
git commit -m "Extract bundled assets to assets/fonts and assets/img"
```

---

### Task 2: Promote the template to be the real index.html

**Files:**
- Modify: `index.html` (wholesale replacement)
- Tooling (scratchpad): `build-unbundled.js`

**Interfaces:**
- Consumes: `asset-map.json` from Task 1.
- Produces: an `index.html` with no `__bundler/*` script tags and no loader.

- [ ] **Step 1: Write the build script**

```js
const fs = require('fs'), path = require('path');
const REPO = process.argv[2], MAP = process.argv[3];

const lines = fs.readFileSync(path.join(REPO, 'index.html'), 'utf8').split('\n');
const ti = lines.findIndex(l => l.trim() === '<script type="__bundler/template">');
if (ti < 0) throw new Error('template tag not found');
let html = JSON.parse(lines[ti + 1]);
const map = JSON.parse(fs.readFileSync(MAP, 'utf8'));

for (const [uuid, rel] of Object.entries(map)) {
  if (html.indexOf(uuid) === -1) throw new Error('uuid absent from template: ' + uuid);
  html = html.split(uuid).join(rel);
}
if (/[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}/.test(html)) {
  throw new Error('a bundler UUID survived the rewrite');
}
if (html.indexOf('__bundler') !== -1) throw new Error('bundler machinery survived');
if (!html.startsWith('<!DOCTYPE html>')) throw new Error('template lost its doctype');

fs.writeFileSync(path.join(REPO, 'index.html'), html);
console.log('index.html is now ' + (Buffer.byteLength(html) / 1024).toFixed(1) + 'KB');
```

- [ ] **Step 2: Run it and check the size collapsed**

```bash
node build-unbundled.js "<repo>" asset-map.json
```

Expected: `index.html is now ~88KB` (was 1432 KB).

- [ ] **Step 3: Confirm the bundler is gone and the page is intact**

```bash
cd "<repo>"
grep -c "__bundler" index.html          # expect 0 (grep exits 1 — that is the pass)
grep -c "boot-splash" index.html        # expect >0, the aa6eb01 fix survived
grep -c "reveal-ready" index.html       # expect >0
grep -o 'assets/img/[a-z-]*\.webp' index.html | sort -u | wc -l   # expect 10
grep -o 'assets/fonts/[a-z0-9-]*\.woff2' index.html | sort -u | wc -l  # expect 17
```

- [ ] **Step 4: Serve locally and run the full interaction suite**

Serve the repo root over HTTP with correct MIME types for `.webp` and `.woff2`, then run the harness at both viewports. Every one of these must hold:

- `aboveFoldHidden: 0` — hero is not hidden at load
- `revealedAll: 16/16`, `stuckHidden: 0` after scrolling
- `leftoverAnimClass: 0`
- `hOverflow: false` at 390 px
- tabs collapse to 1 visible panel; clicking a tab switches it
- lightbox opens from a visible screenshot and closes on Esc
- hamburger toggles at 390 px
- `errors: []`

- [ ] **Step 5: Confirm every asset actually loads**

```js
// no 404s and no zero-width images among those that should load
const bad = await page.evaluate(() => {
  const imgs = [...document.querySelectorAll('img')]
    .filter(i => i.offsetParent !== null && i.hasAttribute('src'));
  return imgs.filter(i => i.complete && i.naturalWidth === 0).map(i => i.src);
});
// expect []
```

Also assert no response had status >= 400.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "Serve the page directly instead of unpacking it from a bundle"
```

---

### Task 3: Measure Phase 1 against the baseline

**Files:** none modified. Produces numbers that gate Phase 2.

- [ ] **Step 1: Record time-to-hero and bytes on both profiles**

Metric definition (must match the baseline exactly): hero is visible when `#boot-splash` is absent-or-hidden **and** the `h1` computed opacity is > 0.95.

- [ ] **Step 2: Compare against the Global Constraints baseline**

| | baseline (`aa6eb01`) | after Phase 1 | target |
|---|---|---|---|
| hero visible, desktop | 5.08 s | ? | < 3.5 s |
| hero visible, mobile | 11.83 s | ? | < 3.5 s |
| whole page bytes | 1,018 KB | ? | < 500 KB |

If mobile is not under 3.5 s, stop and investigate before starting Phase 2 — the un-bundling did not do what the spike predicted.

- [ ] **Step 3: Confirm the load sequence is still clean**

Screencast at 4× CPU. Must still show only: blank → splash → finished page. No frame may show partial content, fallback fonts, or a nav bar on an empty body.

- [ ] **Step 4: Confirm no reflow after reveal**

Geometry (top/height/width of `h1`, hero `p`, button row, nav link) captured the moment the splash clears must equal geometry 3 s later.

---

### Task 4: Delete the font faces the page never uses

**Files:**
- Modify: `index.html` (the `@font-face` blocks in the inline `<style>`)
- Delete: the corresponding files in `assets/fonts/`

- [ ] **Step 1: Prove which subsets are actually exercised**

Load the page, scroll it end to end, then read which font files the browser fetched:

```js
const used = await page.evaluate(() =>
  performance.getEntriesByType('resource')
    .filter(r => /\.woff2$/.test(r.name))
    .map(r => r.name.split('/').pop()));
```

Do this at both viewports and union the results. Anything never fetched across the whole page is a deletion candidate.

- [ ] **Step 2: Sanity-check the candidates against the copy**

Expected deletions: all `*-vietnamese.woff2` (~57 KB) and the greek/cyrillic/`other` subsets (~47 KB). The page renders English plus Croatian diacritics (`č`, `ć`, `ž`, `Č`, `Ć`), which live in **latin** and **latin-ext** — those must stay.

Confirm no Vietnamese, Greek or Cyrillic characters exist in the copy:

```bash
grep -oP '[\x{0102}-\x{1EF9}\x{0370}-\x{03FF}\x{0400}-\x{04FF}]' index.html | sort -u
```

Expected: empty. If anything prints, keep the subset that covers it.

- [ ] **Step 3: Remove the `@font-face` blocks and their files**

Delete each unused `@font-face { ... }` block from the inline `<style>` and `git rm` the matching woff2.

- [ ] **Step 4: Re-verify**

Re-run the full interaction suite at both viewports, plus a visual check of the hero and each section heading. Assert zero 404s — a stale `url()` pointing at a deleted file is the failure mode here.

- [ ] **Step 5: Commit**

```bash
git add -A index.html assets/fonts
git commit -m "Drop font subsets the page never renders"
```

---

### Task 5: Preload the above-the-fold faces

**Files:**
- Modify: `index.html` (head)

- [ ] **Step 1: Identify which faces the first viewport needs**

Load at 390×844 **without scrolling** and read the fetched woff2 list (same snippet as Task 4 Step 1). Those are the preload set. Expect roughly: Fraunces latin + latin-ext (normal and italic), Geist latin + latin-ext, Geist Mono latin.

- [ ] **Step 2: Add preload links**

Immediately before the inline `<style>` in the head, one line per critical face:

```html
<link rel="preload" href="assets/fonts/fraunces-400-500-latin.woff2" as="font" type="font/woff2" crossorigin>
```

`crossorigin` is mandatory even same-origin — fonts are fetched in CORS mode, and omitting it causes a **second, duplicate** download rather than an error, which is easy to miss.

- [ ] **Step 3: Verify the preloads are used, not wasted**

```js
const t = await page.evaluate(() =>
  performance.getEntriesByType('resource')
    .filter(r => /\.woff2$/.test(r.name))
    .map(r => ({ n: r.name.split('/').pop(), start: Math.round(r.startTime) })));
```

Every preloaded file must appear **once**, with `start` under ~100 ms (was 658 ms). A duplicate entry means `crossorigin` is missing or the href does not match exactly. Also confirm the browser logs no "preloaded but not used" console warning.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Preload the fonts the first screen needs"
```

---

### Task 6: Subset the fonts to the glyphs actually used

**Files:**
- Modify: `assets/fonts/*.woff2` (replaced in place)
- Tooling (scratchpad venv): `fontTools`, `brotli`

- [ ] **Step 1: Create the venv**

```bash
python -m venv .venv-fonts
./.venv-fonts/Scripts/python -m pip install --quiet fonttools brotli
./.venv-fonts/Scripts/python -c "import fontTools, brotli; print('ok', fontTools.version)"
```

- [ ] **Step 2: Derive the character set from the rendered page, not by hand**

Hand-listing characters is how `→`, `↓`, `—`, `·` and `č` get dropped. Extract from the live DOM:

```js
const chars = await page.evaluate(() => {
  const set = new Set();
  const walk = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT);
  let n; while ((n = walk.nextNode())) for (const ch of n.nodeValue) set.add(ch);
  // pseudo-element content and attribute-driven text are not in text nodes
  for (const el of document.querySelectorAll('*'))
    for (const pe of ['::before', '::after']) {
      const c = getComputedStyle(el, pe).content;
      if (c && c !== 'none') for (const ch of c.replace(/^"|"$/g, '')) set.add(ch);
    }
  return [...set].join('');
});
```

Run this with **every tab panel forced visible** so no project's copy is missed, at both viewports. Union the results, then add ASCII printable as a safety margin.

- [ ] **Step 3: Subset each font**

```bash
./.venv-fonts/Scripts/pyftsubset assets/fonts/NAME.woff2 \
  --output-file=assets/fonts/NAME.woff2 \
  --flavor=woff2 \
  --layout-features='kern,liga,calt' \
  --text-file=charset.txt
```

Keep `--layout-features` — Fraunces relies on ligatures and contextual alternates; dropping them visibly changes the display headline.

- [ ] **Step 4: Verify size and fidelity**

Report per-file before/after. Target total under 100 KB (from 357 KB).

Then a visual diff: screenshot the hero and each section heading before and after subsetting at 1440×900 and compare. Any changed glyph shape or advance width means a feature or character was lost — restore it rather than accepting the smaller file.

Explicitly confirm these render: `č ć ž Č Ć` (nav, headings), `→ ↓` (buttons), `—` (body copy), `·` (badge separators).

- [ ] **Step 5: Commit**

```bash
git add assets/fonts
git commit -m "Subset fonts to the glyphs this page renders"
```

---

### Task 7: Re-tune the boot-splash hold

**Files:**
- Modify: `index.html` (the `setTimeout(release, 1200)` cap and the `#boot-splash` CSS `animation` delay)

**Interfaces:**
- Consumes: the font timings from Task 6.

- [ ] **Step 1: Measure how long the hold now actually lasts**

Record `holdMs` (splash insertion → `boot-done`) at both profiles. With preloaded, subsetted fonts this should fall well under the current 1200 ms cap.

- [ ] **Step 2: Lower the caps to fit the measured reality**

Set the JS cap to roughly 2× the measured worst-case hold, and the CSS auto-dismiss (`animation: boot-out .35s ease-out <delay> forwards`) a little above the JS cap so JS still wins normally and CSS remains the backstop.

Both numbers must stay above the measured worst case — too tight and the splash clears before the fonts land, reintroducing the reflow this whole mechanism exists to prevent.

- [ ] **Step 3: Re-verify the invariants**

- No reflow: geometry at splash-clear equals settled geometry, both profiles.
- Screencast still shows only splash → finished page.
- Script-failure path: with `init()` forced to throw, the splash still clears via CSS and all content is visible.
- `prefers-reduced-motion`: everything visible, no stagger.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Retune the boot hold to the measured font timings"
```

---

### Task 8: Rewrite the CLAUDE.md architecture section

**Files:**
- Modify: `CLAUDE.md`

- [ ] **Step 1: Delete what is now false**

The entire "Architecture: index.html is a bundle, not hand-editable HTML" section — the manifest/template description, the extract/rebuild editing workflow, the `</` → `<\/` escaping rule, and the warning about locating the template line. All of it describes a format that no longer exists.

- [ ] **Step 2: Write what is now true**

`index.html` is plain, directly editable HTML with an inline `<style>` and one inline `<script>`. Assets live in `assets/fonts/` and `assets/img/`. Note that fonts are **subsetted to this page's glyphs** — adding new copy with unusual characters (a new language, a new symbol) requires re-running the subsetting step, or those characters will silently fall back.

- [ ] **Step 3: Keep what still applies**

The runtime gotchas survive and must not be deleted: the readyState guard, never hiding content behind JS-dependent CSS, the pure-CSS card hover, the above/below-fold reveal split, and `#boot-splash`. Drop only the clause about the favicon needing to be in the template head — there is no document swap any more.

- [ ] **Step 4: Commit**

```bash
git add CLAUDE.md
git commit -m "Rewrite the architecture docs: the bundle is gone"
```

---

### Task 9: Merge and verify on the live site

**Files:** none.

- [ ] **Step 1: Final full verification on the branch**

Complete interaction suite, both viewports, both failure paths, plus the before/after table filled in against the Global Constraints baseline.

- [ ] **Step 2: Check for untracked assets — the trap this repo has hit before**

```bash
git status --untracked-files=all
```

Expected: clean. A single untracked woff2 or webp means the live site 404s that asset while looking perfect locally.

- [ ] **Step 3: Merge and push**

```bash
git checkout main
git merge --no-ff unbundle-assets
git push origin main
```

- [ ] **Step 4: Wait for the Pages build to actually finish**

```bash
gh api repos/mradovcic84/mradovcic84.github.io/pages/builds \
  --jq '.[0] | "\(.status)|\(.commit[0:7])|\(.error.message)"'
```

Poll until `built` on the merge commit with a null error. The CDN caches for 600 s, so a stale response afterwards is not proof of failure — use a cache-busting query string.

- [ ] **Step 5: Curl every asset URL on the live site**

Not a spot check — all 27, or however many survive Task 4:

```bash
for f in $(grep -o 'assets/[a-z]*/[a-z0-9.-]*' index.html | sort -u); do
  code=$(curl -s -o /dev/null -w '%{http_code}' "https://mradovcic84.github.io/$f")
  type=$(curl -s -o /dev/null -w '%{content_type}' "https://mradovcic84.github.io/$f")
  echo "$code  $type  $f"
done
```

Every line must be `200` with `font/woff2` or `image/webp`. Anything else means an asset never reached the deploy.

- [ ] **Step 6: Run the harness against the live URL**

Same suite, against `https://mradovcic84.github.io/`, both viewports. Report the final before/after table.

---

## Rollback

Every task is its own commit and `main` is untouched until Task 9. If the live site is wrong after deploy, `git revert` the merge commit and push — Pages redeploys the previous build within a couple of minutes.
