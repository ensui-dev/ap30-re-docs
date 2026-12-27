# How the display draws

**Question:** moving things look torn on the screen. In which direction does the panel draw, how often, and can a
program avoid the tearing?

**Answer:** it draws **59.95 times a second, from the right edge to the left**. A program that sends whole pictures at
that pace shows no torn picture [measured, 2026-11-25 to 2026-12-26, one unit].

## Getting a picture at all

The first own picture had wrong colours and missing letters. Six more versions later everything was right, and the rules
were known:

* the "busy" sign of the display hardware never shows busy, so waiting for it is useless;
* reading from it, or changing its mode, while data is still on the way destroys that data.

The official firmware never does either, so nothing in its code warns you.

## Finding the direction

A vertical bar that moved sideways broke along slanted lines. With the picture sent in the panel's own order, column by
column, the same bar stayed straight. So the panel scans along the *columns* of the screen, not the rows.

## Finding the rate

| Try | Result |
|---|---|
| jumps of a moving bar, filmed at 240 pictures a second | about 63 Hz. **Wrong** |
| two alternating greys, filmed at 120 pictures a second | nothing: too slow and too bright |
| the same, at 240 pictures a second | the edge of each new picture can be followed as it crosses the screen |

In the third film the edge crossed from right to left in about 15 ms. It came back every **16.68 ms**, within 0.01. All
six parts of the film agreed. As a cross-check, a program sent pictures at almost the same pace. The tear then crept
slowly across the screen, and stood still at 16.69 ms.

## The edges of the glass

The controller has 320 columns, the screen shows 296. Numbered stripes showed which: 0 to 295, counted from the right.
The rounded corners have a radius of about 60 pixels, give or take one.

## Without tearing

| | Speed at 200 MHz |
|---|---|
| one full picture, by the transfer hardware | 4.65 ms |
| time between two pictures of the panel | 16.68 ms |

So there is time enough. The last test drew each picture in memory first and then sent it at a steady 60 a second. In
11,681 filmed pictures, a moving bar was never torn. It also left about 57 % more processor time than drawing straight
to the screen [measured, 2026-12-26].

## What is still open

* The panel has a signal that says when a new picture starts. Whether it reaches the chip is unknown. Without it, a
  program can keep the pace but not know the exact moment.

Results on the reference site: [Display](https://ap30.ensui.dev/hardware/display). Records:
[first pictures](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-25-m4-ap30.toml), [speed](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-11-25-m4d-ap30.toml),
[refresh rate](https://github.com/ensui-dev/munix/blob/main/docs/m4n.md), [tearing](https://github.com/ensui-dev/munix/blob/main/tests/results/2026-12-26-t13-ap30.toml).
