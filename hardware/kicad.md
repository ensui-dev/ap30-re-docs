# KiCad project

The [KiCad project](kicad/) holds what is known about the board in a form you can open, search and extend. It needs
KiCad 10.

> **This is not the manufacturer's design, and not a board you can order.** There are no copper traces. Connections marked
> as inferred are guesses.

## What is in it

* **A schematic** on six sheets: main chip and storage, audio, USB, Bluetooth, inputs and display, power.
* **A placement** of the parts on both sides, measured in photos.
* **The tables** it is generated from: [parts](data/parts.tsv), [connections](data/nets.tsv) and
  [positions](data/placement.tsv).

![Drawing of the screen side of the AP30 board with the outline of every placed part and its reference](images/placement-side-a.png)

*Screen side, seen from the front. Part outlines are measured; only the DAC (U4) has a real pad pattern, from its
datasheet.*

![Drawing of the battery side of the AP30 board with the outline of every placed part and its reference](images/placement-side-b.png)

*Battery side, seen from the back.*

## How to read it

| In the schematic | Meaning |
|---|---|
| solid line | confirmed by firmware or a measurement |
| dashed magenta line, name starts with `INF_` | inferred: at least one end is a guess |
| pin number `?a`, `?b` … | the pin is known by its role, its number is not |
| fields *Status* and *Evidence* on each part | how sure the identification is, and why |

References such as `U5` or `D18` are ours. The board has no part numbers printed on it.

## Known limits

* KiCad's rule check reports about 300 warnings and no errors in the schematic. Nearly all are unconnected pins, which is
  what "not traced yet" looks like.
* Most footprints are outlines without pads.
* The drawings use the coordinates of the [position table](data/placement.tsv): seen from the front, in millimetres, from
  the top left corner. Some notes in the tables give positions in an older frame and say so.

## Changing it

The files are generated, so an edit in KiCad would be lost. Propose changes to the tables instead, with the evidence:
[Contributing](../CONTRIBUTING.md).
