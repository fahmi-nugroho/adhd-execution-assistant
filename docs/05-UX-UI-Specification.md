# ADHD Execution Assistant --- UX/UI Specification

## 1. UX Objective

The interface should reduce cognitive load and help users answer:

> "What do I need to do now?"

W3C cognitive accessibility guidance recommends clear structure,
familiar patterns, obvious purpose, easy-to-find important information,
and understandable content. WCAG 2.2 should be used as the accessibility
baseline.

Sources: - W3C Cognitive Accessibility:
https://www.w3.org/WAI/WCAG2/supplemental/ - WCAG 2.2:
https://www.w3.org/TR/WCAG22/

## 2. Core Design Principles

### One Primary Action

Each important screen should have a visually clear primary action.

### Progressive Disclosure

Show essential information first. Secondary details should be available
without dominating the screen.

### Predictability

Use conventional controls and stable navigation.

### Chunking

Use short groups of information rather than dense paragraphs or large
undifferentiated lists.

### Clear Language

Use short sentences, concrete labels, and unambiguous actions.

### Recovery First

Missed tasks should present recovery actions, not punishment.

## 3. Dashboard Requirements

The Today screen should contain:

1.  Current date.
2.  Primary current task.
3.  Next actionable step.
4.  Start button.
5.  Small summary of remaining important work.
6.  Optional schedule/context.

Avoid showing every possible statistic above the fold.

## 4. Task Card

Minimum:

-   Task title.
-   Status.
-   Due information when relevant.
-   Priority when relevant.
-   Next step when available.
-   Primary action.

Secondary information should not visually compete with the action.

## 5. Typography

-   Use readable font sizes.
-   Avoid long blocks of text.
-   Maintain strong hierarchy.
-   Do not use all caps for large amounts of content.
-   Maintain sufficient line height.

## 6. Color

Never communicate state through color alone.

Examples:

-   Completed: icon + label + visual state.
-   Error: icon + text + visual state.
-   Priority: label/icon + color.

## 7. Motion

-   Avoid unnecessary animation.
-   Respect reduced-motion preferences.
-   Never make essential information depend on animation.

## 8. Notifications

Notifications must be:

-   actionable,
-   concise,
-   user-controlled,
-   dismissible,
-   frequency-limited.

Avoid repeated nagging.

## 9. Empty States

Empty states should answer:

1.  What is happening?
2.  What can I do?
3.  What is the next action?

## 10. Error Messages

Bad:

> Error 400.

Better:

> We couldn't save this task. Your text is still here. Try again.

## 11. Accessibility Baseline

Target WCAG 2.2 AA where applicable.

Required checks:

-   keyboard navigation,
-   visible focus,
-   semantic HTML,
-   accessible labels,
-   form errors,
-   contrast,
-   target size,
-   screen-reader semantics,
-   reduced motion,
-   responsive layout.

## 12. Cognitive Accessibility

Apply W3C guidance for:

-   clear purpose,
-   familiar hierarchy,
-   consistent controls,
-   clear navigation,
-   understandable content,
-   easy-to-find important information.

## 13. Dark Mode

Dark mode should be supported only if it maintains equivalent
readability and contrast. It must not change information hierarchy.

## 14. Mobile Behavior

The application should be usable on small screens even if the first
release is desktop-first.

Primary actions should remain reachable without complex navigation.
