# ADR-0004: Proteus simulation projects next to the code

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The assessment and lab folders hold Labcenter Proteus project files (.pdsprj), backup files (.pdsbak) and workspace files (.workspace). The same layout appears in `Mid Term/Assisment/`, `Mid Term/Lab Task 2/` and `Mid Term/Lab Task 3/`. The project files sit at the lab folder level, beside the code folders. The sketches can be run in simulation without a board.

## Decision
We keep one Proteus project per simulated exercise, placed at the lab folder level next to the code folder that holds the sketch. Example: `Mid Term/Lab Task 2/code1Simulation.pdsprj`.

## Alternatives Considered
### Alternative 1: Real hardware only
- **Pros**: Real timing and real switch bounce.
- **Cons**: Needs the board and parts for every check.
- **Why not**: The repository does not say. Simulation is the shared method in these folders (inferred).

### Alternative 2: Web simulators such as Wokwi or Tinkercad
- **Pros**: Runs in a browser. Shares easily.
- **Cons**: Not used in this repository.
- **Why not**: Not in the repository (inferred).

## Consequences
### Positive
- A sketch can be checked without a board.
- The project and the sketch sit together.

### Negative
- Proteus project files are binary-like and cannot be reviewed as text.
- Backup and workspace files pile up in the folders.
- Some workspace file names contain a machine name and an account name. This is personal data (see [RK-12](../architecture/11-risks-and-technical-debt.md)).

### Risks
- A simulation may not match real switch bounce or real timer behaviour.
