# Keys and wheel

**Question:** eight keys share one analogue input, and the wheel gives two switching signals. What do they really look
like?

**Answer:** both are messier than the code suggests, and both can be read without mistakes [measured, 2026-11-29 and
2026-12-21, one unit].

## The keys

Each key puts another voltage on the same input, and the chip turns it into a number. Our first version took the first
steady number. It got keys **wrong**: Down was read as Start, and B as A.

A log at one sample per millisecond showed why. The number does not jump to its value. It *slides* down from the
"nothing pressed" level and passes the ranges of other keys on the way. It settles within 0 to 13 ms.

The rule that works: take the **lowest** range that stays for three samples. With it, all eight were right.

| Key | Right | Up | Left | Down | Select | Start | B | A |
|---|---|---|---|---|---|---|---|---|
| Settled number | 0 | 121 | 242 | 365-366 | 487 | 608-609 | 731 | 853-854 |

They are evenly spaced, as a chain of equal resistors would give. A is only 3 to 4 steps above the lower end of its
range in the official firmware. Another player might be closer still [?].

## The wheel

* **One click** changes each of the two signals once.
* **The contacts bounce.** One click gave up to 7 changes on one signal, and once 39 on the other, as little as
  2 µs apart.
* An interrupt on each change counted 3 to 5 times too many. Looking 10,000 times a second and ignoring the rest lost
  **no** click, even in fast spins.

## Fifteen clicks, or twelve?

The first test counted clicks for one turn by feel: 15. It went into the notes and onto the reference site.

Three weeks later the wheel got a **pen mark**. One slow turn: 12. One fast turn: 12. The 15 was wrong. There is no end
stop, so a finger cannot tell where a turn ends.

## Saving power

Looking 10,000 times a second keeps the processor awake. The second test let the first change wake it, and looked fast
only while the wheel was moving. At rest that meant 0 samples a second instead of 10,000, and 202 task switches instead
of 2002. The first click after a rest was never lost.

## What is still open

* Do the numbers of the keys differ between players, or with the battery level?

## Lessons

* Look at the raw signal before writing the rule that reads it.
* Count against a mark.

Results on the reference site: [Buttons and wheel](https://ap30.ensui.dev/hardware/input). Records:
[first test](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-29-m5-ap30.toml), [second test](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-21-t12-ap30.toml).
