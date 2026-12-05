# ADR-0002: Arduino C and C++ sketches on AVR boards

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The course teaches microprocessors with Arduino .ino sketches. The sketches write AVR registers directly, for example `TCCR1B`, `UBRR0` and `EICRA`, and use vector names such as `TIMER1_COMPA_vect`. This points to an 8-bit AVR chip, most likely the ATmega328P (inferred). The course slides in `Mid Term/Slids/` also cover STM32, so other platforms were in scope for the course.

## Decision
We write each exercise as an Arduino C and C++ sketch for an 8-bit AVR board. Where timing matters, the code sets timer and port registers directly.

## Alternatives Considered
### Alternative 1: STM32 boards
- **Pros**: 32-bit ARM core and more timers. The course slides cover it.
- **Cons**: Different register set. The sketches here would not port.
- **Why not**: The repository does not say. The sketches use AVR registers, so the AVR board was the choice in use (inferred).

### Alternative 2: MicroPython or CircuitPython
- **Pros**: Shorter code. No register work.
- **Cons**: Less direct control of timer hardware. Not used in this repository.
- **Why not**: Not in the repository. The timer exercises need register-level control (inferred).

## Consequences
### Positive
- Each sketch opens in the Arduino IDE with no setup beyond a board.
- Register code shows how the timer hardware works.

### Negative
- The code is tied to AVR register names and to one clock per sketch.
- Parts a and b use 14 MHz, the other timer sketches use 16 MHz (see [RK-01](../architecture/11-risks-and-technical-debt.md)).

### Risks
- A board with a different clock gives wrong intervals unless the constants change.
