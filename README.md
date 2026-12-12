# deckbuilder-v2-20261213

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/surya-palo/deckbuilder-v2-20261213/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/surya-palo/deckbuilder-v2-20261213/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Emberfall — Ashes of the Ninth Bell**: a complete offline roguelike deckbuilder in one static page. Climb a 13-floor branching map (combat, elites, shops, rests, events), draft from 30 original cards (attacks, skills, powers; poison, strength, block and shard engines), read enemy intents, spend 3 Energy a turn, collect relics and potions, and silence the Ninth Bell Warden. Deterministic seed (`?seed=`), keyboard play (1–9, Space), WebAudio synth sound, no network, no build step.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
# hand-in build (copies game/ + screenshots/, writes dossier.json):
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots: `screenshots/1-combat.jpg` (hand, energy, intents), `2-map.jpg`, `3-reward.jpg` (draft), `4-boss.jpg`. Showcase states: open `game/index.html#combat`, `#map`, `#reward` or `#boss`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=5zv4vr8w&utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
