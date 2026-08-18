# ADHD Execution Assistant --- Feature Specifications

## Feature Priority

-   P0 = required for MVP
-   P1 = important after MVP
-   P2 = future

------------------------------------------------------------------------

## F-001 Authentication --- P0

### Purpose

Allow users to securely maintain their own tasks and preferences.

### Requirements

-   Register.
-   Login.
-   Logout.
-   Session management.
-   Password reset strategy.
-   Basic account settings.

### Acceptance Criteria

-   Invalid credentials produce a safe error.
-   Passwords are never stored in plaintext.
-   Protected resources require authentication.
-   Logout invalidates the active session according to the selected
    architecture.

------------------------------------------------------------------------

## F-002 Task Management --- P0

### Requirements

-   Create.
-   Read.
-   Update.
-   Delete/archive.
-   Complete.
-   Reopen.
-   Priority.
-   Due date/time.
-   Estimated duration.
-   Notes.

### Edge Cases

-   Empty title.
-   Extremely long title.
-   Past due date.
-   Duplicate task names.
-   Rapid repeated submission.
-   Concurrent update.

------------------------------------------------------------------------

## F-003 Task Steps --- P0

### Requirements

-   Add step.
-   Edit step.
-   Reorder step.
-   Complete step.
-   Reopen step.
-   Delete step.
-   Identify next incomplete step.

### Business Rule

A task can exist without steps. Decomposition is optional.

------------------------------------------------------------------------

## F-004 Today Dashboard --- P0

### Requirements

-   Show relevant tasks.
-   Show current/next task.
-   Show actionable step.
-   Show overdue items without punitive language.
-   Provide start action.
-   Provide recovery actions.

------------------------------------------------------------------------

## F-005 Focus Session --- P0

### Requirements

-   Start.
-   Pause.
-   Resume.
-   Finish.
-   Associate with task.
-   Record planned duration.
-   Record actual duration.
-   Handle browser refresh/reconnect.

### Business Rules

Timer state must not depend solely on frontend memory. The backend
should store sufficient timestamps to reconstruct state.

------------------------------------------------------------------------

## F-006 Reminder --- P0

### Requirements

-   Create reminder.
-   Update reminder.
-   Cancel reminder.
-   Trigger reminder.
-   Open relevant task.

### Guardrails

-   User-controlled.
-   No default notification flood.
-   Clear timezone handling.
-   Safe behavior when a task is deleted.

------------------------------------------------------------------------

## F-007 Recovery --- P0

### Actions

-   Start now.
-   Reschedule.
-   Split.
-   Complete.
-   Dismiss.

### UX Rule

Avoid language implying moral failure.

------------------------------------------------------------------------

## F-008 Quick Capture --- P1

Capture a task with minimal interaction.

Optional enrichment occurs after capture.

------------------------------------------------------------------------

## F-009 Recurring Tasks --- P1

Support recurring task rules with explicit timezone and recurrence
semantics.

------------------------------------------------------------------------

## F-010 Daily Review --- P1

Provide a lightweight review:

-   completed,
-   remaining,
-   rescheduled,
-   focus time.

Avoid overwhelming dashboards.

------------------------------------------------------------------------

## F-011 Analytics --- P1

Record product events needed for aggregate product metrics.

Do not collect unnecessary behavioral data.

------------------------------------------------------------------------

## F-012 Import/Export --- P1

Allow users to export their own data.

Preferred MVP format: JSON or CSV depending on data shape.

------------------------------------------------------------------------

## F-013 Calendar Integration --- P2

Potential future integration with external calendars.

Must be explicitly permissioned and privacy reviewed before
implementation.
