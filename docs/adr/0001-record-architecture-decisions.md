# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The decision to keep records is new in this docs set. The date above is the date the records were written.

## Context
The repository has five other decisions that shape its sketches: the platform, timer use, simulation, sleep library and folder layout. None of them is written down. The reasons appear only in sketch comments and in the root notes (`ARCHITECTURE.md`, `CLAUDE.md`). Future changes need a place to record why a choice was made.

## Decision
We record each architecture decision as a numbered ADR in `docs/adr/`, in the Nygard format. Accepted ADRs are not rewritten. A changed decision gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions in the README only
- **Pros**: One file to read. Nothing extra to maintain.
- **Cons**: No history. Each change overwrites the reason for the last one.
- **Why not**: The README describes the repository. It does not keep the reasons for past choices (inferred).

### Alternative 2: Keep decisions in an external wiki
- **Pros**: Easy to edit in a browser.
- **Cons**: Not in the repository, so it is not reviewed with the code. It can drift from the sketches.
- **Why not**: The repository is public and the docs must change with the code (inferred).

## Consequences
### Positive
- Each choice can be read and challenged in one place.
- New decisions have a fixed format and number.

### Negative
- Each decision needs a short file. Adds upkeep.

### Risks
- Backfilled ADRs have `unknown` dates. They may not match the original reasons.
