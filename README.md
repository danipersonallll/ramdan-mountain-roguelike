# When the Mountain Calls — The ASCII Roguelike

[![make.fun · u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)
[![rank](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/danipersonallll/ramdan-mountain-roguelike/rank.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)
[![reward](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/danipersonallll/ramdan-mountain-roguelike/reward.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)

Entry for the bounty at https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890

An original, self-contained ASCII roguelike in a single HTML file.
No build step, no network requests, no external fonts, libraries, or
assets — open `game/index.html` in a desktop browser and climb.

## The game

One adventurer (`@`) crosses a **seeded mountain pass of nine connected
regions**, one keyboard turn at a time:

1. Trailhead Pines · 2. Scree Steps · 3. Rope-Bridge Gorge ·
4. The Icefall · 5. Dark Couloir · 6. Wind Shelf · 7. Flooded Tarn ·
8. Beast Hollow · 9. Summit Shrine

Each seed sets **exactly one quest** — recover the Sun Relic (`&`), break
the curse-stone (`*`), or drive out the Great Beast (`B`) — waiting in
Region 8 or 9. A **true clue** on the expedition panel names the quest,
the region, and the way. The panel always shows the seed, your region
(1–9), the quest, the clue, and the gear you carry.

**Gear gates the danger.** The rope coil (`o`, Region 2) crosses the
chasm (`=`) and the floodwater (`≈`); crampons (`x`, Region 3) bite the
sheet ice (`~`); the torch (`!`, Region 5) lights the dark gullies (`:`).
Without the right gear the hazard stops you cold — and the game tells you
what you are missing and where it lies.

**The pass changes behind you.** Settle the quest and the return journey
begins through a different mountain: avalanches bury trails in rubble
(`X`), meltwater floods the path (`≈`, wading costs health), and new
beasts move into regions you already cleared. Win by completing the
quest **and returning home** to `H` in Region 1. Death ends the run.
Both endings report the outcome: seed, turns, beasts felled, gear, health.

## Ordinary encounters are tactical choices

When a beast closes in, the encounter panel lays out four real options,
each with a different price:

1. **Strike** — 4–7 damage, but it mauls back.
2. **Use your gear** — torch flare blinds every beast within 2 tiles,
   crampon kick damages and knocks back, rope snare roots for 3 turns.
3. **Throw bait** (`%`) — the beast feeds for 3 turns while you slip past.
4. **Retreat dash** — break 3 tiles away, burning a ration (`;`).

Cave rats, ridge wolves, snow lynxes, and pass wraiths hunt you across
the regions, scaling as you climb.

## How to play

- **Move / bump-attack:** Arrow keys, `WASD`, or `HJKL` (`Y U B N` diagonal).
- **Encounter choices:** `1` strike · `2` gear tactic · `3` throw bait ·
  `4` retreat dash.
- **Potion:** `P` (+12 HP) · **Wait:** `.` or Space.
- **New seed:** `R` · **Retry same seed after a run:** Enter.
- A seed can be shared in the URL: `game/index.html?seed=1234`
  (seed 1234: recover the Sun Relic from Region 9).
- Screenshot states for the entry sheet: `?seed=1234&shot=start|encounter|return|end`
  set up those exact scenes through the game's own code.

## Credits

Original ASCII art and code, drawn in text — no external assets, fonts,
or libraries. The credits line is also shown on screen in the game panel.

## Files

- `game/index.html` — the complete game (HTML/CSS/JS, single file).
- `screenshots/` — cover, encounter, changed-pass return, and run end.
- `main.ts` + `vendor/makefun-game.ts` — the kit's entry program
  (unmodified); it copies `game/` and `screenshots/` out and generates
  `dossier.json`.
- `LICENSE` — MIT, from the kit starter.
