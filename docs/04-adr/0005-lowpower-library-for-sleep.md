---
status: accepted
date: 2026-07-04
decision-makers: project maintainers
---

# Use the LowPower library for sleep modes

## Context and Problem Statement

Four sketches need sleep modes: the two power-down cycles in `Mid Term/Assisment/` and two copies of a blink-and-sleep sketch in `Mid Term/Lab Task 3/`. How should the sketches enter sleep?

## Decision Drivers

* The sleep calls should be short enough to read in a lab sheet
* The exercises are about power saving, so the sleep must actually happen
* The student must be able to install the library once

## Considered Options

* Rocket Scream "Low-Power" library, `LowPower.h` (chosen)
* Raw AVR sleep registers
* `delay()` only

## Decision Outcome

Chosen option: "Rocket Scream Low-Power library", because its calls (`powerDown` and `idle`) keep the sleep sketches short, and the sketches name the library in a comment.

### Consequences

* Good, because sleep calls are one line each.
* Good, because the library's signatures are documented in its own files.
* Bad, because the library is not pinned to a version, and its signatures may change.
* Bad, because each new user must install the library before the sketch compiles.

### Confirmation

Four sketches include `LowPower.h`: `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino` and `Mid Term/Lab Task 3/Code2/code3/code3.ino`. A different library version may reject the arguments used in 5a and 5b (see RK-05 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

## Pros and Cons of the Options

### Raw AVR sleep registers

* Good, because no external library is needed, and the sleep control bits are shown.
* Bad, because there is more code per sketch, and it is easy to get wrong.

### delay() only

* Good, because there is no sleep code at all.
* Bad, because there is no power saving, and the exercises are about power saving.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 3/Code2/code3/code3.ino`. The first commit that adds a LowPower sketch is `229e35f` on 2026-07-04. The original reasoning was not recorded; points marked (inferred) are reconstructed.
