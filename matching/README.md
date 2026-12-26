# Matching rebuild

A matching rebuild is C source that, compiled with the original compiler, gives **exactly the original machine code**.
Not code that behaves the same: the same bytes.

> The source is private study material and is not published. It reconstructs a vendor's program. These pages describe
> the method and the state, without code.

## Why do it

* **It is the strictest proof of understanding.** Decompiled code can look right and be wrong. A match leaves no room for
  a wrong constant, a missed argument or a misread condition.
* **It finds bugs.** To reproduce a line you must read what it does. Many of the
  [known bugs](https://ap30.ensui.dev/firmware/known_bugs) came up that way.
* **It makes new releases quick to read.** Unchanged functions drop out, and only real changes are left.

It is not needed to modify the player, and its source is not used in [MUNIX](https://munix.ensui.dev), which is
written from specifications.

## Two stages

| Stage | Form | State |
|---|---|---|
| 1. Assembly | every function named, readable resources, rebuilt with the GNU assembler | complete: the output is identical to the official V1.7.8 file, all 29,360,132 bytes |
| 2. C | one source file per original file, built with the vendor's compiler | 97 % of the compared functions, see [Progress](progress.md) |

Stage 1 proves that nothing in the file is unexplained. It is also a safety net for stage 2, since each function can be
compared on its own.

## Pages

* [Finding the compiler](compiler.md)
* [From "almost" to identical](technique.md)
* [Progress and what the figures mean](progress.md)
