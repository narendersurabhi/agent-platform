# Spec 003: Spec-driven experiments and delivery

| | |
|---|---|
| **Status** | Implemented |
| **Created** | 2026-12-06 |
| **Plan** | [plan.md](plan.md) · **Tasks** [tasks.md](tasks.md) |

## Summary

Make the existing spec workflow useful for experiments as well as changes that ship.
Add a consistency check before implementation and require a final comparison of the
implementation and its test evidence against the spec.

## Out of scope

New runtime dependencies, hosted CI, rewriting previous specs, deploying infrastructure,
or changing sibling repositories. Shared infrastructure keeps its reserved spec 002.

## Functional requirements

### FR-008: Analyze a feature spec before implementation

- **Given** a feature with its three spec files, **when** branch policy is run with
  `--analyze`, **then** it rejects unresolved clarification markers outside Markdown
  comments and a task file with no checklist. Unchecked tasks are allowed at this stage.
- **Given** the same feature, **when** branch policy is run with `--ready`, **then** it
  applies those checks and rejects any unfinished tasks. Normal development checks are
  unchanged.

### FR-009: Capture experiment decisions and verification

- **Given** the platform's templates or a fresh Copier-rendered service,
  **when** someone starts an experiment or prepares a PR, **then** the templates prompt for
  a hypothesis, versions, baseline, decision criteria, current off-the-shelf options and
  integration trade-offs, plus acceptance evidence or remaining gaps.
