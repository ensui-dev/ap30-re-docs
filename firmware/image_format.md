# The image format

**Question:** what is inside the update file, and do we understand it well enough to change it?

**Answer:** yes. An image can be unpacked and rebuilt to the same bytes. The format is documented in
[RKnanoFW container](https://ap30.ensui.dev/formats/rknanofw_container),
[sections](https://ap30.ensui.dev/formats/stage3_sections) and
[resources](https://ap30.ensui.dev/formats/resources).

## How it was worked out

1. **A readable tag.** The header ends in `RKnanoFW`, and names Rockchip and the "RKnano SDK". That gave the chip family
   and a set of public projects to compare with [AP30].
2. **Offsets that add up.** Numbers in the header matched the starts of the blocks inside the file: code, two fonts, a
   character table, texts and pictures. Together they cover the file from the header to the padding.
3. **The unexplained tail.** After the last block came data that no field described. It turned out to be a second copy
   of the header, then padding to a fixed boundary, then a checksum. The copy matters: the loader and the updater
   compare the two headers, and that comparison is their *only* check [AP30].
4. **The checksum.** A CRC-32 with Rockchip's polynomial 0x04C10DB7, first bit first and starting from zero, gives the
   stored value. Nothing in the player checks it, but a packer should still write it.
5. **The sections.** The code block starts with a base, a count and 113 records of eight numbers. Reading them as run
   addresses and lengths made the vector table and the first functions appear where they should.

## The test

Understanding is easy to claim, so the packer had to prove it: unpack an official image, pack it again, compare. The
result is byte-identical, for two different releases. Only then was anything changed.

## The first change

The first custom image changed one thing, the start picture with its colours inverted. The file differed from the
original in 142,088 bytes. All of them were in that picture, in the two date fields and in the checksum. It was
installed with the player's normal update and showed the inverted picture. The official image then went back on the same
way, which also showed that the updater accepts an older date [measured, 2026-11-17].

A picture is a good first change. If it is wrong, it looks wrong, and the player still starts.

## Side finding

The stock updater writes *both* firmware copies. After an install there is no older copy to fall back to. This is why
the [recovery question](../experiments/README.md) came next.
