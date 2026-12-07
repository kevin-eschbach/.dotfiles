# ADR Format
ADRs live in `docs/adr/`. They use 3 digit sequential numbering: `0001-slug.md`, `0002-slug.md`, ...
Create the `docs/adr` dir lazily when needed.

## Template
```markdown
# {short title, representative of solved problem and found solution}

## Context and Problem Statement
{Describe the context and problem statement. Make the scope of the decision explicit, for instance, by calling out or pointing at structural architecture elements (components, connectors, ...).}

## Decision Outcome
Decision:{Short description of what was decided}, because {brief justification}
```
An ADR can be short. Its value is coming from recording the decision, not from recording the why or how the decision was made.

## Optional Sections
Only include when they add value. Mostly not needed.
- Considered Options
- Consequences


## Decisions change
The code is imperative to behavior and stays the single source of truth for it. ADRs record why behavior exists. When the code diverges from the decision of an ADR, write a new ADR for it and list the old approad in its `Considered Options` section: describe what we did before and why we dropped it. Then delete the old ADR.

## Numbering
Scan `docs/adr/` for the highest exisiting number and increment it by one.

## When to offer ADR creation
Only offer when all of the following statements are true:
1. Hard to reverse: the cost of reversing the decision later on is
2. Surprising without context: when looking at the code an independent reader will ask: "why was it done like this?"
3. The result of a trade-off: valid alternatives exist and one was picked for a specific reason
