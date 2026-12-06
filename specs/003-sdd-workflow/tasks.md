# Tasks 003: Spec-driven experiments and delivery

- [x] T001 Add offline tests for analysis, readiness, and rendered experiment guidance (FR-008, FR-009).
- [x] T002 Implement structural analysis and integrate it with readiness (FR-008).
- [x] T003 Update workflow docs, templates and PR evidence checklist (FR-009).
- [x] T004 Verify requirements against local gates and the rendered service; record evidence (FR-008, FR-009).

## Acceptance evidence

- FR-008: offline branch-policy tests cover draft tasks, unresolved clarifications,
  ignored comments and readiness; `--analyze` and `--ready` pass on this feature branch.
- FR-009: the platform and freshly rendered service both expose the experiment fields
  and PR evidence checklist. The full offline suite passed (70 tests), including
  the rendered service's own tests, lint, traceability, layer and contract checks.
