---
name: registry-protocol
description: >-
  Registry protocol for communication between agents and user. Read before you
  explore the current project directory, create registry artifacts, are unsure
  about naming conventions, encounter an unexpected file structure, or when the
  user mentions "follow registry protocol". Do NOT use this skill for general
  coding tasks or questions unrelated to the registry.
---

## Overview

The `registry/` folder is the single source of truth for task state, implementation progress, test results, reviews, and agent-to-agent communication. Every artifact has a designated owner and strict naming rules.

---

## Agent access matrix

Each agent writes only to its own artifacts. Reading across columns is allowed.

| Artifact | Writer | Readers |
|---|---|---|
| `tasks/TASK-*.json` | `@orchestrator` | all |
| `implementations/REPORT-*.json` | `@coder` | `@tester`, `@inspector`, `@orchestrator` |
| `test_reports/TEST-*.json` | `@tester` | `@inspector`, `@orchestrator` |
| `review_reports/REVIEW-*.json` | `@inspector` | `@orchestrator`, user |
| `assumptions.md` | `@orchestrator` | user |
| `requests/REQ-*.json` | `@coder`, `@tester` | `@orchestrator`, user |
| `notices/NOTICE-*.json` | `@coder` | `@orchestrator`, user |

---

## ID numbering convention

Before creating any new artifact, list the relevant directory to find the highest existing ID, then increment by 1.

```
ls registry/tasks/        →  TASK-001.json  TASK-002.json
Next ID                   →  TASK-003
```

Never guess an ID. Start at `001` if the directory is empty.

---

## Workflow sequence

Tasks move through the team in a fixed order. Agents must not skip steps.

```
[Oscar]   creates TASK                     → status: pending
[Tim]     reads TASK → writes tests        → status: pending
[Cole]    picks up TASK + tests            → status: in_progress → writes REPORT → status: review
[Tim]     reads TASK + REPORT → runs tests → writes TEST → updates TASK  status: review
[Declan]  reads TASK + REPORT + TEST       → writes REVIEW → updates TASK status: done | failed
```

If any agent needs to pause (missing info, conflict, deviation), it writes to `requests/` or `notices/` and sets the TASK `status` to `blocked` before stopping.

---

## Registry directory structure

```
registry/
├── project_brief.md        # Written by user or Oscar at kick-off. IMMUTABLE after approval.
├── architecture.md         # Oscar's architectural decisions. Versioned with date headers.
├── roadmap.md              # Oscar's milestone breakdown. Updated per sprint.
├── assumptions.md          # Oscar's assumption log (flagged for user review).
├── tasks/
│   ├── TASK-001.json
│   └── ...
├── implementations/
│   ├── REPORT-001.json
│   └── ...
├── test_reports/
│   ├── TEST-001.json
│   └── ...
├── review_reports/
│   ├── REVIEW-001.json
│   └── ...
├── requests/
│   ├── REQ-001.json
│   └── ...
└── notices/
    ├── NOTICE-001.json
    └── ...
```

---

## Artifact templates

Each artifact type has a dedicated template. **Before creating any artifact, read the corresponding template file and use it as the base for the new file.**

| Artifact | Template |
|---|---|
| `TASK-*.json` | [`templates/TASK.json`](templates/TASK.json) |
| `REPORT-*.json` | [`templates/REPORT.json`](templates/REPORT.json) |
| `TEST-*.json` | [`templates/TEST.json`](templates/TEST.json) |
| `REVIEW-*.json` | [`templates/REVIEW.json`](templates/REVIEW.json) |
| `REQ-*.json` | [`templates/REQUEST.json`](templates/REQUEST.json) |
| `NOTICE-*.json` | [`templates/NOTICE.json`](templates/NOTICE.json) |
| `assumptions.md` | [`templates/ASSUMPTION.md`](templates/ASSUMPTION.md) |

Templates use `###` as the ID placeholder and angle-bracket `<...>` markers for fields that must be filled in. Remove all placeholder markers from the final file.
