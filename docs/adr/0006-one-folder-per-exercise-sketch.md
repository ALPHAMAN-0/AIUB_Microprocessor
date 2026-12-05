# ADR-0006: One folder per exercise, one sketch per folder

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository has 14 sketches under three course folders. There is no build manifest, no Makefile and no shared library folder. The root notes describe the layout as one folder per exercise, with the sketch named after the folder. Each sketch is an independent program for one problem.

## Decision
Each exercise gets its own folder. The folder holds one .ino sketch, usually named after the folder, and the sketches share no code through the repository.

## Alternatives Considered
### Alternative 1: One sketch folder with shared helpers
- **Pros**: `delay_timer` and the LowPower blink would be written once.
- **Cons**: The Arduino IDE needs a library folder to share code. Each exercise would depend on the shared part.
- **Why not**: The repository does not say. Each exercise is a standalone submission (inferred).

### Alternative 2: PlatformIO or a Makefile
- **Pros**: Scripted builds and pinned libraries.
- **Cons**: Extra setup for the course. Not used here.
- **Why not**: Not in the repository (inferred).

## Consequences
### Positive
- Each exercise opens alone in the Arduino IDE.
- The layout matches how exercises are submitted (inferred).

### Negative
- Helper code is copied between sketches (`delay_timer` in two sketches, the LowPower blink in two files).
- Folder and file names vary (p5a holds 5a.ino, P4a holds P4a.ino). See [RK-04](../architecture/11-risks-and-technical-debt.md) and [RK-14](../architecture/11-risks-and-technical-debt.md).

### Risks
- Copies drift apart. A fix in one sketch may not reach the others.
