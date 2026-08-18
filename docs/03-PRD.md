# ADHD Execution Assistant --- Product Requirements Document

**Version:** 1.0\
**Status:** Draft baseline\
**Date:** 2026-08-18

## 1. Product Overview

ADHD Execution Assistant is a web application designed to help users
externalize tasks, identify an actionable next step, focus on that step,
and recover when plans change.

The product is intentionally non-clinical.

## 2. Problem Statement

Many productivity tools optimize for storing and organizing tasks. This
project optimizes for execution.

The core problem is:

> Users may know what they need to accomplish but still struggle to
> decide what to do next, start the task, maintain momentum, or recover
> after interruption.

## 3. Goals

### Product Goals

-   Reduce friction to capture tasks.
-   Reduce friction to start tasks.
-   Make the next action obvious.
-   Support realistic planning.
-   Make missed plans easy to recover from.
-   Provide useful reminders without notification overload.
-   Keep the interface cognitively simple.

### Business/Project Goals

-   Produce a genuinely usable MVP.
-   Create a maintainable production-quality architecture.
-   Provide enough complexity to meaningfully test AI-assisted software
    development.
-   Maintain complete engineering documentation and automated tests.

## 4. Non-Goals

-   Diagnosing ADHD.
-   Treating ADHD.
-   Replacing clinicians or therapists.
-   Medication tracking as a clinical tool.
-   Predicting ADHD from behavior.
-   Claiming medical efficacy.
-   Building a general-purpose project-management suite.

## 5. Personas

### Persona A --- Overloaded Planner

Has many responsibilities and frequently loses track of what should
happen first.

Need: simple prioritization and a clear next action.

### Persona B --- Task Initiation Struggler

Understands the task but repeatedly delays starting.

Need: small first steps and a low-friction start flow.

### Persona C --- Inconsistent Routine User

Can follow routines for periods but frequently falls out of them.

Need: flexible recovery rather than punitive streaks.

## 6. Core User Journeys

### Journey 1 --- Capture

Quick capture → task created → optional details → return to current
context.

### Journey 2 --- Start

Open app → see current priority → see one next action → start focus
session.

### Journey 3 --- Breakdown

Large task → split into steps → choose first step → execute.

### Journey 4 --- Recovery

Missed task → acknowledge → reschedule / split / complete / dismiss.

### Journey 5 --- Daily Review

See completed work → review unfinished items → move relevant items
forward → finish without a large administrative workflow.

## 7. MVP Features

### P0 --- Must Have

1.  Account/authentication.
2.  Task CRUD.
3.  Task status.
4.  Priority.
5.  Due date/time.
6.  Estimated duration.
7.  Task steps.
8.  "Next action" view.
9.  Start task flow.
10. Focus timer.
11. Reminder scheduling.
12. Reschedule/recovery flow.
13. Daily dashboard.
14. Basic settings.
15. Accessibility baseline.
16. Automated tests.
17. Error handling and logging.

### P1 --- Should Have

-   Categories/tags.
-   Recurring tasks.
-   Daily planning.
-   Quick capture.
-   Focus history.
-   Simple productivity insights.
-   Keyboard shortcuts.
-   Import/export.

### P2 --- Could Have

-   Calendar integration.
-   Offline support.
-   Advanced routines.
-   Custom focus modes.
-   Shared accountability features.

## 8. Core Functional Requirements

### FR-001 Task Creation

Users can create a task with title and optional metadata.

### FR-002 Task Breakdown

Users can divide a task into ordered steps.

### FR-003 Next Action

The system can identify the next incomplete actionable step for a task.

### FR-004 Daily Dashboard

The dashboard presents today's relevant work with a clear primary
action.

### FR-005 Focus Session

Users can start, pause, resume, and complete a focus session associated
with a task.

### FR-006 Recovery

A missed or interrupted task can be rescheduled, split, completed, or
dismissed.

### FR-007 Reminder

Users can configure reminders for supported tasks.

### FR-008 History

The system records task and focus-session events needed for user history
and product metrics.

## 9. Non-Functional Requirements

-   Responsive on desktop and mobile web.
-   Accessible interaction.
-   Predictable performance.
-   Server-side validation.
-   Secure authentication.
-   Database integrity.
-   Structured error responses.
-   Automated testing.
-   Observability sufficient for debugging.
-   No dependence on an AI service at runtime.

## 10. Acceptance Philosophy

A feature is not complete when the happy path works. It is complete
when:

-   requirements are implemented,
-   validation exists,
-   errors are handled,
-   edge cases are considered,
-   tests exist,
-   accessibility is checked,
-   documentation is updated.

## 11. Product Success Metrics

MVP metrics:

-   task creation completion rate,
-   task start rate,
-   task completion rate,
-   time from task creation to first start,
-   focus-session completion rate,
-   recovery rate after missed tasks,
-   reminder dismissal rate,
-   weekly active users,
-   user-reported usefulness.

Metrics should be interpreted as product signals, not clinical outcomes.

## 12. Risks

-   Feature overload.
-   Notification fatigue.
-   Overly complex planning.
-   Shame-based UX.
-   Misrepresentation as medical treatment.
-   Poor accessibility.
-   Privacy risks.
-   Low long-term engagement.
-   Overengineering before validating the core workflow.

## 13. Definition of MVP Success

A user can:

1.  capture a task,
2.  understand what to do next,
3.  start it,
4.  work on it,
5.  complete or pause it,
6.  recover if the plan changes,

without needing to learn a complicated productivity system.
