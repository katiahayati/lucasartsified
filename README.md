# lucasartsified

Sierra adventures let you walk past the thing you will need three hours later, and say nothing.
These patches make the game stop you, with a message, at the last moment you can still go back
for it.

They are built by [lucasartsifier](https://github.com/katiahayati/lucasartsifier), which finds
those dead ends by analyzing the game's own scripts.

## The patches

| Game | Zip | For this edition | Files |
|---|---|---|---|
| Leisure Suit Larry 2 | `leisure-suit-larry-2.zip` | DOS, English, version 1.002.000 | 10 |
| King's Quest IV | `kings-quest-4.zip` | DOS, English, SCI version 1.006.004 (GOG) | 5 |
| King's Quest V | `kings-quest-5.zip` | DOS CD, English (GOG) | 19 |
| King's Quest VI | `kings-quest-6.zip` | DOS CD, English (GOG) | 38 |
| Laura Bow 2: The Dagger of Amon Ra | `laura-bow-2.zip` | DOS CD, English (GOG) | 12 |
| Gabriel Knight: Sins of the Fathers | `gabriel-knight-1.zip` | DOS CD, English (GOG) | 12 |

A patch fits one edition. On any other release of the same game it may break the game.

## Installing

1. Make a copy of your game folder, or at least of the files listed under "Replaces" below.
2. Extract the zip into the game folder and let it replace files when asked.
3. Start a new game.

Saved games from before the patch will not load: ScummVM refuses a save made with a different
main script. The same is true the other way round if you remove the patch.

### Replaces

Most files in a zip are new. These few overwrite files the game already has:

| Game | Files of the game's own that are overwritten |
|---|---|
| King's Quest V | `0.SCR`, `203.SCR` |
| King's Quest VI | `420.SCR`, `420.HEP` |
| Gabriel Knight | in `PATCHES`: `14`, `490`, `720` and `800`, each `.SCR` and `.HEP` |
| The other three | none |

On a Mac, merge the zip's `PATCHES` folder into the game's rather than replacing it.

## Removing

Delete the files the zip added and put back the ones it overwrote. Your store's verify or
repair should restore the overwritten ones; the added ones you delete by hand.

## Guard modes

Each patched game has a picker in its own settings:

- **Full** prevents every dangerous action.
- **Lite** prevents it once, then allows it with a warning.
- **Off** turns the guards off.

Where to find it: a menu-bar entry in Larry 2 and King's Quest IV; a control-panel button in
King's Quest V, King's Quest VI and Laura Bow 2; a "GUARDS" slot in Gabriel Knight's control
panel.

## Status

All six were play-tested with their patch. Two caveats:

- **King's Quest V** was played with a fan subtitle patch installed. The zip here is the same
  guards built for the game without it, and that combination has not been played. Do not use
  this zip on a copy that has the KQ5 CD Text Patch installed.
- **King's Quest VI** was played on a copy that lacked three of Sierra's own late fixes
  (rooms 425, 460 and 470). A store copy has them.

## What these are

Modified copies of the games' own script files. You need your own copy of each game. This is a
fan project, not affiliated with or endorsed by the games' rights holders.
