# Changelog

SPD Labs, an unofficial fan mod for Shattered Pixel Dungeon 4.0.2 on Android.
Shattered Pixel Dungeon is made by **Evan Debenham** (Shattered Pixel), based on Pixel Dungeon by Watabou.
See the README for full credits.

---

## 2.8 (2026-12-10)

- **Artifact upgrades.** The Items tab's upgrade level now applies to artifacts, up to +10. Artifacts with
  fewer real levels (the Timekeeper's hourglass, the Sandals of nature) get the closest level.
- **Upgrade artifacts (+1)** in Cheats raises every artifact you have by one level.

## 2.7 (2026-12-10)

- **Trinket upgrades.** The upgrade level applies to trinkets, up to +3 (the most the game allows).
- **Upgrade trinkets (+1)** in Cheats raises the trinkets you carry by one level.

## 2.6 (2026-12-10)

- **Potions, scrolls, stones and rings are marked** with the game's symbol for what they really are.
- **Tap to see what it is first** shows an item's real name and description before you add it, without
  identifying it for your run.
- **Fix: keys.** Keys from the Items tab, and the keys of spawned locked and crystal chests, now go to your
  key display and open locks on the floor you're on. Before, they went to the backpack and did nothing.

## 2.5 (2026-12-09)

- **Spawn in a grid.** Set a width and height, place the grid, and press Confirm spawn. Tiles show green
  where something will spawn and red where they're blocked.
- **Fix: blank item icons.** Item pictures in the Items tab no longer turn black after changing floors.

## 2.4 (2026-12-09)

Fixes from a full test of every spawn, item and level layout:

- Statues (and armored statues and guardians) spawn with their weapons.
- Vault sentries and lasers spawn aimed and working.
- Removing or killing a boss on the DM-300 floor no longer crashes the game.
- The Greater elemental is refused outside the vault it guards, where it would crash the game.
- Rebuilding a floor can no longer leave you on a broken level: if a new map can't be made, the old one stays.

## 2.3 (2026-12-09)

- **Fix: mimics.** Spawned mimics no longer crash the game and can be damaged. They start disguised as a
  chest and show their real name in the Spawn tab.
- Wraiths and bees spawn with the right health for the floor.

## 2.2 (2026-12-09)

- The LABS button now closes the window when it's open.

## 2.1 (2026-12-09)

- **Spawn and Items use the game's own bestiary and item catalog,** so every enemy, boss, summon, trap,
  plant and item is listed once, in the game's groups.
- **Floor type and shape:** rebuild a floor as Overgrown, Waterlogged, Chasms, Dark, Large, Dangerous or
  Hidden, in a Loop or Figure eight shape. Each rebuild makes a new map.
- Each pick in the Spawn tab places one thing (instead of repeating).

## 2.0 (2026-12-08)

- **SPD Labs**, renamed from SPD God Mode, with the in-game Labs window: Items, Spawn, Levels, Cheats and
  View tabs, built from the game's own interface.

## 1.x (2026-12-08)

SPD God Mode: a mod menu for Shattered Pixel Dungeon, first as a launcher that runs the installed game
(like Canvas for Sky), then also as an Xposed module (LSPosed or LSPatch) that loads into the official app.
