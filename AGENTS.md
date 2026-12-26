# Marvel Survival — handoff for Claude Code (and any AI collaborator)

Owner: Forest (GitHub: Foresthagg). This game is designed by Forest and built iteratively with Muse (their personal AI assistant, "Wiccan"). You are being brought in to help work on it. Forest directs; ask before big design changes.

## What this is
A Marvel-themed Magic Survival-style roguelike. 12 starting heroes (OG 6 Avengers + Wanda, Vision, Spider-Man, Black Panther, Doctor Strange, Johnny Storm), all available, no unlocks yet. Each starts with a signature skill and own skill pool; level-ups offer 1 of 3 skills from ALL heroes; own-hero skills deal +25%. 18 skill fusions. Skip refunds half the level XP; Combinations list shows fusion status. Choosing a skill or opening a chest fires a burst clearing nearby enemies.
- Virtual joystick (touch/mouse) + WASD/arrows; attacks automatic. XP gems big/bright/outlined/glowing (playtesters couldn't see small ones). Horseshoe magnet vacuums all gems.
- Movie-arc stages: mini-boss (lieutenant) 2:30, big boss 5:00, mini-boss 7:30, big boss 10:00. Normal: random lieutenant → their villain → a lieutenant from another arc → Thanos (win). Endless cycles 8 arcs (Loki, Hydra, Ultron, Hela, Kree, Kang, Doom, Thanos), harder each cycle. Ultron arc: enemies visibly build up from nanobot mites to fully-built sentries by tier.
- Bosses pause run timer/spawning; on death remaining enemies die, chest + magnet + heart drop, timer paused until chest/magnet picked up.
- Shops before big bosses pause the fight; artifacts in families with set bonuses (all 6 Infinity Stones = Infinity Gauntlet), rarity common 70 / uncommon 140 / rare 240 / epic 400. Per-map currency paid by XP gems.
- 8 themed maps (Westview, Asgard, Wakanda, NYC, Sanctum, Sakaar, Titan, Quantum Realm), random each run, endless scrolling ground art, no decor collision.
- Home: Play / Heroes / Items. Records in localStorage in this static version.

## Code layout
`index.html` is a single self-contained unminified file (~24,800 lines): header comment explains layout; labelled source sections (api, data, styles, art, maps, App, main) after the bundled React library section — edit the game sections, leave React alone. No build step, no external API calls (Google Fonts with fallback only). The Muse version has a permanent Dev Window (5 visual styles, performance modes, swarm stress test) — this GitHub version must NOT include dev tools; default Hexmoor style + Auto performance locked silently.

## Performance rules (hard-won, do not regress)
Forest playtests on a phone; lag is the #1 enemy. Simulated fps is not proof — Forest's device verdict decides.
- Map: world-anchored 512px cached chunks with prefetch; scrolling = pure blits. NEVER repaint the whole ground tile periodically (main movement-lag bug).
- Heroes/elites/bosses/enemies: baked cached sprites, not live vector drawing per frame.
- Enemy cap ~180 active with overflow merging (HP/XP/damage grow).
- Quality governor steps down fast on sustained slowness, ignores isolated hitches; decorative FX cut hard below explicit High.
- Input same-frame, no React state in input path, no tap delay/zoom/scroll interference.

## Engine notes (Claude pass, Dec 2026) — do not regress
- Enemy sprites: one atlas canvas per look (`enemyAtlas`), with 6 walk phases, facing, hit flash, shadow and faction outline baked in. Keys must not depend on quality or crowd size, or art re-bakes mid-fight. `warmEnemyArt` bakes upcoming looks early.
- Bosses must go through the baked `drawBossFigure`; `drawBossFigureDirect` uses `ctx.filter` and is far too slow per frame.
- Map chunks paint in four 256px quarters. `prefetchMapChunk` paints one quarter per frame ahead of movement. The cache limit scales with the number of visible chunks; a fixed limit made large screens repaint constantly.
- Chunk edges snap to device pixels to avoid hairline seams.
- XP gems are blits from `gemSheet`. The vignette and ink frame are CSS (`.arena-frame`), not a canvas blit.
- Enemies draw in depth order. Bosses, shops and boss rewards get edge pointers when off screen.
- The quality governor waits longer before raising quality again if the last raise failed.
- Normal mode: only the 10:00 finale spawns the final boss (the 4th regular timer used to spawn it a second time).
- `index.html` uses precompiled Tailwind: new utility classes do nothing unless their CSS is added; use inline styles.
- Balance numbers were not changed.

## Hexmoor look (Dec 2026)
- Forest asked for the art style of their Hexmoor game: flat shapes, no ink outlines, one shaded side, cream eyes, dark ground, Alegreya Sans + Grenze Gotisch type. It is the `hexmoor` entry in `VISUAL_STYLES`; setting `DEFAULT_STYLE` to `hybrid` brings back the comic figures and maps, but the menu CSS and card markup were changed for Hexmoor. The full old game is `previous/index-comic-look.html` in Forest's project folder, not in this repository.
- `hexart` section: `HEX_CAST` (hero and boss colours), `HEX_HEADS`, `HEX_GEAR`, `HEX_FOES`. All figures go through the same baked caches as before. `hexmap` section: `HEX_LAND` palettes and `HEX_PROPS`.
- Wanda is drawn by her own `hexWanda` (Forest's favourite hero), not the shared `hexFigure`.
- Menu colours are the `.vstyle-hexmoor` overrides in the second style block. Blackletter is unreadable in capitals: pass shouted text through `softCaps`.

## Rules taken from Forest's Hexmoor notes (Dec 2026)
- Elites drop skill chests (`pk.skill`, teal bands); only bosses drop artifact chests (gold bands). A skill chest ends with the same burst as a level-up; a boss chest does not.
- Fusions need both skills at max level (`FUSE_LVL`), use both up, and hit 20% harder (`FUSION_POWER`). Ingredients can be picked again. `FUSION_LEAN` was raised to make up for the extra level.
- Pause shows stats, skills, combos and artifact effects; the full combo list is its own screen.
- Awaiting Forest's playtest: fewer artifacts per run, fusion strength.

## Ultimates
- One per hero, in `ULTIMATES` just above `updateGame`; charge and damage knobs (`ULT_*`, `ultHit`) sit beside it. Fires by button, Space or E.
- `g.ultFx` holds the running ultimate: `updateUltimate` steps it, `drawUltimate` draws its shapes. No sprites or filters.
- The button fires on pointerdown so a second finger works while the first steers.
- Names, damage and charge time are first guesses awaiting Forest's playtest.

## Sound
- `src/game/sound.ts` section: all effects are synthesized (`bakeSfx`), baked to buffers after the first tap, played with `playSfx(name, rate)`. No audio files.
- Volume, spacing and ducking knobs are in `SFX`; at most 8 sounds at once, 4 of them hits. Hits get quieter in busy fights.
- Mute is saved in localStorage as `marvel-survival:muted`. `SoundButton` is on the home screen, in the run and on the pause screen.

## Fusions
- `fusionLean` boosts level-up odds for skills whose fusion partner is owned; tune it with `FUSION_LEAN`. All ready fusions are offered together (up to 3).

## Normal mode villains
- `pickNormalArcs` draws each run's villains into `g.normalArcs`; the opening arc never repeats back to back (until the page reloads).
- `NORMAL_SLOTS` keeps each boss slot's HP and damage at the original Hawkeye / Loki / Ebony Maw numbers, whoever is drawn. Speed and abilities stay the boss's own.
- Before 5:00, troops are capped at Loki's army's HP and damage, and Ultron's swarm at 1.4x (1.9x in Endless), to keep the softened early game.

## Workflow
- Work on a branch, open a PR, describe changes + verification. Muse reviews and ports approved changes into the playable Muse version; Forest tests there before anything goes live. Forest's rule: updates push to GitHub only when Forest explicitly says (this setup push was explicitly requested).
- Update this file with durable learnings.
- Balance ground truth: Forest + Danny (brother, playtester). Early game softened after Danny couldn't use the 4:30 shop / lacked damage; blends back by 10:00. Don't re-harden early game without asking.

## Known open items
- Real-device lag verdict after map-chunk fix: pending Forest's test.
- Campaign mode designed in notes only (unlocks, meta-currency, skill/hero upgrades; eventually replaces current mode) — do not build until Forest asks.
- Dev Window style favourite: Forest hasn't picked yet.
