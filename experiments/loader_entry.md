# Finding the way into the loader

**Question:** the loader has a USB service mode. How do you get there?

## Two candidates

Reading the firmware suggested two ways [AP30]:

* **By software.** The firmware, connected as a USB disk, restarts into the loader when it receives one special
  command.
* **By button.** The loader reads the key input at start. Only one of the keys gives a value low enough: the one with
  code 0x004. Which physical button that is, the code does not say.

## The software way: half a success

The command was accepted. The screen went black, so the player had restarted into *something*. But the computer saw no
new device, only connection errors.

We tried another port, a hub, a second attempt, and an older connection method in the kernel. The conclusion was that
this laptop could not talk to the loader. **That conclusion was wrong**, but only the next test could show it.

## The button way: success

Holding **D-pad Right and Power** with the cable connected gave this [measured, 2026-11-17]:

1. about two seconds of a slow device that fails to connect;
2. then a fast device, `2207:262d`, which the service tool recognised as a loader.

It was the same laptop and the same port as before. The two seconds of errors come with *every* start on USB power,
also a normal one. We had mistaken this phase for the loader mode itself.

## What is still open

The software way never reached the fast device in our attempts. The loader's code does handle the marker that this
command leaves [AP30], so it should work. The command itself has not been tried again, since the
buttons work. A custom image that left the same marker in December 2026 did not reach the loader mode either, probably
because it had switched the USB block off before the restart [measured, 2026-12-22].

## Lessons

* Record the **normal** case first. A log of an ordinary start would have shown the two-second phase at once.
* "It does not work on my computer" needs a second computer before it becomes a finding.
