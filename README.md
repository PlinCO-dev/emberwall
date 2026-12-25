# Emberwall

A turn-based match-3 tower defense game in a single file.

## Play
Download `index.html` and open it in a modern browser.

- Swap a tile one space up, down, left or right. Line up 3 to build or upgrade.
- When your swaps run out, the dragons attack.
- Matching 4 or more, or setting off chain reactions, earns bonus swaps.
- Every 7th day the Mother Dragon arrives.
- Play is endless. A leaderboard on your device keeps your best runs.
- Press `?` in the game for the full rules.

## Skins
Press `Skins` in the game to change the look. The rules stay the same, and your choice is remembered on your device.

- **Winterfest**: snow, jingle bells, bauble bombs, dragons in Santa hats and carols for music. Sound is on by default that week. On by default from December 25 to 31, 2026, and you can pick another; your usual skin then returns. The dates are in `HOLIDAY` in `index.html`.
- **Classic**: the original castle.
- **Sugarspire**: gingerbread walls, wafer logs, liquorice bombs and frosted dragons.
- **Gravewatch**: crypts, coffins, pumpkin bombs and skeletal dragons.
- **Neon Circuit**: alloy, plasma cores, force fields and mechanical dragons.

Every skin has its own version of all three maps. The art is modelled and painted in code, in `LOOKS` in `index.html`.
To load your own pictures and sounds, turn on `Use my own art & sound` in the same menu.

## Third-party material
- [three.js](https://github.com/mrdoob/three.js) r149, MIT License (embedded in `index.html`).
- CC0 public-domain audio from:
  - [Battleship-local-server](https://github.com/PSGames2188/Battleship-local-server) (`public/sounds/CREDITS.md`)
  - [cc0-game-sfx](https://github.com/mascari4615/cc0-game-sfx)
  - [free-sfx-library](https://github.com/Robj1925/free-sfx-library) (`sounds/lavender-cc0-sounds`: creature recordings)
