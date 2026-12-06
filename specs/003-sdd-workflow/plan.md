# Plan 003: Spec-driven experiments and delivery

Implements [spec.md](spec.md) under the [constitution](../constitution.md).

- **FR-008:** Extend the existing offline branch-policy CLI with a lightweight artifact
  check. Use the shared script that Copier already ships. Keep the existing pytest
  requirement traceability check as the source of truth for requirement-to-test coverage.
- **FR-009:** Update the platform and Copier templates and PR checklist. Record experiment
  hypotheses and exit criteria separately from implementation commitments. Compare the
  result with the requirements before closing the change, and reopen tasks for any gaps.
- **Off-the-shelf:** [GitHub Spec Kit](https://github.github.com/spec-kit/how-to/existing-projects.html) provides clarify/analyze/converge and supports agent
  integrations and customization. An optional agent-side pilot could use a custom preset
  while retaining the existing local hooks, IDs, and Copier layout. [OpenSpec](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md) offers
  delta specs and strict validation, but making its archive authoritative would introduce
  a second artifact layout and require adapting traceability and the template. [Kiro](https://kiro.dev/docs/cli/v3/specs/) offers
  requirements/design/tasks, but adopting its workflow as the shared baseline would add a
  tool choice for contributors. For this change, adapt the existing workflow; no second
  source of truth or new dependency.
- **Constitution:** Preserve permanent IDs, protected main, existing local hooks, committed
  lockfile, offline verification, and opt-in template updates. No conventions or ADR change.
