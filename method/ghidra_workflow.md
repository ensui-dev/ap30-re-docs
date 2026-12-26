# Ghidra workflow

Loading the AP30's code into Ghidra as one flat file gives nonsense. The firmware is made of 113 sections, and many of
them take turns at the same address. This page shows how the project is set up.

## 1. The memory map comes first

The image holds a [table of sections](https://ap30.ensui.dev/formats/stage3_sections): where each one runs, how long
its code and data are, and how much empty memory it needs. An import script turns each record into memory blocks:

| Kind | Where it runs | In Ghidra |
|---|---|---|
| section 0, resident | code 0x03050000, data 0x03004000 | normal blocks |
| overlays | shared windows, mostly 0x030815C4 | one overlay space per section |
| second-core modules | 0x01000000 | one overlay space each |

Without separate spaces, a call to 0x030816A0 could mean any of dozens of functions.

## 2. Name the hardware

Peripheral blocks and 832 register labels from the chip's reference manual are applied before reading any code. A
function that touches only the PWM block names itself, more or less.

## 3. Find the functions

Automatic analysis follows calls, but much of this firmware is reached through tables: window handlers, tasks, game
entry points. A script therefore collects pointers from the data, looks for function starts behind them, and lets
Ghidra continue from there. It also needs corrections in the other direction:

* **Tables taken for code.** Seven sections are character tables. Marking them as data removed 132 false functions.
* **Wrong starts.** Some functions begin with a short test before they save registers. Ghidra started them a few bytes
  late.
* **Switch tables.** The main loop of the second core uses a jump table that had to be recovered by hand.

Each correction is one line in a text file, applied by a script.

## 4. Names live in text files

Names, prototypes and comments are kept outside Ghidra, in this order of priority:

1. names written by hand, with the evidence in the comment;
2. names found by machine: library matching, and copies from an identical function in another module;
3. register labels.

A name says what the code *demonstrably does*. If the purpose is an interpretation, the name ends in `_q`.

## 5. Rebuild and verify

A fresh project takes about three minutes. After every change, all functions are exported and the program bytes are
compared with the original image. The analysis may add names and boundaries, never change a byte.

> **Tip:** close Ghidra's window before running scripts on the project. They need its lock.

## Next

[Naming every function](naming_functions.md)
