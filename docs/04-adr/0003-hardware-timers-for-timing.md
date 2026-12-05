---
status: accepted
date: 2026-07-09
decision-makers: project maintainers
---

# Use hardware timers and interrupts for exact periods

## Context and Problem Statement

Several exercises need exact intervals: 10 ms, 566 ms, 563 ms and 542 ms. Some also count events while the main loop does other work. How should the sketches produce these intervals?

## Decision Drivers

* Intervals must match the arithmetic written in the sketch comments
* Counting must run in the background while the loop does other work
* `millis()` has millisecond resolution and `delay()` blocks the loop

## Considered Options

* Timer0 or Timer1 in CTC mode with a compare-match interrupt (chosen for exact periods and counting)
* `delay()`
* `millis()` polling only

## Decision Outcome

Chosen option: "Timer0 or Timer1 in CTC mode with a compare-match interrupt", because the counting exercises need the loop to stay free, and only the hardware timer gives the exact period. `millis()` polling is used for the 40 ms debounce only, where a millisecond window is enough.

### Consequences

* Good, because intervals match the arithmetic in the comments.
* Good, because counting runs in the background.
* Bad, because register code is harder to read than `delay()`.
* Bad, because Timer0 changes affect `millis()` and `delay()` in the same sketch (see RK-02 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

The timer registers and the compare values are in the sketches, and the arithmetic is in their comments. `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/1b/1b.ino`, `Mid Term/Assisment/P4a/P4a.ino` and `Mid Term/Assisment/p4b/p4b.ino` use the pattern. No board measurement is recorded, so the accuracy of the intervals is not confirmed by the repository.

## Pros and Cons of the Options

### delay()

* Good, because one line per wait, and easy to read.
* Bad, because it blocks the loop, so counting cannot run in parallel.
* Bad, because the timing depends on the loop.

### millis() polling only

* Good, because no register work, and it does not block.
* Bad, because the resolution is one millisecond, and it cannot count events in the background.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/1b/1b.ino`, `Mid Term/Assisment/2b/2b.ino`, `Mid Term/Assisment/P4a/P4a.ino`, `Mid Term/Assisment/p4b/p4b.ino`, `Mid Term/Lab Task 2/Code/code1/code1.ino`. The earliest git evidence is the commit that added the first Lab Task 2 timer sketch, `d083cae` on 2026-07-09. That commit's file content is not readable in this blob-less clone, so the timer use is confirmed only for the current file. The original reasoning was not recorded; points marked (inferred) are reconstructed.
