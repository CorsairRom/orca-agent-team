# Use cases — <phase or feature>

<!--
Written by Ideas into the hub (<hub.requirements_dir>/<phase or feature>/use-cases.md), in language.artifacts,
from the PRD of every feature of that phase, beside requirements.md and user-stories.md. One UC-nn per use case,
unique in the project and never renumbered; the PRD lists the ids it covers. Say what the actors and the system
do, not how the system is built.
-->

## Use case index

| ID | Use case | Primary actor | Problem it solves |
| --- | --- | --- | --- |
| UC-01 | <use case> | <role> | <the pain it removes> |

## UC-01 — <use case>

**Requirements:** R-nn-mm, ...

### Summary

<What the actor achieves, and why, in a short paragraph.>

### Actors

- **Primary:** <role>
- **Secondary:** <another role, a system or a service, or "none">

### Preconditions

- <what is true before it starts>

### Postconditions

- <what is true, and stored, after it succeeds>

### Main flow

1. The <actor> <action>.
2. The system <response>.
3. ...

### Alternative flows

#### <the condition>

1. Branches from step <n>: <what differs>.
2. The system <response>.
3. Continues at step <n>, or the flow ends.

### Assumptions

- <what this use case takes for granted, or "none">

### Open questions

- <P-NNN of `<hub.open_questions_file>`, or "none">

### Dependencies

- <a service, an integration or another use case it needs, or "none">
