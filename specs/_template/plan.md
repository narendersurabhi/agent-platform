# Plan NNN: <Feature name>

Implements [spec.md](spec.md). Checked against [constitution](../constitution.md).

## Architecture
<!-- Diagram or description of the flow and where the change fits. -->

## Modules
| Module | Responsibility | Requirements |
|---|---|---|
| | | |

## Key decisions
<!-- Each decision with the alternative you rejected and why. -->

## Off-the-shelf options
<!-- Check current primary sources. Note the version, date, link, and maintenance trade-offs.
     Include options needing small code changes or an exception to existing constraints.
     State what would change and why the benefit is or is not worth it. For an experiment,
     pin the exact versions tested and explain how to switch back to the baseline. -->

## Constitution check
- [ ] I. Spec updated before code
- [ ] II. Every new ID has a test
- [ ] III. No IDs renumbered or reused
- [ ] IV. Safe defaults kept (auth on, no host fs/shell, no content in telemetry)
- [ ] V. Dependencies pinned in uv.lock
- [ ] VI. New stages emit spans, correlated logs and bounded-cardinality metrics, asserted in tests
- [ ] VII. Default tests stay offline
- [ ] VIII. No hook or test creates cloud resources

## Risks
