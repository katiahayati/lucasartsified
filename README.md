# Play Sierra games without getting stuck

Sierra games can be brutal. They can require an item long after you've become unable to obtain it,
which gets you stuck and makes you hunt for a suitable save game to restore from. You know, things
like the Golden Bridle being sneakily hidden in King's Quest 4 in a place you can't revisit once you
leave it; the Minotaur Lair in King's Quest 6 sealing behind you regardless of whether you have what you
need to escape; or King's Quest 5 letting you get kidnapped by bandits unless you manage to save a mouse in time.

The patches below work on top of your existing game files and prevent you from getting stuck. If leaving an 
area or using an object prematurely would strand you, the patched game displays an error message and blocks
you from taking the action. Check it out:

[![Demo: King's Quest IV, patched](https://img.youtube.com/vi/FvspDYQZj34/hqdefault.jpg)](https://youtu.be/FvspDYQZj34)

## YOU CAN STILL DIE

The patches don't prevent every death. If you can still avoid a death on the screen where it occurs, it's 
allowed to happen. So, you know, still Save Early, Save Often!

## Lite vs Full mode

Full guards will prevent you from doing anything that blocks you. Lite guards will warn once, then let you go ahead.
You can toggle back and forth between these modes, or turn off guards entirely. Find the toggles in the in-game menus.

## The patches

These patches were built off of [GOG](https://gog.com)'s version of the games.

| Game | Zip | For this edition | Files |
|---|---|---|---|
| Leisure Suit Larry 2 | `leisure-suit-larry-2.zip` | DOS, English, version 1.002.000 | 10 |
| King's Quest IV | `kings-quest-4.zip` | DOS, English, SCI version 1.006.004 (GOG) | 5 |
| King's Quest V | `kings-quest-5.zip` | DOS CD, English (GOG) | 19 |
| King's Quest VI | `kings-quest-6.zip` | DOS CD, English (GOG) | 38 |
| Laura Bow 2: The Dagger of Amon Ra | `laura-bow-2.zip` | DOS CD, English (GOG) | 12 |
| Gabriel Knight: Sins of the Fathers | `gabriel-knight-1.zip` | DOS CD, English (GOG) | 12 |

A patch is for the specific edition it was built from. On any other release of the same game it may break the game (or it may work, caveat player).

## Installing

1. Make a copy of your game folder.
2. Extract the zip into the game folder and let it replace files when asked.
3. Start a new game.

Saved games from before the patch may not load. The same is true the other way around if you remove the patch.

## But how?!

These patches are built automatically by the [Lucasartsifier](https://github.com/katiahayati/lucasartsifier), which uses static analysis to 
find the dead end by analyzing the game's scripts and building a game graph.

## Reporting issues

So far I'm the only one who has tested the patches. I welcome any and all bugs, feedback, ideas, contributions, either here or over at 
[the parent project](https://github.com/katiahayati/lucasartsifier).

## What these are

Modified copies of the games' own script files. You need your own copy of each game. This is a
fan project, not affiliated with or endorsed by the games' rights holders.
