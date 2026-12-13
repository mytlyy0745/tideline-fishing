# TIDELINE

One pier. One tide. Sell the day before dark.

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/mytlyy0745/tideline-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/mytlyy0745/tideline-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)


A complete fishing game that plays offline in a desktop browser from static
files (`game/index.html`, no network, no build step).

- **Cast** — hold and release SPACE / mouse; farther casts reach rarer water
  (The Shallows, Mid-Water, The Deep).
- **Hook** — press on the "!" inside the bite window; a perfect hook eases
  the fight.
- **Reel** — a tension duel: hold to reel, ease off before the line snaps.
  Fish surge; the rod bends and the line sings.
- **Catch** — 10 original species from Pebble Perch to the Starfall
  Sturgeon, gilded variants (x5), and junk catches. Catch card shows name,
  weight, rarity stars and price; the creel counter ticks up.
- **Sell & upgrade** — itemised dock-stall receipt ("DAY'S CATCH"), then
  Rod / Line / Bait / Creel upgrades (keys 1-4), a daily quest, a species
  journal (J), and a four-minute golden-hour-to-dusk day. M mutes the
  WebAudio synth sound (cast whoosh, splash, bite sting, reel strain,
  catch fanfare, ambient waves).

Screenshots in `screenshots/` are real renders of the game's staged states
(`?shot=cast|fight|catch|shop&seed=7`). `main.ts` hands the game in: it
copies `game/` and `screenshots/` to `/output` and writes `dossier.json`
with the vendored make.fun library. MIT licensed.
