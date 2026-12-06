# Working in agent-platform

Read [the constitution](specs/constitution.md) and [the spec workflow](specs/README.md)
before editing. Keep one feature per spec branch and leave checked-in contracts and
cross-service conventions alone unless the change calls for them.

Treat framework evaluations and integrations as experiments. Define the hypothesis,
baseline, versions, and decision criteria before implementing. Research current
off-the-shelf options using primary sources. Do not rule out a better-maintained option
just because adoption needs a small code change or a change to a project constraint.
Call out the exception and its trade-offs rather than silently changing the constraint.

Use the existing spec, plan and task files. Run the analysis check before implementation,
write requirement-tagged tests, then reconcile the completed change and its evidence
against the spec. Follow the local hooks and readiness check before opening a PR.
Keep the conclusion of a spike separate from approval to ship or deploy it.
