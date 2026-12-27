# The settings block and the lost favourites

**Question:** where does the player keep its settings, and why do favourites disappear when the microSD card is taken
out and put back?

**Answer:** settings are one small record in a hidden part of the internal storage. Favourites are two lists next to
it, one per disk. When the card changes, the player writes the wrong list to the wrong disk [AP30].

[The library rebuild](library_rebuild.md) tells the first half of this story: the mark for a clean shutdown. This page
starts where it ends.

## Finding the settings [AP30]

1. The shutdown mark had already led to one field in memory, and to the routine that saves it.
2. That routine always writes the same **0x2F5 bytes**, from 0x03022894, together with the words `SAVE` and `INFO` and
   a checksum. So this was the whole record, not just one field.
3. The checksum could be worked out from the code: a CRC-8 with polynomial 0x1D and start value 0x0F.

### Giving each byte a meaning

The code alone shows only offsets. Meanings came from the edges:

* **From the menu.** Follow a menu entry to the byte it changes. This gave language, brightness, screen timeout and the
  power-off timers.
* **From the user of the value.** A byte that selects from a table of 15, 30, 60 seconds is a timeout.
* **From outside.** Three fields hold the version of the installed firmware. The player also reports them over USB. They
  read 5.0.0 before the update to V1.7.8 and 8.0.0 after it [measured, 2026-11-17]. That tied the map in the code to a
  real player.

The table: [The configuration block](https://ap30.ensui.dev/firmware/ui_and_settings#the-configuration-block). The
fields for the EQ, play order and repeat are still missing from it.

### What happens when it is damaged

If the checksum is wrong, every field is set to 0xFF, and the checks that follow turn that into defaults. The player
then also tests the internal disk, and **formats it if that test fails** [AP30, code].

## The favourites

### The observation [measured, 2026-11-18, one unit]

| What was done | Favourites on the card |
|---|---|
| power cut hard, card left in | kept |
| card taken out and put back | gone |

The first line matters as much as the second. Both cause a library rebuild. So the rebuild alone is not the cause.

### The first explanation, which was wrong

One of the three rebuild steps seemed to set the number of favourites to zero. That looked like the culprit. But it
would have hit the hard power cut as well, and there the favourites survive. In fact, the number is only counted again,
from a list that was *already* empty.

### The cause [AP30, code]

A favourite is stored as a **place on the disk**, not as a file name. Each disk has its own list, but only one is in
memory at a time.

1. Every rebuild goes through the list in memory, keeps what it finds on the disk, and saves the result to that disk.
2. A change of disk starts a rebuild. It does **not** load the new disk's list first.
3. Card out: the card's list is checked against the internal disk. Nothing fits. An empty list is saved.
4. Card in: the empty list is checked against the card, and saved over the card's own list.

After a hard power cut the start-up loads the card's list first, and the rebuild checks it against the same card.
Everything fits. Both observations are explained, so we stopped there.

The diagram:
[Why favourites vanish](https://ap30.ensui.dev/firmware/storage_and_filesystems#why-favourites-vanish-after-a-microsd-swap).
Until it is fixed, leave the card in.

### Which disk does it start with?

This follows from one more field, the last disk used by the library [AP30, code]:

* The player always starts on internal storage. It changes to the card during start-up only if the card was the last
  disk and is still there.
* Otherwise it takes the card when you open the library, or about three seconds after you insert one.

So a new player with a card in it should first scan only its internal storage [inference; seen in an emulator, not on a
player].

## What is still open

* Is the fault still in V1.8.3? It has not been tested there.
* Do favourites survive when files are moved or the card is defragmented? Their places change, so probably not [?].

## Lessons

* Test the case that works, too. It ruled out the first explanation.
* When a cause explains one observation but not its neighbour, it is not the cause.
