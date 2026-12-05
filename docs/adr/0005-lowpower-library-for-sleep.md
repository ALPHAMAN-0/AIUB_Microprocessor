# ADR-0005: LowPower library for sleep modes

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Four sketches need sleep modes: the two power-down cycles in `Mid Term/Assisment/` and two copies of a blink-and-sleep sketch in `Mid Term/Lab Task 3/`. They call `LowPower.powerDown` and `LowPower.idle`. The 5a sketch notes that the question's five-argument call does not exist in the library. It uses the library's three-argument `powerDown`. The 5b sketch uses the library's `idle` with eight arguments.

## Decision
We use the Rocket Scream "Low-Power" library (`LowPower.h`) for sleep. Each sketch names the install step in a comment or in the docs.

## Alternatives Considered
### Alternative 1: Raw AVR sleep registers
- **Pros**: No external library. Shows the sleep control bits.
- **Cons**: More code per sketch. Easy to get wrong.
- **Why not**: The repository does not say. The library calls keep the sleep sketches short (inferred).

### Alternative 2: delay() only
- **Pros**: No sleep code at all.
- **Cons**: No power saving. The exercises are about power saving.
- **Why not**: The sleep exercises would not meet their purpose (inferred).

## Consequences
### Positive
- Sleep calls are one line each.
- The library's signatures are documented in its own files.

### Negative
- The library is not pinned to a version. Its signatures may change.
- Each new user must install the library before the sketch compiles.

### Risks
- A different library version may reject the arguments used in 5a and 5b (see [RK-05](../architecture/11-risks-and-technical-debt.md)).
