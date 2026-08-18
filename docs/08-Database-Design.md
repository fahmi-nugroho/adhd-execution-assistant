# ADHD Execution Assistant --- Database Design

## 1. Design Principles

-   Normalize transactional data.
-   Use stable primary keys.
-   Enforce ownership at the data-access layer.
-   Use timestamps consistently.
-   Avoid storing derived values unless justified.
-   Keep deletion semantics explicit.

## 2. Core Entities

### User

-   id
-   email
-   password_hash
-   display_name
-   timezone
-   created_at
-   updated_at

### Task

-   id
-   user_id
-   title
-   description
-   status
-   priority
-   due_at
-   estimated_minutes
-   completed_at
-   created_at
-   updated_at

### TaskStep

-   id
-   task_id
-   title
-   position
-   status
-   completed_at
-   created_at
-   updated_at

### Reminder

-   id
-   user_id
-   task_id
-   remind_at
-   status
-   created_at
-   updated_at

### FocusSession

-   id
-   user_id
-   task_id
-   started_at
-   paused_at
-   ended_at
-   planned_minutes
-   actual_minutes
-   status
-   created_at

### TaskEvent

-   id
-   user_id
-   task_id
-   event_type
-   metadata_json
-   occurred_at

### UserPreference

-   id
-   user_id
-   key
-   value_json
-   updated_at

## 3. Relationships

``` text
User 1 ──── N Task
Task 1 ──── N TaskStep
Task 1 ──── N Reminder
Task 1 ──── N FocusSession
Task 1 ──── N TaskEvent
User 1 ──── N FocusSession
User 1 ──── N Reminder
User 1 ──── N TaskEvent
User 1 ──── N UserPreference
```

## 4. Ownership Rule

Every user-owned resource must be scoped by `user_id` directly or
through a verified relationship.

Never trust a client-supplied resource ID without checking ownership.

## 5. Indexing

Initial candidates:

-   task(user_id, status)
-   task(user_id, due_at)
-   task_step(task_id, position)
-   reminder(remind_at, status)
-   focus_session(user_id, started_at)
-   task_event(user_id, occurred_at)

Indexes must be validated against actual query patterns.

## 6. Timezone

Store timestamps consistently in UTC at the database boundary and
interpret them using the user's configured timezone where appropriate.

Recurring reminders require explicit timezone semantics.

## 7. Deletion

Prefer soft deletion or archival for user productivity data when
recovery is useful.

Permanent deletion must be intentional and documented.

## 8. ERD

``` mermaid
erDiagram
    USER ||--o{ TASK : owns
    TASK ||--o{ TASK_STEP : contains
    TASK ||--o{ REMINDER : schedules
    TASK ||--o{ FOCUS_SESSION : tracks
    TASK ||--o{ TASK_EVENT : generates
    USER ||--o{ REMINDER : receives
    USER ||--o{ FOCUS_SESSION : performs
    USER ||--o{ TASK_EVENT : generates
    USER ||--o{ USER_PREFERENCE : configures
```
