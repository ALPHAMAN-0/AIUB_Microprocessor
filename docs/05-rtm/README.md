# Requirements traceability matrix

Traced against commit `3c67374` on 2026-12-06. The repository has no requirements document and no issue tracker. Each functional requirement below is taken from the header comment of the sketch named in its Source column, or from a lab handout PDF committed to the repository, or from the behaviour the code clearly implements (marked `Inferred from code`). The requirement text is a summary, and the Lab 1 handout (`LAB 1.pdf`) was read in full. The Lab 2, Lab 3 and Lab 4 handouts were not traced in full (see Gaps).

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works, for example because it depends on the board clock or on timing) · `Removed` (dropped, kept for history).

Verification: no sketch has an automated test, and no hardware or Proteus check is recorded in the repository. This table does not claim that any sketch has been run.

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Count packets with a 10 ms Timer1 interrupt and print the count every second | `Mid Term/Assisment/1a/1a.ino` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/1a/1a.ino` | None (no automated test) | Unverified |
| FR-02 | Count 566 ms windows, one count per 283 interrupts of 2 ms | `Mid Term/Assisment/1b/1b.ino` | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/1b/1b.ino` | None (no automated test) | Unverified |
| FR-03 | Read a switch on pin 2, debounce it for 40 ms in software, and mirror the stable state on the pin 11 LED | `Mid Term/Assisment/2b/2b.ino` | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/2b/2b.ino` | None (no automated test) | Implemented |
| FR-04 | Biohazard lab light: green when safe, red when hazardous. A press toggles them, and both are never on together | `Mid Term/Assisment/P3/P3.ino` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `Mid Term/Assisment/P3/P3.ino` | None (no automated test) | Implemented |
| FR-05 | Blink the pin 1 LED about every 563 ms with a Timer0 compare interrupt | `Mid Term/Assisment/P4a/P4a.ino` | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/P4a/P4a.ino` | None (no automated test) | Unverified |
| FR-06 | Toggle the pin 3 LED about every 542 ms with Timer1, and toggle the pin 10 and 11 LEDs on each falling edge of pin 2 | `Mid Term/Assisment/p4b/p4b.ino` | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/p4b/p4b.ino` | None (no automated test) | Unverified |
| FR-07 | Toggle the pin 12 and pin 11 LEDs on each falling edge of the external interrupt on pin 2 | `Mid Term/Assisment/p4c/p4c.ino` | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/p4c/p4c.ino` | None (no automated test) | Implemented |
| FR-08 | Repeat a red LED cycle on pin 5: 24.566 s on, 4.563 s off, then power-down sleep for 4 s | `Mid Term/Assisment/p5a/5a.ino` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-lowpower-library-for-sleep.md) | `Mid Term/Assisment/p5a/5a.ino` | None (no automated test) | Implemented |
| FR-09 | Repeat a red LED cycle on pin 6: 12.567 s on, 4.537 s off, then idle for 8 s and power-down for 2 s | `Mid Term/Assisment/p5b/5b.ino` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-lowpower-library-for-sleep.md) | `Mid Term/Assisment/p5b/5b.ino` | None (no automated test) | Implemented |
| FR-10 | Traffic light: green 3 s on pin 12, yellow blinks four times at 0.5 s on pin 10, red 6 s on pin 8 | `Mid Term/Lab Task 2/Code/code2/code2.ino`, `Mid Term/Lab Task 1/LAB 1.pdf` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-hardware-timers-for-timing.md) | `Mid Term/Lab Task 2/Code/code2/code2.ino` | None (no automated test) | Unverified |
| FR-11 | Blink the pin 8 LED with 2 s on and 2 s off, using Timer0 polling | `Mid Term/Lab Task 2/Code/code1/code1.ino` | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-hardware-timers-for-timing.md) | `Mid Term/Lab Task 2/Code/code1/code1.ino` | None (no automated test) | Unverified |
| FR-12 | Blink the built-in LED 1 s on and 1 s off, then power-down sleep for 8 s, and repeat | `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 3/Code2/code3/code3.ino` | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-lowpower-library-for-sleep.md) | `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 3/Code2/code3/code3.ino` | None (no automated test) | Implemented |
| FR-13 | Switch chase: light pins 2 to 7 one per second. A change on the pin 8 switch turns all off and restarts the chase | `Mid Term/Lab Task 3/Code2/Code2/Code2.ino` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `Mid Term/Lab Task 3/Code2/Code2/Code2.ino` | None (no automated test) | Implemented |
| FR-14 | Blink the red LED on pin 5 with a 1 s on and 1 s off cycle, using `delay()`, as the Lab 1 handout asks | `Mid Term/Lab Task 1/LAB 1.pdf` | [§5](../02-arc42/05-building-block-view.md) | None in the repository (no sketch in `Mid Term/Lab Task 1/`) | None (no automated test) | Not implemented |
| FR-15 | Print the running count to the serial monitor at 9600 baud: every second in 1a, every two seconds in 1b | `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/1b/1b.ino` | [§3](../02-arc42/03-context-and-scope.md#interfaces), [§8](../02-arc42/08-crosscutting-concepts.md#output) | `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/1b/1b.ino` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Timer constants match the stated board clock: 14 MHz in parts a and b, 16 MHz in the other timer sketches | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#timing), [§11 RK-01](../02-arc42/11-risks-and-technical-debt.md), [ADR-0002](../04-adr/0002-arduino-c-sketches-on-avr-boards.md) | `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/1b/1b.ino`, `Mid Term/Assisment/P4a/P4a.ino` | None (no automated test) | Unverified |
| NFR-02 | Sleep sketches turn off the ADC and the brown-out detector during power-down | `Mid Term/Assisment/p5b/5b.ino` | [§8](../02-arc42/08-crosscutting-concepts.md#power-management), [§10 QS-03](../02-arc42/10-quality-requirements.md), [ADR-0005](../04-adr/0005-lowpower-library-for-sleep.md) | `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 3/Code2/code3/code3.ino` | None (no automated test) | Implemented |
| NFR-03 | Each sketch states its problem and pins in a header comment | Inferred from code | [§10 QS-04](../02-arc42/10-quality-requirements.md) | `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/p4b/p4b.ino`, `Mid Term/Lab Task 3/Code2/Code2/Code2.ino` | None (no automated test) | Partial |

NFR-03 is partial. Eight of 14 sketches start with a header comment that states the problem (1a, 1b, 2b, P3, P4a, p4c, 5a, 5b). The other six have none (p4b, the two Lab Task 2 sketches, and the three Lab Task 3 sketches). The three paths in its Implementation column are examples of each case.

NFR-02 is implemented in the code. Its power effect is not measured in the repository (see Gaps).

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 18 (15 FR, 3 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 9 / 1 / 1 / 7 / 0 |

## Gaps

- **No automated test:** all 18 requirements. No sketch has an automated test.
- **Stated but not implemented:** FR-14 (the Lab 1 handout asks for a blink on pin 5 with `delay()`, and no sketch for it is in the repository).
- **Partial:** NFR-03 (8 of 14 sketches have a problem header).
- **Unverified because of timing or clock:** FR-01, FR-02, FR-05, FR-06, FR-10, FR-11 and NFR-01. They depend on the board clock, on the timer arithmetic, or on the timing of a real board. No recorded measurement exists.
- **Power effect not measured:** NFR-02 is in the code, but the current figures in the comments are bench readings with no recorded procedure.
- **Hardware dependency:** FR-04 assumes a hardware debounce on pin 2 that is not in the repository (see [§8](../02-arc42/08-crosscutting-concepts.md#input-handling)). FR-13 needs an external pull-up or pull-down resistor on pin 8, which the repository does not show.
- **Handouts not traced in full:** the Lab 2, Lab 3 and Lab 4 handouts (PDF) were not read in full. Requirements in them may be missing from this table. Lab Task 4 has no sketch in the repository.

**Evidence:** `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/P3/P3.ino`, `Mid Term/Lab Task 1/LAB 1.pdf`, `Mid Term/Lab Task 3/Code2/Code2/Code2.ino`
