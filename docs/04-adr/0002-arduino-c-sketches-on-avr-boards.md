---
status: accepted
date: 2026-07-03
decision-makers: project maintainers
---

# Write the exercises as Arduino C and C++ sketches for AVR boards

## Context and Problem Statement

The course teaches microprocessors with Arduino `.ino` sketches. Some exercises need exact timer periods, so the sketches write AVR registers directly, for example `TCCR1B`, `UBRR0` and `EICRA`, and use vector names such as `TIMER1_COMPA_vect`. Which language and board should each exercise use?

## Decision Drivers

* The course provides Arduino-class boards and the Arduino IDE
* Exact timer periods need register-level control
* Each exercise must open and run without extra setup

## Considered Options

* Arduino C and C++ sketches on an 8-bit AVR board (chosen)
* STM32 boards
* MicroPython or CircuitPython

## Decision Outcome

Chosen option: "Arduino C and C++ sketches on an 8-bit AVR board", because the course uses Arduino boards, the registers used in the sketches belong to an 8-bit AVR chip (inferred: ATmega328P class), and the register code shows how the timer hardware works.

### Consequences

* Good, because each sketch opens in the Arduino IDE with no setup beyond a board.
* Good, because register code shows how the timer hardware works.
* Bad, because the code is tied to AVR register names and to one clock per sketch.
* Bad, because parts a and b use 14 MHz while the other timer sketches use 16 MHz (see RK-01 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

The sketches include AVR register names and vector names, for example `Mid Term/Assisment/1a/1a.ino`. A board with another clock gives different intervals unless the constants change. The board check is not recorded in the repository.

## Pros and Cons of the Options

### STM32 boards

* Good, because they have a 32-bit core and more timers. The course slides cover them (`Mid Term/Slids/`).
* Bad, because the register set is different, so the sketches here would not port (inferred).
* Neutral, because the repository does not say why the AVR board was used. The register names in use point to AVR (inferred).

### MicroPython or CircuitPython

* Good, because the code is shorter and needs no register work.
* Bad, because there is less direct control of the timer hardware, and the timer exercises need it (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/P4a/P4a.ino`, `Mid Term/Lab Task 3/Code2/Code2/Code2.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino`. The first `.ino` file in git history was added on 2026-07-03 (commit `e34efcb`). The original reasoning was not recorded; points marked (inferred) are reconstructed.
