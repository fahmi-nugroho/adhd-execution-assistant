# ADHD Execution Assistant --- API Specification

## 1. API Conventions

Base path:

`/api`

Format:

`application/json`

Authentication:

Protected endpoints require authenticated user context.

## 2. Response Principles

Successful response:

``` json
{
  "data": {}
}
```

Error response:

``` json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request",
    "details": []
  }
}
```

## 3. Authentication

### POST /auth/register

Creates an account.

### POST /auth/login

Authenticates a user.

### POST /auth/logout

Ends the authenticated session.

### GET /auth/me

Returns the current user.

## 4. Tasks

### POST /tasks

Create a task.

### GET /tasks

List tasks with filters.

Supported conceptual filters:

-   status
-   priority
-   due date
-   search

### GET /tasks/:id

Return a task and its steps.

### PATCH /tasks/:id

Update task metadata.

### DELETE /tasks/:id

Archive/delete task according to product rules.

### POST /tasks/:id/complete

Complete a task.

### POST /tasks/:id/reopen

Reopen a task.

## 5. Task Steps

### POST /tasks/:id/steps

Create a step.

### PATCH /tasks/:taskId/steps/:stepId

Update a step.

### POST /tasks/:taskId/steps/:stepId/complete

Complete a step.

### PATCH /tasks/:taskId/steps/reorder

Reorder steps.

## 6. Focus Sessions

### POST /focus-sessions

Start a session.

### PATCH /focus-sessions/:id/pause

Pause.

### PATCH /focus-sessions/:id/resume

Resume.

### POST /focus-sessions/:id/complete

Complete.

## 7. Reminders

### POST /reminders

Create.

### PATCH /reminders/:id

Update.

### DELETE /reminders/:id

Cancel.

## 8. Today

### GET /today

Returns the data needed for the Today screen.

The endpoint should provide enough information for the frontend to
render:

-   current task,
-   next action,
-   relevant tasks,
-   overdue/recovery items,
-   focus state.

## 9. Validation

All client input must be validated server-side.

Validation must reject:

-   malformed IDs,
-   invalid enum values,
-   invalid timestamps,
-   invalid ownership,
-   unreasonable lengths,
-   unsupported fields.

## 10. Authorization

A user must never be able to access another user's tasks by changing an
ID.

This must be covered by automated tests.

## 11. Pagination

List endpoints should support pagination where data can grow without
bound.

## 12. Idempotency

Actions that can be accidentally repeated should be designed to tolerate
duplicate requests where appropriate.

Examples:

-   complete task,
-   create reminder,
-   finish focus session.

## 13. API Documentation

The implementation should eventually expose an OpenAPI specification
generated or maintained alongside the API.
