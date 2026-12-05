---
status: accepted
date: 2026-07-04
decision-makers: project maintainers
---

# One folder per exercise, one sketch per folder

## Context and Problem Statement

The repository has 14 sketches under three course folders. There is no build manifest, no Makefile and no shared library folder. How should the exercises be laid out so each one can be opened and checked alone?

## Decision Drivers

* Each exercise is a standalone submission
* The Arduino IDE opens one sketch folder at a time
* The layout should match the course structure

## Considered Options

* One folder per exercise, one sketch per folder (chosen)
* One sketch folder with shared helpers
* PlatformIO or a Makefile

## Decision Outcome

Chosen option: "One folder per exercise, one sketch per folder", because the Arduino IDE opens one sketch folder at a time, and each exercise is a standalone submission (inferred).

### Consequences

* Good, because each exercise opens alone in the Arduino IDE.
* Good, because the layout matches how exercises are submitted (inferred).
* Bad, because helper code is copied between sketches (`delay_timer` in two sketches, the LowPower blink in two files).
* Bad, because folder and file names vary (`p5a` holds `5a.ino`, `P4a` holds `P4a.ino`). See RK-04 and RK-14 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

Each of the 14 `.ino` files sits in its own folder, and no build manifest exists (checked with `git ls-files`). Copies drift apart: a fix in one sketch may not reach the others.

## Pros and Cons of the Options

### One sketch folder with shared helpers

* Good, because `delay_timer` and the LowPower blink would be written once.
* Bad, because the Arduino IDE needs a library folder to share code, and each exercise would depend on the shared part.
* Neutral, because the repository does not say why this was not used. Each exercise is a standalone submission (inferred).

### PlatformIO or a Makefile

* Good, because builds are scripted and libraries are pinned.
* Bad, because it adds setup for the course, and it is not used here (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Mid Term/Assisment/1a/1a.ino`, `Mid Term/Lab Task 2/Code/code1/code1.ino`, `Mid Term/Lab Task 3/Code2/code1/code1.ino`, `Mid Term/Lab Task 3/Code2/Code2/Code2.ino`. The first commit that puts a sketch in its own folder is `229e35f` on 2026-07-04. The original reasoning was not recorded; points marked (inferred) are reconstructed.
