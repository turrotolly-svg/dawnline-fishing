# Self-check results — Dawnline

All checks below were run locally against the shipped files
(Node v24.22.1; game code itself only needs a desktop browser, and
`main.ts` targets Node 22+).

## 1. Syntax

Extracted both inline `<script>` blocks from `game/index.html` and ran
`node --check` on each: **OK, no syntax errors.**

## 2. No network

Grepped `game/index.html` for `http://`, `https://`, `fetch(`,
`XMLHttpRequest`, `WebSocket`, `<link`, `<img`, `localStorage`:
**zero matches.** The game is a single self-contained file
(52.6 KiB: HTML + CSS + JS, canvas-drawn scene/fish, WebAudio-synthesized
sound) and plays fully offline.

## 3. Headless logic tests (22/22 passed)

Loaded the pure-helper script in a Node `vm` and tested the exposed
helpers (`window.__DAWNLINE__`):

- 8 species, rarities ★1–★5 all present; every species has zone weights,
  description, palette and pattern.
- Zone boundaries (shallows/reedbed/deep), escalating quotas
  (80/150/230), lantern day-length, upgrade costs.
- 4,000 rolled fish per zone: weights always inside the species range,
  values always ≥ 3; each zone yields ≥ 4 species (deep yields all 8).
- Dawn Lure measurably boosts rare (★3+) odds in the deep channel
  (1,810 → 2,513 of 4,000 at lure level 3).
- Fight simulation through the pure `reelStep`: a sensible
  hold/release policy (ease off during bursts and above 78 tension)
  lands **all 8 species**, including the Old Lantern Catfish (~25 s);
  always-holding snaps the line on the catfish; never holding lets a
  pike run free. Balance verified, not guessed.

## 4. Real-browser playthrough (headless Chromium via Playwright)

An automated player opened the how-to panel, started a run
(seed `dawn-42`), and played 6 full cast → wait → bite → hook → reel
cycles with keyboard input at 1280×720:

- **6 casts, 6 fish landed** (Mist Trout ×3, Sun Perch ×2, Dawn Minnow),
  186 coins vs the 80-coin day-1 quota, dex updated to 3/8.
- Dex panel opens/closes; `?shot=bite|shop|dex` poses render.
- **Zero page errors** across the whole session.

## 5. Layout & screenshots

- 1600×900: screenshots in `screenshots/` (title, waiting, reeling,
  catch), real renders of the shipped game from `?shot=…&seed=dawn-42`
  poses, palette-quantized to 130–168 KiB each (cap 512 KiB).
- 1280×720: `scrollWidth/scrollHeight` equal the viewport (no scrolling).

## 6. `node main.ts`

Verifies layout, screenshot count (4) and caps, no external references,
no web storage, content counts (8 species, 4 upgrade tracks, 52.6 KiB
single file), copies `game/` + `screenshots/` to `out/` with 0644/0755
modes, and writes `out/dossier.json` via the verbatim official kit
`vendor/makefun-game.ts` (`buildDossier`, sha256
`dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129`,
verified after copy): **all checks passed, exit code 0.**
