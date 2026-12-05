# AIUB_Microprocessor docs

Last generated: 2026-12-05

This repository holds 14 Arduino sketches (.ino files) written as microprocessor lab and assessment exercises, plus course material (lab handouts, slides and Proteus simulation projects). These docs describe the sketches. They skip PDFs, images and slides.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, 12 sections, one file each |
| [adr/README.md](adr/README.md) | Architecture Decision Records: index, template and records 0001 to 0006 |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (FR and NFR rows linked to design, code and tests) |

## Docs as code

These rules apply to this repository.

- The docs live in this repository, next to the code they describe. They are Markdown files with Mermaid diagrams.
- A change to the code that changes behaviour, structure or setup changes the matching doc in the same pull request.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Mark it superseded and write a new one.
- Every new requirement gets a row in the traceability matrix.
- Paths written in backticks in the docs must exist in the repository.

## Notes outside this folder

The repository root already holds `ARCHITECTURE.md`, `CLAUDE.md` and several short note files (for example `Mid Term.md`). They were written before this docs set. This set does not edit or replace them. The root file `Instruction.md` is a prompt for a documentation tool. It is not project documentation and was not followed.
