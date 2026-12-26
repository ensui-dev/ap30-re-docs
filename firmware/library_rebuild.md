# The library rebuild

A small study, and a good first one: it starts with something every owner can see.

## The observation

Hold Power while the player is on: it says goodbye and restarts. Keep holding: the power cuts out *without* the goodbye
screen, and on the next start the player shows "Updating Library…". That screen never appears after a normal start. In
a phone video it lasted about 480 ms on the test unit [measured].

## The hypothesis

The player must remember whether it was shut down properly. So there should be a mark that is written on the way down and
checked on the way up.

## The code [AP30]

1. Searching for the text number of "Updating Library…" leads to the screen, and from there to the flag that starts it.
2. The start-up code sets that flag if one field of the saved settings is *not* 0x55AA. It then clears the field and
   saves at once.
3. The normal power-off writes 0x55AA there. The end of a library rebuild clears it.

So the mark is armed only by a proper power-off. Every other way down leaves it cleared, and the next start rebuilds.

## What it explained

* The second power cut is not done by the firmware, or the mark would be there. That was the first hint of a reset made
  by **hardware**, which later became the key to [recovery](../experiments/hang_test.md).
* The rebuild after a crash is a safety net, not a fault.
* **Favourites can vanish after a microSD card swap.** The rebuild filters the stored favourites against a list in
  memory. That list is not reloaded when the disk changes. Details:
  [Why favourites vanish](https://ap30.ensui.dev/firmware/storage_and_filesystems#why-favourites-vanish-after-a-microsd-swap).

## The lesson

Write down small oddities with exact timing, even without an explanation. This one paid off twice.
