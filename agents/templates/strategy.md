# Strategy — <stack.name>

<!--
Written by Ideas into the hub (<hub.strategy_file>), in language.artifacts, on the first feature of a stack whose
hub has no strategy, with the product owner; kept current after that. It says how the product is built and why,
not what one feature does: features live in PRDs (<hub.prds_dir>), decisions in <hub.decisions_file> or
<hub.decisions_dir>. Ideas reads it with the scope, the PRDs, the decisions and the backlog before asking anything.
-->

- **Updated:** YYYY-MM-DD
- **Status:** active | paused | superseded
- **Audience:** <who reads it: the team, the product owner, stakeholders>

## General approach

The few rules the product is built by, numbered, each with the decision behind it where there is one.

1. **<rule>** — <what it means in practice>. See ADR-NNN.
2. ...

## Philosophy

How the product grows: its layers or stages, what each one solves and when it arrives.

| Layer | What it solves | When |
| --- | --- | --- |
| <layer> | <problem> | <the condition or date that brings it> |

## Design principles

Numbered. Each one is a choice, with the reason and what it rules out.

1. **<principle>** — <why, and what it rules out>.
2. ...

## Strategic risks

| Risk | Mitigation |
| --- | --- |
| <risk> | <what reduces it, and when it is checked> |

## What we do not do (for now)

- **<what>** — <why not now, and what would change that>.

## Related artifacts

| Document | Purpose |
| --- | --- |
| `<hub.scope_file>` | Context, vision, objectives, KPIs and phases |
| `<hub.decisions_file>` or `<hub.decisions_dir>` | Architecture and product decisions |
| `<hub.prds_dir>` | One PRD per feature |
| `<hub.backlog_file>` | The backlog |

## Change history

Appended, never rewritten.

| Date | Section | Change | Reason |
| --- | --- | --- | --- |
| YYYY-MM-DD | All | Created | <the first feature, `<slug>`> |
