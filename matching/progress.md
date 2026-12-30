# Progress

State of 2026-12-29, for V1.7.8. The work is paused since 2026-12-30, so the figures stay as they are for now.

| | Matching | Hard | Open | Total |
|---|---|---|---|---|
| Functions | **5738** (97 %) | 158 | 6 | 5902 |
| Source files | **612** (89 %) | 69 | 6 | 687 |

**Hard** means: tried with every known method, still not identical. A source file is hard if all that is left in it is
hard. The count can also go back: on 29 December the cause recorded for one hard function turned out to be wrong, a structure size
we had guessed. So that function is open again, and its file with it.

The total is higher than the 5367 [named functions](../method/naming_functions.md) (list of 2026-12-29). The compiled
source shows about 700 functions that Ghidra had merged into a neighbour or never made into a function, most of them only
a few instructions long. In the other direction, 139 of Ghidra's functions are not compared yet.

## What the hard ones have in common

| Kind | Functions | Meaning |
|---|---|---|
| register tie | 117 | the right instructions, other registers |
| spill | 25 | another value is kept on the stack when registers run out |
| shared tail | 15 | another copy of identical code survives |
| other | 1 | |

In all of them our version does the same thing, as far as careful reading can tell. What differs is how the compiler
arranged it.

## Whole sections

A matching function is not yet a matching section: the pieces must also lie in the original order at the original
addresses. A virtual link checks that. **53 of the 113 sections** pass, 21 of which are empty (run of 2026-12-25). One hard function is
enough to keep a section off the list.

## Where it is hardest

| Part | Hard functions |
|---|---|
| decoders and the second core's runtime | 88 |
| games | 52 |
| system, drivers and menus | 12 |
| C library | 6 |

Decoders have long calculations and more values than registers. System code is nearly complete.

## Outlook

This is an estimate, not a measurement: about **98 to 98.5 %** of the functions look reachable with the free edition of the compiler
used so far. The rest needs a breakthrough or a different compiler setup.
