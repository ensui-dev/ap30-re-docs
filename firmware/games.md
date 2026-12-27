# The games, and four that are not in the menu

**Question:** V1.7.8 advertises 29 games. How do you find them in the firmware, and are they all there is?

**Answer:** each game is a separate piece of code that is loaded when needed. There are **33**. Four are complete but
have no menu entry [AP30].

The list, with levels and details, is on the reference site: [Built-in games](https://ap30.ensui.dev/firmware/games).

## From the menu to the code [AP30]

The game menu belongs to the settings screen, so its text was the way in:

1. The menu's entries are records in the firmware's text table.
2. The code that handles a selection turns the entry's position into a **task number**.
3. A second table turns the task number into the module to load.

Following all 29 entries gave 29 tasks. That was the whole menu.

## The ones left over

The firmware has one list with *every* task and its screen functions. We crossed off all that anything ever starts: the
menus, the player, the file browser, the 29 games and the Bluetooth screen. **Four tasks stayed**: 33, 44, 45 and 46.

They could have been empty leftovers. They are not. Each has everything a game needs: a timer, key handling and drawing.
Two of them share one module, which also explains why 33 games fit in 31 modules.

None has a title anywhere, so we named them after what the code does:

| Task | Our name | What the code does |
|---|---|---|
| 33 | "Flappy" | a bird falls, a key lifts it, pipes come with a gap that shrinks with the level |
| 44 | "Bomber" | bombs with a fuse, bricks that break, up to 8 enemies, a hidden exit |
| 45 | "Maze Chase" | dots in a maze, four chasers, and pills that turn the chase around |
| 46 | "Dig Runner" | gold, ladders and bars, and holes to trap three chasers |

We have not started them on a player. It would take a changed firmware. Why they were left out is
unknown [?].

## Reading 33 games in a day

The games were the last of the five naming phases: 980 functions. It went quickly, because they are all built to one
plan. After the first few, a new game was mostly a matter of filling in the same form.

Two things helped more than expected:

* **The random numbers sign their name.** Most games start the same number generator with a constant of their own. Often
  that constant is readable text: `SLID` for the sliding puzzle, `Link` for the tile game, `2048` for that one.
* **Drawing code is honest.** A yellow body, a red beak and green pipes leave few questions.

And two things needed care:

* **Functions nobody calls.** The disassembler finds code by following calls. A search for bytes that belong to no
  function turned up about 90 more: unused helpers, and routines reached only by a jump.
* **Wrong borders.** About 60 functions started a few bytes late or had swallowed their neighbour, and had to be cut
  again.

## Across the releases

The factory firmware's 11 games have the first 11 game task numbers of V1.7.8, 14 to 24. The oldest image has one
module for a game. No Echo Mini release has any, so the games are Hidizs' own addition [AP30 + EM].

V1.8.3 saves your progress. At least three of the hidden games are unchanged there, so those probably do not
save [inference].

## What is still open

* Does music really go on while a game runs? The code says yes. No test on a player has been recorded.
* What exactly V1.8.3 saves for each game.
