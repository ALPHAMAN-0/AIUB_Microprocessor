---
status: accepted
date: 2026-07-03
decision-makers: project maintainers
---

# Keep Proteus simulation projects next to the code

## Context and Problem Statement

The assessment and lab folders hold Labcenter Proteus project files (`.pdsprj`), backup files (`.pdsbak`) and workspace files. How should the simulation projects be placed so a sketch can be checked without a board?

## Decision Drivers

* A sketch should be checkable without the board and its parts
* The project should be easy to find next to the sketch it simulates

## Considered Options

* Proteus project per simulated exercise, at the lab folder level (chosen)
* Real hardware only
* Web simulators such as Wokwi or Tinkercad

## Decision Outcome

Chosen option: "Proteus project per simulated exercise, at the lab folder level", because the same layout appears in the assessment and lab folders, and simulation lets a sketch be checked without the board.

### Consequences

* Good, because a sketch can be checked without a board.
* Good, because the project and the sketch sit together.
* Bad, because Proteus project files are binary-like and cannot be reviewed as text.
* Bad, because backup and workspace files pile up in the folders.
* Bad, because some workspace file names contain a machine name and a user account name. This is personal data (see RK-12 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

The `.pdsprj` files sit at the lab folder level, for example `Mid Term/Lab Task 2/code1Simulation.pdsprj` and `Mid Term/Lab Task 3/6_LED.pdsprj`. A simulation may not match real switch bounce or real timer behaviour, so a board check is still needed for timing.

## Pros and Cons of the Options

### Real hardware only

* Good, because timing and switch bounce are real.
* Bad, because every check needs the board and the parts.

### Web simulators such as Wokwi or Tinkercad

* Good, because they run in a browser and share easily.
* Neutral, because they are not used in this repository (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Mid Term/Lab Task 2/code1Simulation.pdsprj`, `Mid Term/Lab Task 3/6_LED.pdsprj`, `Mid Term/Assisment/`. The first `.pdsprj` file in git history was added on 2026-07-03 (commit `e34efcb`). The original reasoning was not recorded; points marked (inferred) are reconstructed.
