# 🎣 Dawnline — First Light Fishing

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/turrotolly-svg/dawnline-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/turrotolly-svg/dawnline-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

Three dawns on a misty mountain lake. Cast into the **shallows**, the
**reedbed** or the **deep channel**, read the bobber, strike on the bite —
then play the fish in without snapping your line. Meet each day's coin
quota before dusk, upgrade your tackle at night, and fill the collection
log: **8 species**, from the Dawn Minnow to the legendary Old Lantern
Catfish.

An original game — original theme, species, art (hand-drawn canvas scene
and fish) and synthesized sound effects. No commercial game assets,
names or art.

## How to play

Open `game/index.html` in any desktop browser. That's it — **fully
offline, no network requests, no build step, no dependencies.**

- **Aim:** move the mouse (or `←`/`→`) to place the golden landing ring.
  Shallows = small, fast fish · Reedbed = balanced · Deep Channel = rare
  giants that fight hard.
- **Cast:** hold `Space` / mouse to charge the power meter, release to
  cast. Land on the ring for a **Perfect Cast** (fish bite sooner, +5).
- **Wait:** watch the bobber. Little dips are nibbles — striking early
  scares the fish off. When the **❗** pops, press `Space` / click inside
  the bite window; faster reactions earn a **Perfect Hook** (+10).
- **Reel:** hold to wind in, release to ease off. Keep line tension out
  of the red or it snaps; go too slack and the fish runs for the deep.
  Fish telegraph a struggle (⚠) before bursting — **let go** when they
  shake. Tire the fish out and it comes in easier.
- **Win / lose:** earn the day's quota (80 → 150 → 230 coins) before the
  sun sets. Clear all **3 days** to win; miss a quota and the run ends.
  Either way you get a settlement screen (score, fish, dex, best combo,
  heaviest fish) and can fish again immediately.
- **Between days:** spend coins in the dusk shop — Carbon Rod, Braided
  Line, Dawn Lure, Storm Lantern, each with 3 levels.
- **Collection:** the dex (`D`) logs every species with catch count and
  best weight; uncaught species show as silhouettes with their haunts.
- **Seeds:** every lake is seeded (shown on the title screen). Enter a
  seed to replay the exact same water.

### Controls (keyboard + mouse)

| Input | Action |
|---|---|
| Mouse move / `←` `→` | Aim the landing ring |
| Hold + release `Space` / mouse | Charge and cast |
| `Space` / click on ❗ | Strike / hook |
| Hold / release `Space` / mouse | Reel in / ease off |
| `D` | Collection log (dex) |
| `H` | How-to-play panel |
| `M` | Toggle synthesized sound |
| `R` | Restart run |
| `Esc` | Close panel |

## Content

- **8 original fish species** (★1–★5 rarity), each with its own weight
  range, coin value, strength, stamina, zone table, palette, pattern and
  flavour text: Dawn Minnow, Sun Perch, Mist Trout, Copper Carp, Reed
  Pike, Moon Eel, Golden Koi, Old Lantern Catfish.
- Full **cast → wait → nibble → bite → hook → reel** loop with timing
  windows, perfect-cast/hook bonuses, combo streaks, line-tension and
  fish-stamina/struggle simulation (calm → telegraph → burst).
- **3-day quota run** with a living dawn-to-dusk sky, animated lake
  (sun glitter, mist, ripples, splashes, birds, reeds, a glowing dock
  lantern), between-day **shop with 4 upgrade tracks × 3 levels**, dex,
  settlement screen, WebAudio-synthesized SFX (no audio files).
- Layout fits **1280×720 and 1600×900** without scrolling.

## Project structure

```
.
├── game/
│   └── index.html        # the whole game: HTML + CSS + JS, single file
├── screenshots/          # real rendered screenshots (see below)
│   ├── 01-title.png      # title over the dawn lake
│   ├── 02-waiting.png    # bobber out in the reedbed
│   ├── 03-reeling.png    # tension meter mid-fight
│   └── 04-catch.png      # a Golden Koi catch card
├── vendor/
│   └── makefun-game.ts   # official make.fun game kit, copied verbatim
├── main.ts               # Node 22+ entry: layout/content checks, copies game/ → out/
├── README.md
├── TESTING.md            # self-check results and how to reproduce them
└── LICENSE               # MIT
```

## Build / verify (Node 22+)

```bash
node main.ts        # checks layout + no-network + content counts, copies game/ to out/, writes dossier.json
```

Then open `out/index.html` (or `game/index.html` directly) in a browser.
Node 22.6+ strips TypeScript types natively; on older 22.x use
`node --experimental-strip-types main.ts`. Zero npm dependencies.

## Screenshots

The four PNGs in `screenshots/` are **real renders of the shipped game**
(headless Chromium, 1600×900), taken from deterministic in-game poses
that are still fully playable. Reproduce any of them by opening:

- `game/index.html?seed=dawn-42` (title)
- `game/index.html?shot=cast&seed=dawn-42`
- `game/index.html?shot=reel&seed=dawn-42`
- `game/index.html?shot=catch&seed=dawn-42`

(also `?shot=bite`, `?shot=shop`, `?shot=dex`)

## Submission checklist (what still needs doing at submit time)

- [x] `vendor/makefun-game.ts` — official make.fun game kit copied
      verbatim (sha256 `dc671875…6129`); `node main.ts` writes
      `dossier.json` via its `buildDossier`.
- [ ] Publish as a **public GitHub repository** (proposed name
      `dawnline-fishing` — not yet created; must be created after the
      bounty opened) with `main.ts` at the root, `game/` and
      `screenshots/` included.
- [ ] Attach the **agent conversation transcript** and sign with the
      payout wallet, per platform rules.
