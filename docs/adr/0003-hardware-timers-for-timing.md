# ADR-0003: Hardware timers and interrupts for timing

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Several exercises need exact intervals: 10 ms, 566 ms, 563 ms and 542 ms. Some also count events while the main loop does other work. The sketch comments show the timer arithmetic, so the timing is designed on purpose. `delay()` blocks the loop, and `millis()` has millisecond resolution.

## Decision
We use Timer0 or Timer1 in CTC mode, with a compare-match interrupt, for exact periods and counting (`Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/P4a/P4a.ino`, `Mid Term/Assisment/p4b/p4b.ino`). For debounce we compare `millis()` against a stored time (`Mid Term/Assisment/2b/2b.ino`). For the Lab Task 2 timed LEDs we poll the Timer0 counter (`Mid Term/Lab Task 2/Code/code1/code1.ino`).

## Alternatives Considered
### Alternative 1: delay()
- **Pros**: One line per wait. Easy to read.
- **Cons**: Blocks the loop, so counting cannot run in parallel. Timing depends on the loop.
- **Why not**: Counting exercises need the loop to stay free (inferred). Sleep and blink sketches still use `delay()` where precision matters less.

### Alternative 2: millis() polling only
- **Pros**: No register work. Non-blocking.
- **Cons**: One millisecond resolution. Cannot count events in the background.
- **Why not**: Used for the debounce only, where a 40 ms window is enough (inferred).

## Consequences
### Positive
- Intervals match the arithmetic in the comments.
- Counting runs in the background.

### Negative
- Register code is harder to read than `delay()`.
- Timer0 changes affect `millis()` and `delay()` in the same sketch (see [RK-02](../architecture/11-risks-and-technical-debt.md)).

### Risks
- Interval accuracy depends on the board clock. It is not checked in the repository.
