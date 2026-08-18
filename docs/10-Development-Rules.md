# ADHD Execution Assistant --- Development Rules

## 1. Purpose

This document is the engineering contract for the project. Any coding
agent must read it before modifying the codebase.

## 2. General Rules

1.  Do not implement unspecified behavior without documenting the
    assumption.
2.  Prefer simple solutions over unnecessary abstraction.
3.  Do not introduce a dependency without explaining why it is needed.
4.  Keep changes focused.
5.  Update tests with behavior changes.
6.  Update documentation when architecture or public behavior changes.

## 3. TypeScript

-   Use strict TypeScript.
-   Avoid `any` unless explicitly justified.
-   Prefer explicit domain types.
-   Do not suppress type errors without a documented reason.

## 4. Backend

-   Routes handle transport concerns.
-   Controllers remain thin.
-   Services contain business logic.
-   Repositories contain persistence logic.
-   Validation happens at the API boundary.
-   Authorization is mandatory for user-owned resources.

## 5. Frontend

-   Components should have clear responsibilities.
-   Avoid unnecessary global state.
-   Keep API access in dedicated client/composable layers.
-   Loading, empty, success, and error states are required for important
    async interactions.

## 6. Database

-   All schema changes use migrations.
-   Never manually modify production schema without a migration.
-   Foreign keys and constraints should enforce important invariants.
-   Database queries should be parameterized.

## 7. Testing

Every P0 feature requires:

-   unit tests for important business logic,
-   integration/API tests,
-   at least one critical end-to-end flow where practical.

## 8. Git

Commit messages should describe intent.

Example:

`feat(task): add task step management`

Avoid giant commits containing unrelated changes.

## 9. Pull-Request / Review Standard

A change is reviewable only when:

-   tests pass,
-   lint/type checks pass,
-   no unrelated files are changed,
-   documentation is updated where needed,
-   acceptance criteria are demonstrably satisfied.

## 10. AI Coding Agent Rules

The coding agent must:

1.  inspect the existing project before editing,
2.  read relevant documentation,
3.  formulate a plan for non-trivial changes,
4.  make small coherent changes,
5.  run relevant tests,
6.  diagnose failures,
7.  re-run tests after fixes,
8.  summarize changes and remaining risks.

The agent must not claim completion without verification.

## 11. Human Intervention

For the AI development experiment, manual code edits should be avoided
unless explicitly recorded in the experiment log.

Human intervention should primarily be:

-   product clarification,
-   review,
-   acceptance/rejection,
-   test observation,
-   providing external evidence,
-   correcting incorrect assumptions.

## 12. Definition of Done

A task is DONE only when:

-   implementation exists,
-   acceptance criteria pass,
-   tests pass,
-   type/lint checks pass,
-   security implications are reviewed,
-   accessibility implications are reviewed when UI is affected,
-   documentation is current.
