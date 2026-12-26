# From "almost" to identical

The first version of a function usually does the right thing with the wrong bytes. This page is about the way from there
to a match.

## What gets compared

A function counts as matching only if all of this agrees:

1. the instructions, including their registers;
2. the constants stored after the code;
3. every reference: each call and each address must lead to the *right* target, not just have the right form.

The third point catches real errors. Two calls can have the same bytes in the object file and mean different functions.

## The usual differences

| You see | Likely cause |
|---|---|
| another comparison (signed instead of unsigned) | the type of a variable |
| an extra instruction that cuts a value to 16 bits | a variable or field is narrower or wider than in the original |
| a loop with its test at the other end | `for`, `while` and `do` written differently |
| blocks in another order | `if` and `else` swapped, or an early `return` |
| a value is loaded twice | the original read the global again instead of keeping a copy |
| the right instructions, but swapped registers | a *register tie*, see below |

## Register ties

The hardest cases have every instruction right and two or three registers exchanged. When several values are equally
important, the compiler has to break the tie, and the order in which it *created* the values decides.

Names, comments and unrelated declarations have no effect on this (comments can still
[shift line numbers](compiler.md#details-that-matter)). These do:

* the order of declarations and statements;
* the order of operands: `a + b` or `b + a`;
* an extra use of a value, even one that is not visible in the final code.

The last point solved a whole group. The compiler merges identical ends of branches, but only *after* it has ranked the
values. Source with a **duplicated branch** therefore ranks them differently, although the finished code shows one copy.
It is also a natural thing to find: exFAT support was probably added by copying the FAT32 case [?].

## Search by machine

A *permuter* writes many versions of a function that all mean the same. It swaps independent statements, turns
conditions around and splits declarations. It compiles each version and keeps what gets closer.

In an early trial with 12 stubborn functions and 500 builds, 6 improved and none matched. The gain was in the hints: it
shows *which kind* of change moves something. A person then asks what the original author would have written.

Two rules keep the search honest:

* a change that makes any other function in the file worse is rejected;
* a version must keep its meaning by construction, not because it happens to look right.

## When to stop

A function that has resisted every known class of change goes on a list of *hard* items with its full history. It is not
counted as done, and not as open work. New ideas are tried on that list first, and several items have come off it.
