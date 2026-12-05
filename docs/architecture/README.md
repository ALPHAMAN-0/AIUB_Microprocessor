# Architecture (arc42)

This folder follows the arc42 template, one file per section. The repository is a collection of 14 Arduino sketches for microprocessor lab and assessment exercises. Each sketch is a standalone program for one AVR-class board. There is no shared code, no build script and no deployed service. The sketches use hardware timers, external interrupts, switch inputs, LEDs and sleep modes. Five ADRs record the main choices.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

The repository root also has an older `ARCHITECTURE.md`. It is not part of this set.
