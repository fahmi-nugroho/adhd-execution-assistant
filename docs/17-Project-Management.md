# ADHD Execution Assistant --- Project Management Plan

## 1. Delivery Model

Use short vertical slices.

Each slice should produce working software.

Example:

``` text
Task creation
  ↓
Database
  ↓
API
  ↓
UI
  ↓
Tests
  ↓
Acceptance
```

Avoid building the entire backend before touching the frontend.

## 2. Work Item Format

Every implementation task should contain:

-   ID
-   title
-   priority
-   problem
-   scope
-   dependencies
-   acceptance criteria
-   test requirements
-   status

## 3. Priority

### P0

Required for MVP.

### P1

Important but can wait.

### P2

Optional/future.

## 4. Status

-   BACKLOG
-   READY
-   IN_PROGRESS
-   BLOCKED
-   REVIEW
-   DONE

## 5. Sprint Rule

A sprint should have one measurable outcome.

Example:

> User can create, view, edit, and complete a task.

Not:

> Build task system.

## 6. Dependency Management

Document blocking dependencies explicitly.

Avoid parallelizing work that modifies the same architecture without
coordination.

## 7. Definition of Ready

A task is READY when:

-   goal is clear,
-   acceptance criteria exist,
-   dependencies are known,
-   relevant docs are identified.

## 8. Definition of Done

A task is DONE when:

-   acceptance criteria pass,
-   tests pass,
-   implementation is integrated,
-   documentation is updated where needed,
-   no known critical regression exists.

## 9. Risk Management

Track:

-   product risk,
-   technical risk,
-   security risk,
-   accessibility risk,
-   AI-agent risk,
-   scope risk.

## 10. Change Control

When requirements change:

1.  record the change,
2.  explain why,
3.  identify impacted docs,
4.  identify impacted implementation,
5.  update acceptance criteria,
6.  inform the coding agent through the authoritative documentation.

## 11. Single Source of Truth

The latest approved documentation is authoritative.

Do not allow contradictory requirements to remain silently in multiple
files.
