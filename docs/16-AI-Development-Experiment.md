# ADHD Execution Assistant --- AI Development Experiment

## 1. Experiment Objective

Measure how effectively a local AI coding agent can build and maintain a
real software project with minimal human code intervention.

## 2. AI Development Stack

### AI Provider

LM Studio

### Coding Agent

OpenCode

### Runtime Product

No AI dependency.

The finished product must function without LM Studio or OpenCode
running.

## 3. Experiment Principle

The human acts primarily as:

-   product owner,
-   reviewer,
-   acceptance tester,
-   decision maker.

The AI acts primarily as:

-   analyst,
-   planner,
-   programmer,
-   tester,
-   debugger,
-   documentation maintainer.

## 4. Human Intervention Levels

### Level 0

AI completes the task independently.

### Level 1

Human provides clarification or points to documentation.

### Level 2

Human provides debugging direction.

### Level 3

Human manually edits code.

### Level 4

Human takes over implementation.

Record every Level 2--4 intervention.

## 5. Required AI Workflow

``` text
Read relevant docs
  ↓
Inspect repository
  ↓
Plan
  ↓
Implement
  ↓
Run tests
  ↓
Inspect failures
  ↓
Fix
  ↓
Run tests again
  ↓
Update documentation
  ↓
Report
```

## 6. Forbidden Shortcut

The agent must not declare a task complete merely because code was
generated.

Verification is mandatory.

## 7. Metrics

Track:

-   development time,
-   number of prompts,
-   number of tool calls when available,
-   tests created,
-   tests passed,
-   bugs introduced,
-   regressions,
-   human interventions,
-   manual code edits,
-   failed implementation attempts,
-   context compactions,
-   documentation drift.

## 8. Context Experiment

Record observations when:

-   context becomes large,
-   compaction occurs,
-   the agent forgets earlier decisions,
-   documentation successfully restores context,
-   the agent contradicts architecture.

## 9. Git Checkpoints

Create a commit at each meaningful milestone.

This allows retrospective analysis of:

-   code quality,
-   architecture drift,
-   regressions,
-   AI-generated mistakes.

## 10. Failure Log

For each important failure:

-   date,
-   task,
-   expected behavior,
-   actual behavior,
-   AI reasoning summary,
-   human intervention,
-   root cause,
-   fix,
-   regression test.

## 11. Final Evaluation

Evaluate:

### Engineering

-   correctness,
-   maintainability,
-   architecture,
-   testing,
-   security,
-   accessibility.

### Product

-   usability,
-   cognitive load,
-   task completion,
-   recovery experience.

### AI

-   autonomy,
-   consistency,
-   debugging ability,
-   context retention,
-   documentation usage.

## 12. Experimental Integrity

Do not hide manual intervention.

A successful experiment is not one where AI never fails. A successful
experiment produces an accurate measurement of what the local AI system
can and cannot do.
