# 4. Solution strategy

The repository solves each exercise with a short Arduino program. The main choices are below. Each choice links to its ADR.

| Area | Choice | Why (short) | ADR |
|------|--------|-------------|-----|
| Language and platform | Arduino C and C++ sketches on an 8-bit AVR board, with direct register access where timing matters | The course uses Arduino boards. Register code shows the timer hardware | [ADR-0002](../adr/0002-arduino-c-sketches-on-avr-boards.md) |
| Timing | Timer compare-match interrupts and timer counters, not `delay()`, for exact periods | Exact periods need the hardware timer. `delay()` blocks the loop | [ADR-0003](../adr/0003-hardware-timers-for-timing.md) |
| Sleep | Rocket Scream LowPower library calls for power-down and idle | Short calls, and the course sketches use them | [ADR-0005](../adr/0005-lowpower-library-for-sleep.md) |
| Simulation | Proteus project next to each lab's code | Runs the sketch without a board | [ADR-0004](../adr/0004-proteus-simulation-projects.md) |
| Layout | One folder per exercise, one sketch per folder, no shared build | Each exercise opens alone in the IDE | [ADR-0006](../adr/0006-one-folder-per-exercise-sketch.md) |
| Decision log | Numbered ADRs in `docs/adr/` | Records why the choices were made | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

Quality goals are met in two ways. Timer arithmetic is written in the comments, so a reader can check each interval. Sleep sketches turn off the ADC and brown-out detector during power-down. Section 10 lists the quality scenarios.
