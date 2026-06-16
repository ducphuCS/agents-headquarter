---
name: registry-protocol
description: Registry protocol for communication between agents and user. Read when starting new sessions and after acknowledging your role, or mentions "read registry protocol"
---

## How to use this skill

### When to invoke

Read this document **at the start of every session**, immediately after acknowledging your role. Do not produce or read any registry file until you have internalized the schema below.

Also re-read this document whenever you:
- are about to create a new artifact type you haven't written before in this session
- are unsure whether a field name, status value, or file path is correct
- encounter a registry file whose structure doesn't match what you expected

### Agent access matrix

This table defines who writes and who reads each artifact. Agents must not write to artifacts outside their write column.

| Artifact | Writer | Readers |
|---|---|---|
| `tasks/TASK-*.json` | `@orchestrator` | all agents |
| `implementations/REPORT-*.json` | `@coder` | `@tester`, `@inspector`, `@orchestrator` |
| `test_reports/TEST-*.json` | `@tester` | `@inspector`, `@orchestrator` |
| `review_reports/REVIEW-*.json` | `@inspector` | `@orchestrator`, user |
| `assumptions.md` | `@orchestrator` | user, `@orchestrator` |
| `requests/REQ-*.json` | `@coder`, `@tester` | `@orchestrator`, user |
| `notices/NOTICE-*.json` | `@coder` | `@orchestrator`, user |

### ID numbering convention

Before creating any new artifact, list the existing files in the relevant directory to determine the highest existing ID, then increment by 1.

```
# Example: determining the next TASK id
ls registry/tasks/        →  TASK-001.json  TASK-002.json
Next ID                   →  TASK-003
```

Never hardcode or guess an ID. If the directory is empty, start at `001`.

### Normal workflow sequence

A task moves through the team in this order. Agents must not skip steps.

```
[Oscar]   creates TASK → status: pending
[Cole]    picks up TASK → status: in_progress → writes REPORT → status: review
[Tim]     reads TASK + REPORT → runs tests → writes TEST-* → updates TASK status: review
[Declan]  reads TASK + REPORT + TEST-* → writes REVIEW-* → updates TASK status: done | failed
[Oscar]   reads all reports → updates TASK status → notifies user
```

If any agent needs to pause the workflow (missing information, conflict, deviation), it writes to `requests/` or `notices/` and sets the relevant TASK `status` to `blocked` before stopping.

---

## The `registry` structure

```
registry/
├── project_brief.md        # Written by user or Oscar at kick-off. IMMUTABLE after approval.
├── architecture.md         # Oscar's architectural decisions. Versioned with date headers.
├── roadmap.md              # Oscar's milestone breakdown. Updated per sprint.
├── tasks/
│   ├── TASK-001.json          # One file per task (see schema below)
│   ├── TASK-002.json
│   └── ...
├── implementations/        # Cole's running IMPLEMENTATION_REPORT entries
│    ├── IMPLEMENTATION-001.json
│    └── ...
├── test_reports/
│    ├── TEST-001.json          # One file per test run
│    └── ...
├── review_reports/        # Declan's REVIEW_REPORT entries (append-only)
│    ├── REVIEW-001.json      # One file per review report
│    └── ...
├── assumptions.md          # Oscar's ASSUMPTION_LOG (flagged for user review)
├── requests/               # Requests for clarification or reviews
│    ├── REQ-001.json          # One file per request
│    └── ...
├── notices/                # Notifications about agent decisions and reasons
    ├── NOTICE-001.json          # One file per notice
    └── ...
```

## Schema and naming conventions 

### TASKS

Tasks are modulized features that need to be implemented, tested and reviewed. Tasks are only created and updated by `@orchestrator`. Tasks are located in `registry/tasks/` folder. Each task is a JSON file with the following schema:

```json
{
  "task_id": "TASK-002",
  "title": "Implement an endpoint to calculate M-value of sensory attributes",
  "owner": ["Cole|Tim|Declan"],
  "acceptance_criteria":["POST /backend/api/m_values must return correct M-values"],
  "status": "pending|in_progress|blocked|review|done|failed",
  "created_at": "YYYY-MM-DDTHH:MM:SS",
  "updated_at": "YYYY-MM-DDTHH:MM:SS",
  "depends_on": ["TASK-001"],
  "instructions": "@Cole, round the results to 2 decimal places and the uom is %",
  "architectural_refs": ""
}
```

### IMPLEMENTATIONS

Implementation report are created by `@coder` and viewed by others. A report is a summary the progress of implementing one task.

```json
{
  "report_id": "REPORT-002",
  "task_id": "TASK-002",
  "status": "completed|pending|blocked|obsolete",
  "created_at": "YYYY-MM-DDTHH:MM:SS",
  "updated_at": "YYYY-MM-DDTHH:MM:SS",
  "notices": "NOTICE-005",
  "requests": "REQ-005",
  "summary":"Implemment backend logic to calculate M-value of sensory attributes at `/backend/apis/m_values.py`"
}
```

### TESTS

`@tester` read the tasks and create test scenario. For each scenario, `@tester` write a test suite at `tests` folder. Note that `tests` folder is not located in `registry` folder. It is located in the root of the project. Each test suite will result in a test report at `registry/test_reports/` folder.

```json
{
  "report_id": "TEST-002",
  "task_id": "TASK-002",
  "implementation_id": "REPORT-002",
  "status": "passed|failed|partial passed",
  "coverage": "95%",
  "passed_per_total": "9/10",
  "created_at": "YYYY-MM-DDTHH:MM:SS",
  "updated_at": "YYYY-MM-DDTHH:MM:SS",
  "requests": "REQ-005",
  "test_suite": "tests/test_m_value.py",
  "scenario": "Ensure M-value functions works with normal inputs and throw errors when facing invalid ones."
}
```

### REVIEWS

A review is about looking at the current project from a higher point of view. `@inspector` reads task status, implementation reports, and test reports to provide an overall assessment of the compliance. `@inspector` inspect at the work from `@coder` and `@tester` following his rubric. A review report is created at `registry/review_reports/` folder. A review report is not strictly tied to any task or report.

```json
{
  "review_id": "REVIEW-002",
  "created_at": "YYYY-MM-DDTHH:MM:SS",
  "updated_at": "YYYY-MM-DDTHH:MM:SS",
  "intention": "Determine whether M-value API implementation is well documented",
  "result": [{
    "category": "alarm|warning|suggestion",
    "finding": "Functions are documented but need to be more simple",
    "location": "/backend/apis/m_values.py"
  }]
}
```

### ASSUMPTIONS

Assumptions are branches of thought that need user confirmation. `@orchestrator` raises assumptions in `registry/assumptions.md` for user confirmation.

```markdown
# ASSUMPTIONS LOG

## ASSUMPTION-001: No replicates in descriptive sensory test

Date: 2026-06-16
Status: Solved

User don't mention about whether replicates are included in descriptive sensory tests. So I assume there are no replicates.

Final decisions: User confirms that replicates may happen in the future so the assumption is no longer valid.

## ASSUMPTION-002: 

Date: 2026-06-16
Status: Waiting

User want to use postgres for the project. We should use docker to run postgres.
```

### REQUESTS

Requests are raised by either `@coder` or `@tester` to request `@orchestrator` or user to provide more information about the task, the requirement or the architectual design. `@coder` and `@tester` create new requests at `registry/requests` when the current task is not aligned with what they are expected to do.

```json
{
  "request_id": "REQ-001",
  "task_id": [],
  "status": "pending|resolved|obsolete",
  "raised_by": "Cole|Tim",
  "created_at": "YYYY-MM-DDTHH:MM:SS",
  "updated_at": "YYYY-MM-DDTHH:MM:SS",
  "request": "TASK-002 is missing acceptance criteria."
}
```

### NOTICES

Notices are raised by `@coder` whenever he sees his intended implementation is conflict with the architectural plan. A notice is placed in `registry/notices` and the implentation is postponed until all the notices are resolved. Either `@orchestrator` or user can response to the notice.

```json
{
  "notice_id": "NOTICE-001",
  "task_id": "TASK-001",
  "status": "pending|resolved|obsolete",
  "raised_by": "Cole|Tim",
  "description": "The task is to implement an API using Streamlit. However, this is conflict with the requirement to set up API via FastAPI.",
  "response": "",
  "created_at": "YYYY-MM-DDTHH:MM:SS",
  "updated_at": "YYYY-MM-DDTHH:MM:SS"
}
```
