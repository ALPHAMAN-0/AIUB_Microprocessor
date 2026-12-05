# AIUB_Microprocessor: documentation

This repository holds 14 Arduino sketches (`.ino` files) for the microprocessor lab and assessment exercises, plus course material (lab handouts, slides and Proteus simulation projects). The sketches run on an 8-bit AVR board. The docs describe the sketches and their decisions. They do not cover the PDFs, images or slides in depth.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change a sketch | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running a sketch on a board | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

Outside this folder, the repository root has older notes that this set does not replace:

- [ARCHITECTURE.md](../ARCHITECTURE.md): the earlier architecture notes (outside this set).
- [README.md](../README.md): a short root description with a diagram.
- Lab handouts (PDF): [LAB 1](../Mid%20Term/Lab%20Task%201/LAB%201.pdf), [Lab 4](../Mid%20Term/Lab%20Task%204/Lab%204.pdf). The handouts for Lab 2 and Lab 3 are in their lab folders.

This folder itself holds only the files described above.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `3c67374` | Migrated from the 2026-12-05 layout to the five pillars. Facts re-checked against the sketches at this commit. |
| 2026-12-05 | `3c67374` | First generated set (older layout). |
