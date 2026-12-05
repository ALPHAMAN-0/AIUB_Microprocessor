# Architecture Decision Records

This folder records the significant technical decisions of the sketch collection in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. An accepted ADR is never rewritten. To change a decision, write a new ADR and mark the old one `superseded by ADR-NNNN`. The blank form is in [template.md](template.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-arduino-c-sketches-on-avr-boards.md) | Write the exercises as Arduino C and C++ sketches for AVR boards | accepted | 2026-07-03 |
| [0003](0003-hardware-timers-for-timing.md) | Use hardware timers and interrupts for exact periods | accepted | 2026-07-09 |
| [0004](0004-proteus-simulation-projects.md) | Keep Proteus simulation projects next to the code | accepted | 2026-07-03 |
| [0005](0005-lowpower-library-for-sleep.md) | Use the LowPower library for sleep modes | accepted | 2026-07-04 |
| [0006](0006-one-folder-per-exercise-sketch.md) | One folder per exercise, one sketch per folder | accepted | 2026-07-04 |

The dates of 0002 to 0006 are the earliest git evidence of each decision, not the day the record was written (2026-12-05). Their reasoning was not recorded, so points marked (inferred) are reconstructed from the code.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
