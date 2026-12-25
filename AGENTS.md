# Marvel Survival — handoff for Claude Code (and any AI collaborator)

Owner: Forest (GitHub: Foresthagg). This game is designed by Forest and built iteratively with Muse (their personal AI assistant, "Wiccan"). You are being brought in to help work on it. Forest directs; ask before big design changes.

## What this is
A Marvel-themed Magic Survival-style roguelike. 12 starting heroes (OG 6 Avengers + Wanda, Vision, Spider-Man, Black Panther, Doctor Strange, Johnny Storm), all available, no unlocks yet. Each starts with a signature skill and own skill pool; level-ups offer 1 of 3 skills from ALL heroes; own-hero skills deal +25%. 16 skill fusions. Skip refunds half the level XP; Combinations list shows fusion status. Choosing a skill or opening a chest fires a burst clearing nearby enemies.
- Virtual joystick (touch/mouse) + WASD/arrows; attacks automatic. XP gems big/bright/outlined/glowing (playtesters couldn't see small ones). Horseshoe magnet vacuums all gems.
- Movie-arc stages: mini-boss (lieutenant) 2:30, big boss 5:00, mini-boss 7:30, big boss 10:00. Classic: Hawkeye → Loki → Ebony Maw → Thanos (win). Endless cycles 8 arcs (Loki, Hydra, Ultron, Hela, Kree, Kang, Doom, Thanos), harder each cycle. Ultron arc: enemies visibly build up from nanobot mites to fully-built sentries by tier.
- Bosses pause run timer/spawning; on death remaining enemies die, chest + magnet + heart drop, timer paused until chest/magnet picked up.
- Shops before big bosses pause the fight; artifacts in families with set bonuses (all 6 Infinity Stones = Infinity Gauntlet), rarity common 70 / uncommon 140 / rare 240 / epic 400. Per-map currency paid by XP gems.
- 8 themed maps (Westview, Asgard, Wakanda, NYC, Sanctum, Sakaar, Titan, Quantum Realm), random each run, endless scrolling ground art, no decor collision.
- Home: Play / Heroes / Items. Records in localStorage in this static version.

## Code layout
`index.html` is a single self-contained unminified file (~24,800 lines): header comment explains layout; labelled source sections (api, data, styles, art, maps, App, main) after the bundled React library section — edit the game sections, leave React alone. No build step, no external API calls (Google Fonts with fallback only). The Muse version has a permanent Dev Window (5 visual styles, performance modes, swarm stress test) — this GitHub version must NOT include dev tools; default '97 + Comic Ink style + Auto performance locked silently.

## Performance rules (hard-won, do not regress)
Forest playtests on a phone; lag is the #1 enemy. Simulated fps is not proof — Forest's device verdict decides.
- Map: world-anchored 512px cached chunks with prefetch; scrolling = pure blits. NEVER repaint the whole ground tile periodically (main movement-lag bug).
- Heroes/elites/bosses/enemies: baked cached sprites, not live vector drawing per frame.
- Enemy cap ~180 active with overflow merging (HP/XP/damage grow).
- Quality governor steps down fast on sustained slowness, ignores isolated hitches; decorative FX cut hard below explicit High.
- Input same-frame, no React state in input path, no tap delay/zoom/scroll interference.

## Workflow
- Work on a branch, open a PR, describe changes + verification. Muse reviews and ports approved changes into the playable Muse version; Forest tests there before anything goes live. Forest's rule: updates push to GitHub only when Forest explicitly says (this setup push was explicitly requested).
- Update this file with durable learnings.
- Balance ground truth: Forest + Danny (brother, playtester). Early game softened after Danny couldn't use the 4:30 shop / lacked damage; blends back by 10:00. Don't re-harden early game without asking.

## Known open items
- Real-device lag verdict after map-chunk fix: pending Forest's test.
- Campaign mode designed in notes only (unlocks, meta-currency, skill/hero upgrades; eventually replaces current mode) — do not build until Forest asks.
- Dev Window style favourite: Forest hasn't picked yet.
