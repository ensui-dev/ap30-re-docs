# Finding the compiler

Two compilers never turn the same C into the same bytes. Even two versions of one compiler differ. So the first job is
to find the exact tool.

## The result

**Arm Compiler 5.03, build 76** (`armcc`), for Cortex-M3, with Arm's small C library *microlib*.

| Part of the firmware | Optimisation |
|---|---|
| system, drivers, menus | level 2, for speed |
| decoders on the second core | level 3, for speed |
| parts of the C library | their own settings, some for size |
| one picture decoder file | none (level 0) |

## How it was found

1. **Style.** The start-up code and the helper functions for division and floating point are Arm's, not GCC's.
2. **A note in the library files.** The compiled decoder libraries in copies of Rockchip's SDK record the compiler, its
   build number and its options. Many of their functions are in the AP30 byte for byte, so the same tool made them.
3. **The test.** One small driver file was compiled with that compiler. Its interrupt functions came out identical, and
   soon the whole file did.

## Is it really this build?

Where a function refused to match, a different compiler was the obvious suspect. Five builds were compared: 5.02 build
28, 5.03 build 24, 5.03 build 76, 5.06 update 7 and, for the WMA decoder only, 4.1 build 894. Wherever they differ from
each other, the firmware agrees with 5.03 build 76.

About 48 further options were tried as well. Most change nothing, a few change the code, and none of them helped. In the
cases solved since then, the difference was in the source ([how](technique.md)).

This does not settle everything. Versions 5.04, 5.05 and one update of 5.03 were never tested, nor were about 22 options
that could change code. For the functions that still resist, another build remains possible [?].

## Details that matter

* **File paths.** Some checks pass their own file name, so the folder layout must be the original one.
* **Line numbers.** The same checks pass the line. An added comment can break a match.
* **File borders.** The compiler shares constants within a file, so functions must be in the right file, in the right
  order.
