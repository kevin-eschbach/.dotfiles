---
name: domain-modeling
description: Build and hone a projects domain model. Use when discussion codebase terminology and writing/editing GlOSSARY.md or an ADR.
disable-model-invocation: true
---

# Domain Modeling

Actively build and clarify the projects domain model as you design. Actively challenge terminology, write the glossary and decisions the mere moment the become clear. This skill is for actively changing the model instead of just consuming/reading it.

## File Structure

The projects repo stores its domain context in the following file structure:
```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-slug.md
│       └── 0002-slug.md
└── ...
```

Create those structures (directories and files) lazily when needed.

## Domain Modeling Session

**Challenge against the Glossary**:
When a user uses a term that conflicts with language in `GLOSSARY.md`, call it out.

**Sharpen used language**:
When the user uses vague terms, propose a descriptive canonical term.
If the proposed term is not yet in `GLOSSARY.md` add it after user confirmation.

**Stress-test concrete scenarios**:
When domain relationships are discussed, stress-test them with concrete scenarios.
Invented scenarios should probe edge cases and enforce precies boundaries between concepts.

**Cross-reference and validate against code**:
When the user states how something works, check if the code agrees or not. If there is a conflict, call it out to clarify.

**Update GLOSSARY.md**
When a term is resolved, update `GLOSSARY.md` directly. Don`t batch the updates: capture them as they appear. Use the format in [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md).

**Only offer ADRs when needed**:
Only offer to create an ADR when all of the following statement evaluate as true:
1. Hard to reverse: the cost of reversing the decision later on is
2. Surprising without context: when looking at the code an independent reader will ask: "why was it done like this?"
3. The result of a trade-off: valid alternatives exist and one was picked for a specific reason

Use the format in [ADR-FORMAT.md](./ADR-FORMAT.md).
