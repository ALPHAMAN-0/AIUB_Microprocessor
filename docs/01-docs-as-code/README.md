# Docs as Code: how this documentation is maintained

This documentation is treated like code. It lives in this repository next to the sketches it describes, is written in Markdown with Mermaid diagrams, is versioned by git, and changes in the same commit (or pull request) as the code change.

## Principles

1. **Same repository, same change.** A code change that changes behaviour, structure or a decision updates the docs in the same commit (or pull request).
2. **Plain text only.** Markdown for text, Mermaid for diagrams. No Word files and no images of diagrams that cannot be edited.
3. **Single source of truth.** Each fact lives in one place and is linked from elsewhere. Diagrams live in `03-c4-model/`; arc42 links to them.
4. **Decisions are history.** An accepted ADR is never rewritten. A new decision supersedes it.
5. **Traceable requirements.** Every requirement has an ID in the RTM, and that ID never changes or gets reused.
6. **Reviewed like code.** Docs changes get the same review as code changes.
7. **Truthful and current.** Docs describe the code as it is. Anything inferred is marked `(inferred)`. Outdated docs are a bug.
8. **No secrets, no personal data.** Docs name environment variables and never their values. Docs use roles, not names.

## Where things live

| Folder | Pillar | Contents |
|--------|--------|----------|
| [02-arc42](../02-arc42/README.md) | arc42 | The full architecture, 12 sections |
| [03-c4-model](../03-c4-model/README.md) | C4 model | System context, container, component, code and deployment diagrams |
| [04-adr](../04-adr/README.md) | ADR (MADR) | One file per architectural decision |
| [05-rtm](../05-rtm/README.md) | RTM | Requirements traceability matrix |

## When code changes, update the docs

| Change in the code | Update |
|--------------------|--------|
| New sketch or new exercise folder | RTM: new row. C4 Level 2 and Level 3. arc42 §5. |
| Changed behaviour of a sketch | RTM: Implementation and Status. arc42 §6 if the flow changes. |
| New or changed test | RTM: Verification column. (The repository has no tests today.) |
| New library, board or tool | New ADR. arc42 §2 and §4. C4 Level 2. |
| Change to a timer value or a clock assumption | arc42 §8 timing. arc42 §11 if the assumption changes. ADR-0003 if the approach changes. |
| New or changed sleep call or library version | arc42 §7 and §8. ADR-0005. |
| Pin change | arc42 §7 pin table. C4 Level 3 if a component changes. |
| New simulation project | arc42 §7 simulation note. ADR-0004 if the layout changes. |
| New folder layout or naming rule | ADR-0006. arc42 §2 conventions. |
| New risk or shortcut taken | arc42 §11. |
| New domain term | arc42 §12 glossary. |

## Workflow

1. Change the sketch and the affected docs (table above) in the same commit, or the same pull request.
2. For an architectural decision, copy [template.md](../04-adr/template.md) to the next free number and set `status: proposed`.
3. Check the diff. Check that every path in backticks in the RTM exists.
4. When the change is accepted, set the ADR to `accepted`, and add its row to the [ADR index](../04-adr/README.md) and to [arc42 §9](../02-arc42/09-architecture-decisions.md).

The owner commits straight to the main branch. Where the change is large, use a pull request so the review step still happens.

## Writing an ADR

- Write one when a decision is hard to reverse, affects structure or quality, or someone will later ask "why did we do it this way?".
- File name: `NNNN-short-title-in-kebab-case.md`, next free number, never reused.
- Use the MADR template. Keep it readable in about two minutes.
- Status flow: `proposed` → `accepted` (or `rejected`) → later `deprecated` or `superseded by ADR-NNNN`.
- Never edit the content of an accepted ADR. Write a new one and mark the old one superseded.

## Updating the RTM

- New requirement → new row with the next free `FR-` or `NFR-` number.
- Fill Design (arc42 or ADR link), Implementation (source paths) and Verification (test paths, or the words None (no automated test)).
- Status: `Implemented`, `Partial`, `Not implemented`, `Unverified` or `Removed`.
- Update the coverage summary and the gaps list.

## Diagrams

- Mermaid code blocks only, so diagrams render on GitHub and diff in reviews.
- Follow the notation in [the C4 README](../03-c4-model/README.md): every box has a name, type, technology and one-line responsibility; every arrow has a label.
- Use the same names for the same things in every diagram and page.

## Style guide

- Plain English, short sentences, present tense.
- Relative links between docs files. Repository paths in backticks.
- Mark anything not confirmed by code or a document as `(inferred)`.
- No secrets, personal names, private emails or phone numbers, and no student or ID numbers. Use roles.
- If a section does not apply, write `Not applicable:` and the reason.

## Review checklist

- [ ] Docs affected by the change are updated (see the table above).
- [ ] A new decision has a new ADR; no accepted ADR was rewritten.
- [ ] New or changed requirements are in the RTM with code and test paths.
- [ ] Diagrams still match the code; names are consistent.
- [ ] All links work and all paths in the RTM exist.
- [ ] No secrets or personal data.

## Automated checks

Not set up in this repository. The repository has no CI workflow and no test or lint scripts. Optional tools that fit this setup:

| Check | Tool | Command |
|-------|------|---------|
| Markdown style | markdownlint-cli2 | `npx markdownlint-cli2 "docs/**/*.md"` |
| Broken links | lychee | `lychee docs/` |
| Diagram syntax | mermaid-cli | `npx -p @mermaid-js/mermaid-cli mmdc -i <file>.md -o <out>.md` |
| Leaked secrets | gitleaks | `gitleaks dir docs` |
