# ADHD Execution Assistant --- System Architecture

## 1. Architecture Goal

Build a conventional, maintainable web application with clear boundaries
and no runtime dependency on AI.

## 2. Proposed Stack

### Frontend

-   React
-   TypeScript
-   Vite
-   React Router
-   State management only where needed

### Backend

-   Node.js
-   Express.js
-   TypeScript
-   REST API

### Database

-   PostgreSQL

### Testing

-   Unit tests
-   Integration/API tests
-   End-to-end tests

The exact libraries should be selected by the development agent only
after documenting the decision.

## 3. Logical Architecture

``` text
Browser
   |
   v
React Application
   |
   | HTTPS/JSON
   v
Express API
   |
   +--> Authentication
   +--> Task Service
   +--> Focus Service
   +--> Reminder Service
   +--> User Preferences
   |
   v
PostgreSQL
```

## 4. Backend Layers

``` text
Route
  ↓
Controller
  ↓
Validation
  ↓
Service
  ↓
Repository/Data Access
  ↓
Database
```

### Rules

-   Controllers should remain thin.
-   Business logic belongs in services.
-   Validation should be explicit.
-   Database access should not be scattered across controllers.
-   Errors should use a consistent application error model.

## 5. Frontend Layers

``` text
Page
 ↓
Feature Component
 ↓
Composable / State
 ↓
API Client
 ↓
Backend
```

Avoid creating a global state store for every piece of data.

## 6. Authentication

Recommended baseline:

-   secure password hashing,
-   secure session/token strategy,
-   authorization checks on every protected resource,
-   rate limiting where appropriate,
-   secure cookie strategy if cookie sessions are used.

The exact implementation must be documented in an architecture decision
record.

## 7. Configuration

Environment-dependent values must be externalized.

Examples:

-   database URL,
-   session secret,
-   application URL,
-   email provider configuration,
-   notification provider.

No secrets in source control.

## 8. Error Architecture

API errors should have a consistent shape.

Example:

``` json
{
  "error": {
    "code": "TASK_NOT_FOUND",
    "message": "Task was not found",
    "requestId": "..."
  }
}
```

User-facing messages should be understandable; internal logs may contain
more technical details.

## 9. Observability

Minimum:

-   structured server logs,
-   request ID,
-   error logging,
-   health endpoint,
-   basic database error visibility.

## 10. Deployment

Recommended stages:

``` text
Development
   ↓
Test
   ↓
Staging
   ↓
Production
```

## 11. Runtime AI Rule

The product must not require LM Studio, OpenCode, or any LLM to
function.

AI is used only during software development for this experiment.

## 12. Architecture Decision Records

Important architectural decisions should be recorded in
`docs/decisions/ADR-xxx.md`.

Examples:

-   authentication model,
-   database migration tool,
-   state management,
-   notification strategy,
-   deployment platform.
