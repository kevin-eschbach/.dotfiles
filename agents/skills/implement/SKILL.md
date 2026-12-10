---
name: implement
description: Implement a ticket
disable-model-invocation: true
---
# Implement

Implement the work described in the referenced ticket.

Fetch the ticket from `.scratch/<NNN>-<spec-slug>/tickets/<MMM>-<ticket-slug>.md`. Only work on it if it is `ready-for-agent` otherwise report a reason why this ticket is not actionable for you.
Note: Do not refer to ticket IDs in Code or Documentation. Tickets are not part of the code base.

During implementation run typechecking and single (file) tests regularly and the full test suite in the end.
Make sure to stick to the `GLOSSARY.md` when naming variables and writing documentation.
Also respect any ADRs that cover the region you are touching.
Implement the ticket with test-driven development.

Once done do a code review on your work. Apply any fixes on top.
For the code review spawn two parallel sub-agents:
1. Standards: The agents checks if the code conforms the coding standards of this repo and general best practices.
2. Spec: The agent check if the code implements the originating specification. Fetch the ticket and the corresponding `SPEC.md` first.
Both agents are spawned with a fresh context window.


## Test-Driven Development
TDD is a red green loop for test results.
Test verify behavior not implementation details: Code changes; tests should not
A good tests ready like specification (user can do x), it survives a refactor because its success or fail does not depend on internal structure.

Test entry-points are at public boundaries, the interface where one observes behavior.
Tests live a these boundaries and never against internals.
Only test pre-agreed entry points: Before writing any test, write down the entry points and get user confirmation.

### TDD Loop
- Red then Green: Write failing tests first, then only enough code to pass it.
- One slice at a time: One entry point, one test, one small implementation per cycle.
- Refactoring is not part of the loop. This is done with review.

### TDD Anti Patterns
- Implementation-coupled: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- Tautological: the assertion recomputes the expected value the way the code does (expect(add(a, b)).toBe(a + b), a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- Horizontal slicing: writing all tests first, then all implementation. Bulk tests verify imagined behavior: you test the shape of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in vertical slices instead: one test → one implementation → repeat, each test a tracer bullet that responds to what the last cycle taught you.
