---
name: spec-creation
description: Synthesize spec from current context.
disable-model-invocation: true
---

# Spec Creation

Use the current conversation, the codebase and available documentation and produce a spec. Synthesize from the informatin you already gathered. Do NOT interview the user.

1. Understand the current state of the codebase by exploring the repo. Use domain specific language defined in `GLOSSARY.md` and respect ADRs that affect areas you are touching.
2. Sketch out an overview of test entry point, to test the feature. Existing entry points are preferred over new ones. In terms of abstraction, use the highest entry point. Such that tests break when behavior breaks, not when minor implementation details brake. The fewer entry points, the better.
2.1. Check in with the user if those entry points match their expectation.
3. Write the spec using the template below. Write the spec to `.scratch/<NNN>-<spec-slug>/SPEC.md`. Search for the highest numbered spec and increment by one to find `<NNN>`, start with `000`. Create `.scratch` lazily.

```markdown
# {Descriptive Spec Name}

## Problem Statement
From a users perspective: A description of the problem that the user is facing.

## Solution
From a users perspective: A description of the solution.

## User Stories
An extensive list of user stories. Each user story should comply with the following format:

As {user type} I want {function}, so that {benefit}

This list should be complete in the sense of covering every aspect of the feature. Note: it might get very long.

## Implementation Decisions
A list of decision regard implementation details. Including:
- modules that will be built/affected
- interfaces that will be built/affected
- technical clarifications
- architectural decisions
- schema changes
- API contracts
- specific interactions
Exclude:
- Specific paths
- code snippets

## Testing Decisions
A list of decisions regarding testing that were made. Including:
- what makes a test a good test for this spec specific
- which modules will be tested
- what kind of tests

## Out of Scope
A listing of what is out of scope for this spec.

## Further Info
Any further notes or sources about the feature.
```
