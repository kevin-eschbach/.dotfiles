---
name: domain-modeling
description: Build and hone a projects domain model. Use when discussion codebase terminology and writing/editing GlOSSARY.md or an ADR.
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
