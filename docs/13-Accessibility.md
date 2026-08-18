# ADHD Execution Assistant --- Accessibility Specification

## 1. Baseline

Target WCAG 2.2 AA for applicable requirements.

WCAG explicitly notes that conformance does not address every cognitive,
language, and learning need; therefore this project additionally uses
W3C cognitive accessibility guidance.

Sources: - https://www.w3.org/TR/WCAG22/ -
https://www.w3.org/WAI/WCAG2/supplemental/ -
https://www.w3.org/WAI/WCAG2/supplemental/objectives/o1-understandable/ -
https://www.w3.org/WAI/WCAG2/supplemental/objectives/o2-find/ -
https://www.w3.org/WAI/WCAG2/supplemental/objectives/o3-clear-content/

## 2. Cognitive Accessibility Requirements

### Clear Purpose

Every page should have an obvious purpose.

### Familiar Interaction

Use common controls and patterns.

### Consistency

The same action should behave the same way throughout the application.

### Clear Hierarchy

Users should quickly identify:

-   where they are,
-   what matters,
-   what they can do next.

### Small Information Units

Break large content into manageable chunks.

### Clear Language

Use simple, concrete language.

### Error Recovery

Errors should explain what happened and how to recover.

## 3. Keyboard

All primary functionality must be keyboard accessible.

## 4. Focus

Focus order must be logical.

Focus must remain visible.

Dialogs must manage focus correctly.

## 5. Forms

Every input requires:

-   accessible label,
-   appropriate input type,
-   validation,
-   understandable error message,
-   preserved user input when possible.

## 6. Screen Readers

Use semantic HTML first.

ARIA should supplement semantics rather than replace them.

## 7. Motion

Respect `prefers-reduced-motion`.

## 8. Contrast

Meet applicable WCAG contrast requirements.

Do not rely on color alone.

## 9. Touch

Controls should have sufficiently large interactive targets and adequate
spacing.

## 10. Cognitive Load Review

Every major screen should answer:

1.  Where am I?
2.  What matters now?
3.  What can I do?
4.  What happens next?

## 11. Accessibility Acceptance Criteria

A P0 feature is not complete if a keyboard-only user cannot complete its
critical flow.
