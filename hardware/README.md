# Board tracing

There is no public schematic of the AP30. The aim is to reconstruct one: which parts are on the board, where they sit
and what connects to what. This is **unfinished**, and it says so wherever something is a guess.

For the finished facts (pins, power, test pads), see
[The AP30 board](https://ap30.ensui.dev/hardware/board_ap30) and its
[photos](https://ap30.ensui.dev/hardware/photos).

| Page | Content |
|---|---|
| [Parts](parts.md) | 102 entries: 49 identified, 37 candidates, 16 unknown |
| [Connections](nets.md) | 86 entries: 31 confirmed, 42 inferred, 13 with one known end |
| [KiCad project](kicad.md) | schematic and placement, generated from the tables |

## Three sources, one table

Nothing was desoldered, and the battery stayed connected. The knowledge comes from three directions:

1. **Photos** give parts, markings, positions and some traces.
2. **The firmware** gives the pins. If the code sends data for the DAC on one I2C bus at address 0x66, the DAC's control
   lines are known, even though they run under the chip where no photo can show them.
3. **Measurements** with test programs show what a pin does: set it low, and see what stops.

```mermaid
flowchart LR
  P[Photos] --> T[(Tables: parts, connections, positions)]
  F[Firmware code] --> T
  M[Measurements] --> T
  D[Datasheets] --> T
  T --> S[KiCad schematic]
  T --> L[KiCad placement]
```

The tables are the master, and the KiCad files are generated from them. So a correction is made once, and each row can
carry its evidence.

## Measuring in photos

One straight photo of each side was corrected for perspective, using the mounting holes. The holes go through the board,
so both sides share one frame. The scale comes from packages with known sizes, and the width of the USB-C shell served
as a check: 9.0 mm measured, 8.94 mm by the standard.

The board measures about 42.6 × 56.6 mm. Positions are good to about ±0.3 mm on the screen side and ±0.6 mm on the
battery side.

## Reading traces: what works

* **Light from a low angle** shows copper under the solder mask. Photos from straight above show almost none.
* **Several independent readings.** About 200 photos were read in six separate passes. Where two passes disagreed,
  the point stayed open. One saw a part where another saw an empty footprint.
* **Separate "seen" from "concluded".** "Two traces run towards the jack" is seen. "They carry the left channel" is a
  conclusion.
* **Beware of angles.** One chip seemed to sit under the headphone jack. It does not.

## What comes next

The next step is a meter, with the player **off and unplugged**, in continuity or resistance mode only, never bridging
two pins:

1. each contact of the 4.4 mm jack to ground and to the amplifier: balanced or not;
2. the small switch chip marked `7227` to the USB-C data pins and the USB-audio chip;
3. the microphone to the USB-audio chip;
4. the `CLK` pad to the storage chip, and the `5V` pad to the USB-C supply;
5. the key switches to each other: the resistor chain.

The battery stays connected, so readings on its lines are only a hint. How to use the equipment:
[Test equipment](https://ap30.ensui.dev/testing/).
