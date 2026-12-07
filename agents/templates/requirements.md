# Requirements — <phase or feature>

<!--
Written by Ideas into the hub (<hub.requirements_dir>/<phase or feature>/requirements.md), in language.artifacts,
from the PRD of every feature of that phase, beside use-cases.md and user-stories.md. Ids are unique in the
project and never renumbered: epics E-nn and their requirements R-nn-mm; the PRD lists the ids it covers. Say what
must be true, not how to build it.
-->

- **Date:** YYYY-MM-DD
- **Status:** draft | ready | closed
- **Sources:** <the features it comes from, by `<slug>`; the scope's phase; the discovery notes and decisions it
  rests on>
- **Artifacts:** `use-cases.md` (UC-nn to UC-nn), `user-stories.md` (HU-nn to HU-nn)

> <What this phase or feature delivers, in one or two lines.>

## Epic index

| ID | Epic | Problem it solves | Strategy |
| --- | --- | --- | --- |
| E-01 | <epic> | <the pain of the scope's AS-IS it removes> | <the rule or principle of the strategy, or "—"> |

## E-01 — <epic>

**Objective:** <what the system does for its users once the epic is done>

### Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| R-01-01 | The system must <requirement>. | high · medium · low |

### Business rules

- <a rule the domain imposes, true on every screen and in every API>

## Open questions that block or condition these requirements

| Question | Impact |
| --- | --- |
| P-NNN — <the question, from `<hub.open_questions_file>`> | <the requirement it conditions, and what is assumed meanwhile> |
