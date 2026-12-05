---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down, so the reasons behind the current design are hard to recover. The reasons appear only in sketch comments and in the root notes. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Records must stay in the repository, next to the sketches they describe
* Records must be plain text that a reviewer can read in a diff
* Each record must keep the options and the trade-offs, not only the result

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs (the format of the 2026-12-05 record, now replaced)
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

The records are in `docs/04-adr/`, and the [ADR index](README.md) lists every record. A reviewer checks that each record has the MADR sections and is listed in the index. A change to the architecture is expected to add a record in the same commit (or pull request) (inferred practice, see [the Docs as Code guide](../01-docs-as-code/README.md)).

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because each record is short.
* Bad, because the format has no options section, so the alternatives are easy to lose.

### Wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not reviewed with the code and can drift from the sketches (inferred).

### No written records

* Good, because nothing extra to maintain.
* Bad, because the reasons for each choice are lost when the people who made them leave (inferred).

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The decision to keep records was first recorded in git commit `3c67374` on 2026-12-05. The record was converted to MADR on 2026-12-06. The other records are in the [ADR index](README.md). MADR: https://adr.github.io/madr/
