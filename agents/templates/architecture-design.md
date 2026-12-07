# Architecture design — <model or design>

<!--
Written by the tech lead into the hub (<hub.design_dir>/<model or design>.md, or the subfolder the documents
already there use), in language.artifacts, for a feature with a data model or an architecture design: one document
per model or design, with its diagrams as files beside it. When the folder already holds documents, their shape
wins over this one. Every architecture decision it takes is also an ADR-NNN entry in <hub.decisions_file>; the
requirements (E-nn, R-nn-mm) and user stories (HU-nn) it serves are named by id, never paraphrased. Leave out a
section the design does not need.
-->

Diagram, when there is one: `![<model or design> diagram](<relative path to the diagram>)`

- **Date:** YYYY-MM-DD
- **Status:** draft | ready | superseded by <document>
- **Sources:** <the features it comes from, by `<slug>`; the requirements and user stories it serves; the ADR-NNN
  entries it follows>
- **Builds on:** <the earlier models or designs it extends, or "none">

> <What this model or design makes possible, in one or two lines.>

## 1. Context

What the system already resolves, what this model or design adds, and the one question it answers.

## 2. Problems and solutions

The problems of the domain the design must solve, one per entry.

### Problem A — <the problem in a few words>

**Problem:** <what goes wrong today, or would go wrong with the obvious design>

**Solution:** <the table, pattern or rule that solves it, and why it holds for the exceptions>

### Guiding principle

<The rule the whole design follows, in one or two lines: what is stored, what is copied, what is computed.>

| Data | Nature | Where it lives |
| --- | --- | --- |
| <data> | immutable record · user override · computed periodically · computed on read | `<TABLE>` or "frontend" |

## 3. What already exists

The tables and fields this design reads and does not change, with the document that defines them.

```text
<TABLE>
  ├── <column>, <column>
  └── <column> → <TABLE>
```

## 4. Tables and data dictionary

New tables and new fields, grouped by area when there are several.

### 4.1 `<TABLE>` — <its role in one line>

<What one row is, and whether rows are ever changed or only appended.>

| Column | Type | FK | Description |
| --- | --- | --- | --- |
| `id` | <type> PK | — | <description> |
| `<column>` | <type> | → `<TABLE>` | <what it holds; nullable when it may be empty, and why> |
| `<column>` | ENUM | — | `<value>` (<meaning>), `<value>` (<meaning>) |

**Computed, not stored:**

| Field | How it is computed |
| --- | --- |
| `<field>` | <formula> |

## 5. Integration and algorithm

### How it connects to the other models

- **<other model or module>:** <the field or event that links them, and why>

### Algorithm

When it runs: <on request, on an event, on a schedule>, and what triggers a recalculation.

1. **<step>:** <what it reads and what it resolves>
2. **<step>:** <how it combines the results>
3. **<step>:** <what it writes or returns>

## 6. Worked example

**Case:** <a realistic starting state, with the values the algorithm reads>

1. <a step of the algorithm, with the values it produces>
2. <the next step>

**Result:** <the rows written or the list returned, and what stays unchanged when the source data changes later>

## 7. What needs no new model

| Requirement | Functionality | Implementation |
| --- | --- | --- |
| <HU-nn or R-nn-mm> | <what the user sees> | <the query, screen or field of the existing tables that covers it> |

**Next step:** <what comes after this design: the requirements to detail, the next phase, the open question>
