> **This document is generated automatically. Do not edit.**

This directory contains the project's Architecture Decision Records (ADRs).

An ADR records a significant architectural decision, the context in which it
was made, the options considered, and the consequences of the chosen approach.

## When to create an ADR

Create an ADR when a decision:

- Has a significant effect on system architecture
- Introduces, replaces, or removes an important technology
- Changes data ownership or system boundaries
- Introduces long-term operational constraints
- Has meaningful security, reliability, performance, scalability, or cost implications
- Is expensive or difficult to reverse\

Do **not** create ADRs for:

- Routine implementation details
- Minor refactoring
- Coding style decisions
- Easily reversible local changes

## ADR lifecycle

```
Proposed
│
├── Accepted
│ │
│ ├── Superseded
│ └── Deprecated
│
└── Rejected
```


## Statuses

| Status | Meaning |
|---------|---------|
| Proposed | Under discussion |
| Accepted | Approved and should be followed |
| Rejected | Considered but not selected |
| Deprecated | Still valid historically but no longer recommended |
| Superseded | Replaced by a newer ADR |

## Naming

Use:

`NNNN-short-kebab-case-title.md`

Example:

`0001-use-postgresql-for-transactional-data.md`

ADR numbers are immutable.

## Decision records