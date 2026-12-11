# Shattered-Pixel-Dungeon-Labs
A fan made mod for Shattered Pixel Dungeon. The game itself is not made by me! All credit for it goes to its original maker.

> **Shattered Pixel Dungeon is made by [Evan Debenham](https://github.com/00-evan) (Shattered Pixel),
> based on Pixel Dungeon by Watabou.** SPD Labs is an unofficial fan mod. It is not made, endorsed or
> supported by Shattered Pixel. See [Credits](#credits).

**SPD Labs** is an experimental mod menu for **Shattered Pixel Dungeon 4.0.2** on Android. It adds a red
**LABS** button to the game that opens a sandbox window: give yourself any item, spawn any enemy, trap,
plant or object where you tap, rebuild the floor you're on in any layout, travel to any floor, and turn
on cheats and overlays. The window is built from the game's own interface (its window frame, tabs,
buttons, pixel font and sprites), so it looks like part of the game.

![Spawning a 3x3 grid of rats](screenshots/grid-markers.png)

## Install

1. Install **Shattered Pixel Dungeon** (Play Store, or the
   [official releases](https://github.com/00-evan/shattered-pixel-dungeon/releases)).
2. Download `SPD-Labs.apk` from the [latest release](../../releases/latest) and install it (allow installs
   from unknown sources when Android asks). Needs Android 11 or newer.
3. Open **SPD Labs**. It starts your installed Shattered Pixel Dungeon with the LABS button on top, like
   the Canvas mod loader does for Sky.

In this mode, saves are kept apart from the official app's, so your normal progress is never touched.
Every hero is unlocked from the start. To pick a different game APK or read the setup notes,
long-press the SPD Labs icon and choose **Settings**.

**Rooted phones (LSPosed) or LSPatch:** SPD Labs is also an Xposed module. Turn it on in LSPosed with
Shattered Pixel Dungeon in its scope (then force-stop the game), and the LABS button appears inside the
official app, on its normal saves. With LSPatch, patch the game with SPD Labs as a module. The patched
app is signed differently, so the original has to be uninstalled first, which deletes its saves.

## What it does

Tap **LABS** to open or close the window. It has five tabs.

### Items

Every item in the game's own item catalog (the journal's), in the same groups. Choose an upgrade level
and an amount, then tap an item to put it in your backpack.

- Potions, scrolls, stones and rings show the game's small symbol for what they really are, so you
  know which is which before adding them.
- **Tap to see what it is first** shows an item's real name and description, without identifying it
  for the rest of your run.
- The upgrade level applies to trinkets (up to +3) and artifacts (up to +10) too.
- Keys go to your key display and open locks on the floor you're on.

| Potions, marked | Look before adding |
| --- | --- |
| ![Items tab with potion symbols](screenshots/items-potions.png) | ![An item's real name and description](screenshots/item-info.png) |

### Spawn

Everything in the game's own bestiary: regional enemies, bosses and their summons, universal enemies
(mimics, statues, wraiths...), rare and quest enemies, NPCs, allies, every trap and every plant. Then
objects: skeletons, gravestones, remains, chests, locked and crystal chests (with their keys),
statues, barricades, bookshelves, grass and embers.

Tap one, then tap a tile in the dungeon to place it there. Turn on **Spawn in a grid** to place many at
once: set a width and height, tap where the grid goes (tap again to move it), and press **Confirm
spawn** in the bottom-right corner. Green tiles get a spawn. Red tiles are blocked (walls, your hero,
creatures, items, traps, plants) and are skipped.

| Spawn tab | Grid options |
| --- | --- |
| ![Spawn tab](screenshots/spawn.png) | ![Grid width and height](screenshots/spawn-grid-options.png) |
| **Placing the grid** | **After Confirm spawn** |
| ![Green and red tile markers](screenshots/grid-markers.png) | ![Rats spawned around the hero](screenshots/grid-spawned.png) |

Bosses (Tengu, DM-300 and its pylons, the Dwarf King) only work on their own boss floor, so Labs asks you
to rebuild the floor as that boss layout first.

### Levels

- **Type** and **Shape:** pick a floor type (Normal, Overgrown, Waterlogged, Chasms, Dark, Large,
  Dangerous, Hidden) and a map shape (Loop or Figure eight) for the next rebuild.
- **Rebuild this floor as:** every level layout, by region, including the boss floors (marked with a
  skull). Each rebuild makes a new map.
- **Go to floor:** tap a number from 1 to 26 to travel there.

![Levels tab](screenshots/levels.png)

### Cheats

**No damage** and **Infinite health** toggles. Add levels, strength, gold or alchemy energy. Heal, fill
hunger, identify everything you carry, and upgrade the trinkets and artifacts you have.

![Cheats tab](screenshots/cheats.png)

### View

**Enemy hitboxes** put a red box on every enemy in sight (allies get a green one). The **Info overlay**
shows your floor, health, gold, hidden traps and the health of enemies in sight. You can also reveal
the whole map, reveal hidden traps and remove all enemies.

| View tab | Hitboxes and info overlay |
| --- | --- |
| ![View tab](screenshots/view.png) | ![Red hitboxes and the info overlay](screenshots/hitboxes.png) |

*Screenshots are from a desktop test build of the same Labs window, in landscape. On a phone the
window fits the screen in portrait.*

## Things to know

- Labs is experimental. Odd combinations (a boss layout on a normal floor, a boss placed on floor 1)
  can behave strangely. Going to another floor puts things right.
- Labs only changes the game while your hero is waiting for you to act, like the game's own buttons do.
  If you tap something mid-turn, wait for your turn and tap it again.
- SPD Labs is written for Shattered Pixel Dungeon 4.0.2. A later version of the game may stop the window
  from opening.
- If the game crashes in launcher mode, SPD Labs shows what went wrong the next time you open it.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Credits

- **SPD Labs** by **[books4jy-art](https://github.com/books4jy-art)** (Sora), with help from Claude Code:
  the Labs mod menu, launcher and module. Contributions are welcome: open an issue or a pull request.
- **Shattered Pixel Dungeon** by **Evan Debenham** ([Shattered Pixel](https://shatteredpixel.com)): the
  game, its design, art, music and code, which SPD Labs runs inside and builds on. Original project:
  [00-evan/shattered-pixel-dungeon](https://github.com/00-evan/shattered-pixel-dungeon). Please support
  the official game.
- **Pixel Dungeon** by **Watabou**: the original game Shattered Pixel Dungeon is based on.
- **libGDX**: the game engine Shattered Pixel Dungeon uses.
- **Canvas / Sky Modloader**: the idea for launcher mode.

## License

Shattered Pixel Dungeon is free software under the GNU General Public License v3.0. SPD Labs is built
on it and is shared under the same license, included in [LICENSE.txt](LICENSE.txt). The source code of
SPD Labs is in [books4jy-art/SPD-God-Mode](https://github.com/books4jy-art/SPD-God-Mode).

SPD Labs is a fan project with no connection to Shattered Pixel. Use it at your own risk.
