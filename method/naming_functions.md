# Naming every function

The goal was simple to state: no function without a name. The count for V1.7.8 is 5237 functions, all named between
2026-11-17 and 2026-11-18. That was possible because the firmware repeats itself, and because the repetition can be
found by machine.

Later sweeps added functions that Ghidra had missed and removed about 40 that were none: data, or the middle of other
code. On 2026-12-29 the list stands at 5367, again all named.

| Phase | Part | Named by 2026-11-18 | List of 2026-12-29 |
|---|---|---|---|
| 1 | section 0, always in memory: system, drivers, file system | 819 | 816 |
| 2 | system overlays 1-40: menus, player, USB, update | 635 | 630 |
| 3 | decoder front ends 41-62 | 18 | 18 |
| 3 | second-core modules 70-80: the decoders | 2785 | 2860 |
| 4 | games and their screens, 81-112 | 980 | 1043 |
| | **total** | **5237** | **5367** |

A full name count is not full understanding. It means that each function was looked at and got the best name the
evidence allowed. Many were corrected later ([mistakes](mistakes.md)). The functions found later are mostly small helpers
in the games and the decoders that Ghidra had never made into functions.

## Phase 1: the resident code

Start where everything meets. The resident section holds the message queue, the drivers and the overlay loader, so its
names make all later code readable. Anchors, in order of usefulness:

* **Register accesses**, once the registers have labels.
* **Debug text.** Some checks still pass their source file name. That gives the module, and often the function.
* **Constants** from standards: FAT signatures, USB request codes, the I2C address of the DAC.

## Phase 2: the overlays

The same routine for each overlay:

1. Scan for code outside any function. Callers in *other* overlays count.
2. Find the window or service table in the overlay's data. It lists the entry points: start, stop, key, paint.
3. Look up the text numbers it uses. A screen that shows "Screen-Off Button" needs no further introduction.
4. Name, apply, export, verify.

## Phase 3: the decoders

The second core runs one decoder module at a time: MP3, WMA, AAC, WAV, OGG, FLAC, ALAC, APE, DSDIFF and DSF. Each
carries its own copy of a small runtime. Two ideas did most of the work.

**Library matching.** Copies of Rockchip's SDK contain compiled decoder libraries that still have their symbols. A script
turns each library function into a byte pattern, ignoring the bytes a linker changes, and searches the firmware. A hit
counts only if it is unique *and* the functions it calls are at the right addresses too.

| Module | Matched | Share |
|---|---|---|
| OGG | 126 of 242 | 52 % |
| AAC | 102 of 220 | 46 % |
| MP3 | 68 of 158 | 43 % |
| WAV | 41 of 131 | 31 % |
| ALAC | 53 of 178 | 30 % |
| APE | 30 of 152 | 20 % |
| DSF | 5 of 125 | 4 %, mostly another build |
| FLAC | 1 of 145 | the library is another build |
| DSDIFF | 0 of 112 | the library is another build |
| WMA | – | no library found |

That is 426 functions of the 1747 known at that moment. The match also settled which module is which: 77 to 80 had been
guesses until then.

**Copying between modules.** Once the runtime is named in the MP3 module, the same functions can be recognised in the
other nine, with branches and addresses masked. Short functions that look alike are placed by their neighbours: a
library keeps its order.

The rest was read and named by hand. WMA came last, as nothing matched.

## Phase 4: the games

All 29 games follow one pattern: start, key handler, timer, paint. Finding the menu's dispatch code gave the list of
games with their modules. Four complete modules were left over with no menu entry:
[hidden games](https://ap30.ensui.dev/firmware/games).

## What helped most

* Work module by module, and finish each one. Half-named modules get forgotten.
* Write the evidence next to the name at once.
* Automate a correction the second time it is needed.
