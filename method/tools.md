# Tools

## Existing programs

| Program | Used for |
|---|---|
| [Ghidra](https://ghidra-sre.org) 12.1.2 | disassembly, decompilation, names and types; run without its window by scripts |
| [Capstone](https://www.capstone-engine.org) | quick disassembly of single ranges, and of the boot loader |
| GNU Arm binutils | assembling the byte-identical assembly tree |
| Arm Compiler 5.03, build 76 | the [matching rebuild](../matching/README.md): it is the compiler the vendor used |
| [rkdeveloptool](https://github.com/rockchip-linux/rkdeveloptool) | first contact with the loader |
| `dmesg`, `lsusb` | watching what the player does on USB; the most useful "debugger" in the recovery tests |
| [KiCad](https://www.kicad.org) 10 | board tables turned into a schematic and a layout |

## Written for this project

These scripts are not released yet. They are listed because each one marks a problem that had to be solved.

| Tool | The problem it solves |
|---|---|
| image library and packer | unpack, change and rebuild an update image, with the checksum the format expects |
| loader client with timeouts | `rkdeveloptool` waits forever if the loader stops answering; see [below](#lessons-about-the-loader) |
| flash backup and map | read all 476 MiB in small steps, resume after a failure, list what lies where |
| function finder | functions that Ghidra misses because only a pointer table refers to them |
| gap scan | code that belongs to no function, to find the missing ones |
| library matcher | recognise known library functions by their bytes, see [Naming](naming_functions.md#phase-3-the-decoders) |
| overlay matcher | copy a name to the same function in another module |
| peripheral labels | 832 register names from the chip manual, applied to the memory map |
| build and compare | compile one file with the original compiler and compare every function |
| source permuter | try many equivalent ways to write a function, see [Technique](../matching/technique.md#search-by-machine) |

## Lessons about the loader

* **Turn off USB autosuspend.** Linux suspends the idle loader after two seconds, and waking it makes it drop off the
  bus [measured, 2026-11-17].
* **Read at most 16 sectors at a time.** Reads of 128 sectors blocked the loader until a restart [measured].
* **Verify each write by reading it back.** Once, the status of a write arrived late and looked like an error, although
  the data was correct [measured, 2026-11-24].

The full procedure is in the [recovery guide](https://ap30.ensui.dev/guides/recovery).
