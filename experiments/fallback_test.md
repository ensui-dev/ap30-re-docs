# The fallback test

**Question:** the flash holds two copies of the firmware. When is the second one used?

**Prediction from the loader's code:** only if the first copy fails its check. A crash does not count
([the hang test](hang_test.md) had already shown that a hang does not).

## The test [measured, 2026-11-24]

1. Check that both copies are the official V1.7.8.
2. Change **one byte** in the first copy's header: `RKnanoFW` becomes `XKnanoFW`.
3. Restart. The player started normally, down to the menus.
4. Restore the byte and verify.

The first copy cannot pass the check in that state, so the loader must have started the second. The prediction holds.

## The catch

The second copy is not a full spare. The loader starts its main code, but that code then loads its overlays, pictures
and fonts **from the first copy** [AP30]. With one changed header byte this goes unnoticed. If the first copy is really
damaged, the start may succeed and the rest fail.

## Practical meaning

* Do not count on the second copy as a safety net.
* A custom image that states a size below about 14 MiB has no fallback at all: the loader then never finds the second
  copy [AP30, code; not tested]. See [Boot loader](../firmware/boot_loader.md#a-second-look-what-the-loader-does-to-the-hardware).
* The updater overwrites both copies anyway.
* Your own firmware should find out which copy it was started from.
