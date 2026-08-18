# ADHD Execution Assistant --- Testing Strategy

## 1. Objective

Testing must protect both correctness and the core user experience.

## 2. Test Pyramid

``` text
          E2E
        /     \
     Integration
     /         \
      Unit Tests
```

## 3. Unit Tests

Focus on deterministic business logic:

-   task state transitions,
-   task-step ordering,
-   reminder calculations,
-   focus duration calculation,
-   recurrence rules,
-   validation,
-   authorization helpers.

## 4. Integration Tests

Test:

-   API + database,
-   authentication,
-   authorization,
-   task CRUD,
-   task steps,
-   reminders,
-   focus sessions.

## 5. E2E Tests

Critical flows:

### E2E-001 First Task

Register → create task → see task on Today.

### E2E-002 Start Task

Today → next action → start focus → finish.

### E2E-003 Recovery

Overdue task → recovery → reschedule → verify new state.

### E2E-004 Authorization

User A cannot access User B's task.

## 6. Accessibility Tests

Check:

-   keyboard navigation,
-   focus order,
-   labels,
-   contrast,
-   screen-reader semantics,
-   form errors,
-   reduced motion,
-   responsive behavior.

## 7. Regression Testing

Every bug fix should add a regression test where practical.

## 8. Edge Cases

Minimum coverage:

-   empty data,
-   very large task lists,
-   deleted task with reminder,
-   timezone changes,
-   daylight-saving transitions for supported regions,
-   browser refresh during focus session,
-   network interruption,
-   duplicate requests,
-   expired authentication,
-   stale client state.

## 9. Quality Gates

Before merge:

-   tests pass,
-   type check passes,
-   lint passes,
-   build passes,
-   no known P0/P1 regression.

## 10. User Acceptance

A P0 feature should be tested from the user's perspective, not only
through implementation-level tests.

## 11. Test Data

Use deterministic fixtures and synthetic data.

Never commit real user data into test fixtures.
