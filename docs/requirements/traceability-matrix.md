# Requirements traceability matrix

Last generated: 2026-12-05

## Sources and legend

The repository has no requirements document. Each requirement below is taken from the header comment of the sketch named in its Source column. That comment states the problem the sketch answers. The requirement text is a summary of that comment and of the code. No issue tracker or README requirement exists. Lab handout PDFs were not read.

Status legend:

- **Implemented**: the code does what the requirement says, as far as static reading shows.
- **Partial**: some of the requirement is missing.
- **Not implemented**: described but missing from the code.
- **Unverified**: depends on hardware timing or power that static reading cannot show.

Verification: no sketch has an automated test. A hardware or Proteus check is not recorded in the repository.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Count packets with a 10 ms Timer1 interrupt and print the count every second | `Mid Term/Assisment/1a/1a.ino` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/1a/1a.ino` | None (no automated test) | Unverified |
| FR-02 | Count 566 ms windows, one count per 283 interrupts of 2 ms | `Mid Term/Assisment/1b/1b.ino` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/1b/1b.ino` | None (no automated test) | Unverified |
| FR-03 | Read a switch on pin 2, debounce it for 40 ms in software, and mirror the stable state on the pin 11 LED | `Mid Term/Assisment/2b/2b.ino` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/2b/2b.ino` | None (no automated test) | Implemented |
| FR-04 | Biohazard lab light: green when safe, red when hazardous. A press toggles them, and both are never on together | `Mid Term/Assisment/P3/P3.ino` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `Mid Term/Assisment/P3/P3.ino` | None (no automated test) | Implemented |
| FR-05 | Blink the pin 1 LED every 563 ms with a Timer0 compare interrupt | `Mid Term/Assisment/P4a/P4a.ino` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/P4a/P4a.ino` | None (no automated test) | Unverified |
| FR-06 | Blink the pin 3 LED every 542 ms with Timer1, and toggle the pin 10 and 11 LEDs on each falling edge of pin 2 | `Mid Term/Assisment/p4b/p4b.ino` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/p4b/p4b.ino` | None (no automated test) | Unverified |
| FR-07 | Toggle the pin 12 and pin 11 LEDs on each falling edge of the external interrupt on pin 2 | `Mid Term/Assisment/p4c/p4c.ino` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-hardware-timers-for-timing.md) | `Mid Term/Assisment/p4c/p4c.ino` | None (no automated test) | Implemented |
| FR-08 | Repeat a red LED cycle on pin 5: 24.566 s on, 4.563 s off, then power-down sleep for 4 s | `Mid Term/Assisment/p5a/5a.ino` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-lowpower-library-for-sleep.md) | `Mid Term/Assisment/p5a/5a.ino` | None (no automated test) | Implemented |
| FR-09 | Repeat a red LED cycle on pin 6: 12.567 s on, 4.537 s off, then idle for 8 s and power-down for 2 s | `Mid Term/Assisment/p5b/5b.ino` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-lowpower-library-for-sleep.md) | `Mid Term/Assisment/p5b/5b.ino` | None (no automated test) | Implemented |
| FR-10 | Traffic light: green 3 s on pin 12, yellow blinks four times at 0.5 s on pin 10, red 6 s on pin 8 | `Mid Term/Lab Task 2/Code/code2/code2.ino` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-hardware-timers-for-timing.md) | `Mid Term/Lab Task 2/Code/code2/code2.ino` | None (no automated test) | Unverified |
| FR-11 | Blink the pin 8 LED with 2 s on and 2 s off, using Timer0 polling | `Mid Term/Lab Task 2/Code/code1/code1.ino` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-hardware-timers-for-timing.md) | `Mid Term/Lab Task 2/Code/code1/code1.ino` | None (no automated test) | Unverified |
| FR-12 | Blink the built-in LED 1 s on and 1 s off, then power-down sleep for 8 s, and repeat | `Mid Term/Lab Task 3/Code2/code1/code1.ino` | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-lowpower-library-for-sleep.md) | `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 3/Code2/code3/code3.ino` | None (no automated test) | Implemented |
| FR-13 | Switch chase: light pins 2 to 7 one per second. A change on the pin 8 switch turns all off and restarts the chase | `Mid Term/Lab Task 3/Code2/Code2/Code2.ino` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `Mid Term/Lab Task 3/Code2/Code2/Code2.ino` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Timer constants match the stated board clock: 14 MHz in parts a and b, 16 MHz in the other timer sketches | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§11 RK-01](../architecture/11-risks-and-technical-debt.md), [ADR-0002](../adr/0002-arduino-c-sketches-on-avr-boards.md) | `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/1b/1b.ino`, `Mid Term/Assisment/P4a/P4a.ino` | None (no automated test) | Unverified |
| NFR-02 | Sleep sketches turn off the ADC and brown-out detector during power-down to save power | `Mid Term/Assisment/p5b/5b.ino` | [§8](../architecture/08-crosscutting-concepts.md), [§10 QS-03](../architecture/10-quality-requirements.md), [ADR-0005](../adr/0005-lowpower-library-for-sleep.md) | `Mid Term/Assisment/p5a/5a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino` | None (no automated test) | Unverified |
| NFR-03 | Each sketch states its problem and pins in a header comment | Inferred from code | [§10 QS-04](../architecture/10-quality-requirements.md) | `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/p4b/p4b.ino`, `Mid Term/Lab Task 3/Code2/Code2/Code2.ino` | None (no automated test) | Partial |

NFR-03 is partial. Eight of 14 sketches start with a header comment that states the problem (1a, 1b, 2b, P3, P4a, p4c, 5a, 5b). The other six have none (p4b, the two Lab Task 2 sketches, and the three Lab Task 3 sketches). The three paths in its Implementation column are examples of each case.

## Coverage summary

- Requirements: 16 (13 FR, 3 NFR).
- With automated tests: 0.
- Implemented: 7. Partial: 1 (NFR-03). Not implemented: 0. Unverified: 8.

## Gaps

Requirements without tests: all 16. No sketch has an automated test.

Requirements that cannot be checked by reading: FR-01, FR-02, FR-05, FR-06, FR-10, FR-11, NFR-01 and NFR-02. They depend on board clock, timer arithmetic or measured current. No recorded measurement exists.

Documented features missing from the code:

- Lab Task 1 and Lab Task 4 have handout PDFs only. No sketch exists for them in the repository, so no requirement is traced there.
- The lecture slides are not traced (out of scope).
- The P3 sketch relies on a hardware debounce that is not in the repository (see [§8](../architecture/08-crosscutting-concepts.md)).
- The Lab Task 3 switch chase reads pin 8 without a pull-up in code. The circuit needs an external resistor, which the repository does not show.
