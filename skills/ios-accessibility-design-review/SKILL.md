---
name: ios-accessibility-design-review
description: Use when auditing an iOS interface for accessibility, including Dynamic Type, contrast, VoiceOver clarity, hit targets, reduced motion, and interaction patterns that need to remain usable for a wider range of people.
---

# iOS Accessibility Design Review

Accessibility is part of product quality, not a separate pass.

## Review Areas

- Dynamic Type resilience
- contrast and readability
- hit target size
- VoiceOver labels and values
- reduced motion friendliness
- error and validation clarity

## Fast Audit

1. Repeat the main task on a narrow screen at default, enlarged and maximum accessibility text sizes. Include a long label and a large value. Stack competing text, let rows grow and give buttons room to wrap.
2. Check foreground and background pairs across themes and increased contrast. Resolve translucent fills against the actual surface. Test selected, unselected and user-defined colors.
3. Follow a change without color. Pair the amount with direction or words. Verify the spoken value, units, selected state and outcome.
4. Check hit regions, focus order and alternative actions. Verify that private data stays out of spoken values, including on widgets and Live Activities.
5. Try Reduce Motion and Reduce Transparency. Confirm immediate feedback and readable controls.

## Investigate Every Report

Keep the raw finding, screenshot, row identity, frame, appearance and text size. A contrast report inside the readable area needs a fix. For text crossing a scroll boundary, move that same row fully clear of pinned controls and system bars, then audit it again. Match by stable identity or content position, since labels can repeat. Check a fixed control against several backgrounds as rows move behind it.

Record a clean in-view retest alongside the original boundary report. Leave unmatched, unidentified and unretested findings open. A clean screenshot alone cannot resolve a clipping warning. Reproduce it with a narrow width, long content and larger type, then rerun the original check after the fix.

For example, a run with 13 scroll-edge reports that all pass in view and four unidentified clipping reports still has four open findings. Keep both counts in the handoff.

Where possible, add a regression test that measures frames after layout settles. Verify the primary action stays within the horizontal margins, adjacent groups do not overlap and the final action can be scrolled into view. Use an interaction test to confirm the tap reaches its destination.

On layouts with vertical bars or overflow, use VoiceOver to find and invoke the same primary actions before and after resizing. Check that users can reach essential swipe and reorder actions through visible controls or accessibility actions. Use the tested tasks to assess any Accessibility Nutrition Labels the app publishes. [Accessibility checklist](../../checklists/accessibility-review.md)

If the flow only works for visually precise, fully sighted, calm conditions, it is not ready.
