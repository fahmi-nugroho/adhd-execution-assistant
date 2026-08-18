# ADHD Execution Assistant --- User Flows

## 1. Navigation Model

Primary navigation should remain small:

-   Today
-   Tasks
-   Focus
-   History
-   Settings

The primary screen should prioritize the current actionable state.

## 2. First Launch

``` text
Landing
  ↓
Create account / Sign in
  ↓
Minimal preferences
  ↓
Create first task
  ↓
Today dashboard
```

Avoid a long onboarding questionnaire.

## 3. Quick Capture

``` text
Open quick capture
  ↓
Enter task title
  ↓
Save
  ↓
Task appears in inbox/today
```

Optional metadata can be added later.

## 4. Start Task

``` text
Today
  ↓
Current task
  ↓
Next action
  ↓
Start
  ↓
Focus session
  ↓
Pause / Complete / Exit
```

## 5. Task Breakdown

``` text
Task
  ↓
Break into steps
  ↓
Create ordered steps
  ↓
Select first step
  ↓
Start
```

The user must be able to skip decomposition.

## 6. Recovery

``` text
Task missed / interrupted
  ↓
Recovery prompt
  ├── Start now
  ├── Reschedule
  ├── Split into smaller steps
  ├── Mark complete
  └── Dismiss
```

No "failure" terminology.

## 7. Daily Planning

``` text
Today
  ↓
Review tasks
  ↓
Select important tasks
  ↓
Assign realistic time
  ↓
Start first action
```

Avoid requiring users to plan every minute.

## 8. Focus Session

``` text
Select task
  ↓
Choose duration
  ↓
Start
  ↓
Timer
  ├── Pause
  ├── Resume
  └── Finish early
  ↓
Session summary
```

## 9. Reminder Interaction

``` text
Reminder
  ↓
Open task
  ├── Start
  ├── Snooze
  ├── Reschedule
  └── Dismiss
```

The notification should not require the user to remember a complicated
workflow.

## 10. Error Flow

``` text
Action fails
  ↓
Clear explanation
  ↓
Preserve user's input
  ↓
Offer retry
  ↓
Allow recovery without data loss
```
