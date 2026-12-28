# Progress

State of 2026-12-26, for V1.7.8. Work continues, so the figures will move.

| | Matching | Hard | Open | Total |
|---|---|---|---|---|
| Functions | **5738** (97 %) | 159 | 5 | 5902 |
| Source files | **612** (89 %) | 70 | 5 | 687 |

**Hard** means: tried with every known method, still not identical. A source file is hard if all that is left in it is
hard.

The total is higher than the 5360 [named functions](../method/naming_functions.md) (list of 2026-12-28). The compiled
source shows about 700 functions that Ghidra had merged into a neighbour or never made into a function, most of them only
a few instructions long. In the other direction, 139 of Ghidra's functions are not compared yet.

## What the hard ones have in common

| Kind | Functions | Meaning |
|---|---|---|
| register tie | 117 | the right instructions, other registers |
| spill | 26 | another value is kept on the stack when registers run out |
| shared tail | 15 | another copy of identical code survives |
| other | 1 | |

In all of them our version does the same thing, as far as careful reading can tell. What differs is how the compiler
arranged it.

## Whole sections

A matching function is not yet a matching section: the pieces must also lie in the original order at the original
addresses. A virtual link checks that. **53 of the 113 sections** pass, 21 of which are empty. One hard function is
enough to keep a section off the list.

## Where it is hardest

| Part | Hard functions |
|---|---|
| decoders and the second core's runtime | 88 |
| games | 52 |
| system, drivers and menus | 13 |
| C library | 6 |

Decoders have long calculations and more values than registers. System code is nearly complete.
