# 8. Crosscutting concepts

## Timing

Timer sketches set the prescaler and compare value in registers. The comments show the arithmetic.

- Part a of the biscuit counter: prescaler 8, compare value 17499, 14 MHz clock, period 10 ms (`Mid Term/Assisment/1a/1a.ino`).
- Part b: prescaler 8, compare value 3499 gives 2 ms. 283 of those give 566 ms (`Mid Term/Assisment/1b/1b.ino`).
- P4a: prescaler 1024, compare value 18 gives 1.216 ms per interrupt. 463 of those give 563 ms (`Mid Term/Assisment/P4a/P4a.ino`).
- p4b: prescaler 1024, compare value 8468 gives 542 ms (`Mid Term/Assisment/p4b/p4b.ino`).
- Polled helpers (`delay_timer`) count Timer0 steps of about 1 ms (`Mid Term/Lab Task 2/Code/code1/code1.ino`).

Other sketches use `delay()`. The `millis()` function runs on Timer0 by default. Sketches that write to Timer0 registers change its prescaler, which affects `millis()`, `delay()` and PWM on pins 5 and 6. See [section 11](11-risks-and-technical-debt.md).

## Interrupts and shared data

- Counters shared with an interrupt are declared `volatile` (for example `packetCount_a` in `Mid Term/Assisment/1a/1a.ino`).
- Some sketches disable interrupts while they set up timers (`noInterrupts()` and `interrupts()`, or `cli()` and `sei()` in `Mid Term/Assisment/p4b/p4b.ino`).
- The main loop reads 32-bit counters without disabling interrupts. See [section 11](11-risks-and-technical-debt.md).

## Input handling

- Switches use internal pull-up resistors (`INPUT_PULLUP`) and are wired to ground when pressed. The active state is LOW.
- `Mid Term/Assisment/2b/2b.ino` debounces in software with a 40 ms window.
- `Mid Term/Assisment/P3/P3.ino` assumes the switch is already debounced in hardware, as its comment says. No hardware debounce is in the repository.
- `Mid Term/Lab Task 3/Code2/Code2/Code2.ino` sets pin 8 to plain INPUT with no pull-up. An external resistor is needed (inferred).

## Output

- LEDs are driven with `digitalWrite`, or directly through the port registers in the interrupt sketches.
- Serial output uses `Serial.begin(9600)` in `Mid Term/Assisment/1a/1a.ino` and `Mid Term/Assisment/1b/1b.ino`. Both sketches then change the UART registers to fix the baud rate for their clock.

## Power management

- Sleep sketches call the LowPower library: `powerDown` with ADC and brown-out detector off (`Mid Term/Assisment/p5a/5a.ino`), and `idle` with unused peripherals off (`Mid Term/Assisment/p5b/5b.ino`).
- The power numbers in the comments are the author's bench readings. They are not reproduced in the repository's tests.

## Persistence, logging, security

- Persistence: Not applicable: state lives in RAM and is lost at power-off.
- Logging: only the Serial prints in the two biscuit counter sketches. No log files.
- Security and authentication: Not applicable: no network, no users, no stored secrets.
- Internationalisation: Not applicable: one language (English) in the comments and output text.

## Error handling and validation

Not applicable: the sketches have no error paths. Inputs are read as digital levels only. No input is validated beyond the debounce logic in `Mid Term/Assisment/2b/2b.ino`.

## Configuration

Pins and timing values are constants at the top of each sketch (`#define` or `const`). No configuration file exists.

## Testing

No automated tests exist. Checks are done by hand on a board or in Proteus, as the comments describe. See [requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
