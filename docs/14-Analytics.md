# ADHD Execution Assistant --- Product Analytics

## 1. Purpose

Analytics exists to determine whether product workflows are useful and
where users encounter friction.

It is not intended to diagnose ADHD or evaluate clinical outcomes.

## 2. Event Taxonomy

### Task Events

-   task_created
-   task_started
-   task_completed
-   task_reopened
-   task_rescheduled
-   task_archived
-   task_split

### Step Events

-   step_created
-   step_started
-   step_completed

### Focus Events

-   focus_started
-   focus_paused
-   focus_resumed
-   focus_completed
-   focus_abandoned

### Reminder Events

-   reminder_created
-   reminder_triggered
-   reminder_snoozed
-   reminder_dismissed

## 3. Core Metrics

### Activation

Percentage of new users who create and start a task.

### Task Start Rate

Started tasks / created tasks.

### Task Completion Rate

Completed tasks / started tasks.

### Time to Start

Time between task creation and first start.

### Focus Completion Rate

Completed focus sessions / started focus sessions.

### Recovery Rate

Tasks successfully rescheduled or restarted after interruption.

## 4. Guardrails

Do not optimize blindly for:

-   maximum app opens,
-   maximum notification clicks,
-   maximum session length.

More usage does not necessarily mean more value.

## 5. Privacy

Avoid storing task text in analytics events.

Use IDs, categories, and aggregate properties where possible.

## 6. Experimentation

Potential experiments:

-   one-action Today screen vs multi-task dashboard,
-   reminder timing,
-   task-step presentation,
-   recovery wording,
-   focus duration choices.

All experiments must have a documented hypothesis and success metric.

## 7. Product Health

Monitor:

-   crash rate,
-   API error rate,
-   notification failure rate,
-   task save failure rate,
-   latency,
-   authentication failures.

## 8. Interpretation

Analytics should be combined with qualitative feedback and usability
testing.
