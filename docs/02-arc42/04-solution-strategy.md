# 4. Solution strategy

Each exercise is a short Arduino program. The main choices are below, and each one links to its ADR.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Language and platform | Arduino C and C++ sketches on an 8-bit AVR board, with direct register access where timing matters | [ADR-0002](../04-adr/0002-arduino-c-sketches-on-avr-boards.md) |
| Exact periods (quality goal 1) | Timer compare-match interrupts and timer counters, not `delay()` | [ADR-0003](../04-adr/0003-hardware-timers-for-timing.md) |
| Low power (quality goal 2) | LowPower library calls for power-down and idle | [ADR-0005](../04-adr/0005-lowpower-library-for-sleep.md) |
| Simulation without a board | One Proteus project next to each lab's code | [ADR-0004](../04-adr/0004-proteus-simulation-projects.md) |
| Easy to open and check (quality goal 3) | One folder per exercise, one sketch per folder, no shared build | [ADR-0006](../04-adr/0006-one-folder-per-exercise-sketch.md) |
| Record of decisions | Numbered MADR records in `docs/04-adr/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

## Decomposition

The repository is not split into modules. It is split into exercise folders, and each sketch is its own program. Sharing code is not part of the strategy: the two helpers and two sleep blinks that appear twice are copies (see [section 11](11-risks-and-technical-debt.md)).

## Quality goals

Timer arithmetic is written in the comments, so a reader can check each interval. Sleep sketches turn off the ADC and the brown-out detector during power-down. Section 10 lists the quality scenarios.

## Deployment approach

Each sketch is compiled and uploaded by hand with the Arduino IDE. See [section 7](07-deployment-view.md).

**Evidence:** `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Assisment/p5b/5b.ino`, `Mid Term/Assisment/P4a/P4a.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `docs/04-adr/0001-use-markdown-architectural-decision-records.md`
