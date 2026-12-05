# Architecture (arc42)

This folder follows the arc42 template, one file per section. The repository is a collection of 14 Arduino sketches for microprocessor lab and assessment exercises. Each sketch is a standalone program for one 8-bit AVR board. There is no shared code, no build script and no deployed service. The sketches use hardware timers, external interrupts, switch inputs, LEDs and sleep modes. Four ADRs record the main choices, and ADR-0001 records the decision to keep the records.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the sketches do, the four groups, and the three quality goals |
| 2 | [Architecture constraints](02-architecture-constraints.md) | AVR target, Arduino C and C++, the LowPower library, no build system, no tests |
| 3 | [Context and scope](03-context-and-scope.md) | The student, the board, the pins and the tools around the sketches |
| 4 | [Solution strategy](04-solution-strategy.md) | Register-level timers, LowPower calls, Proteus projects, one folder per sketch |
| 5 | [Building block view](05-building-block-view.md) | The folders, the sketch groups and each sketch with its source path |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: the timer counter, the interlock, the power-down cycle, the traffic light |
| 7 | [Deployment view](07-deployment-view.md) | Build and upload by hand, the pins used, no hosting |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Timing, interrupts, input handling, power, configuration, testing |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The ADR list with status and date |
| 10 | [Quality requirements](10-quality-requirements.md) | Timing, low power and readability scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Clock assumptions, unpinned library, personal data in files, missing tests |
| 12 | [Glossary](12-glossary.md) | Timer, interrupt, debounce and board terms used in the sketches |

## Quick tour

For a ten-minute overview, read §1, §3, §4 and §5. The diagrams are in [the C4 model](../03-c4-model/README.md).

**Evidence:** `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 2/Code/code2/code2.ino`
