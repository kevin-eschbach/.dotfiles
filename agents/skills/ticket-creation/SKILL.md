---
name: ticket-creation
description: Synthesize tickets from a spec.
disable-model-invocation: true
---

# Ticket Creation
Break down a spec into a set of tickets.

## Process

**1. Gather Information**
If the user passed a reference to a spec, fetch it and read it and all linked sources. Else prompt the user to give you a spec first.

**2. Understand the codebase**
If not already done: explore the codebase and understand its current state. Ticket titles and descriptions should use the `GLOSSARY.md` vocabulary and respect ADRs in the areas they are touching.

**3. Vertical Slices**
Break down the work into vertical slices, small tickets with end-to-end verifiable behavior.
- Each slice cuts a narrow but complete path through every layer (schema, API, tests, UI).
- Each slice is verifiable on its own
- Each slice fits an a single fresh context window
- Any prefactoring should be done first

Exception: Refactors - Given a necessary refactor whose blast radius impacts a large part of the codebase

**4. Quiz the User**
Present the proposed breakdown as a list. For each vertical slice show:
- Title: short descriptive name
- Blocked by: (optional) which other slice must complete first
- New/Changed behavior: the end-to-end behavior this slice - when completed - delivers

Ask the user:
- Is the granularity right or too coarse/fine
- Are blocking edges valid? Are they truly gated by adjacent tickets?
- Should any tickets be merged or split?

**5. Write the tickets**
Write one markdown file per ticket in `.scratch/<NNN>-<spec-slug>/tickets/<MMM>-<ticket-slug>.md` where the user given slug was in `.scratch/<NNN>-<spec-slug>/SPEC.md`. Numbered from `000` in dependency imposed order: blockers first. Per ticket use the template below. If the spec does not exist at a path format like described before, create it there.

```markdown
# {Ticket title}

**Status**: {ready-for-agent | ready-for-human | blocked | ready-for-human-review | done}

**What to build**
The end-to-end behavior this ticket makes work. Describe it from the users perspective, not as a layer-by-layer implementation.

## Acceptance Criteria

- [ ] Criterion 1
...
- [ ] Criterion 2

## Blocked by (Optional)
A refrence list of blocking tickets.

## Sources and Info (Optional)
Is this affected by an ADR, some documentation, would this break backwards compatibility? All important information and if possible links to their sources belong here.
Only fill if this would not be obvious by writing or looking at the affected code.
```
