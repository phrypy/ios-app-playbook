# Accessibility Review

Record the build, device or simulator, OS, appearance, text size and task. Use synthetic data that includes long names, repeated labels and large values.

## Complete The Task

- [ ] Try default, enlarged and maximum accessibility text on a narrow phone. Check headings, amounts, text fields, errors and button labels for clipping or overlap.
- [ ] Check light, dark and branded themes with Increase Contrast and Reduce Transparency. Include custom fills, selected symbols, muted text and controls over moving rows.
- [ ] Communicate direction, status and selection with a label, shape or symbol as well as color.
- [ ] Aim for 44 × 44 pt app touch targets. Check edge taps, nearby controls and the final row above the keyboard or pinned action.
- [ ] Use VoiceOver to finish the task. Check focus order, label, value, unit, selected state and outcome. Repeat after resizing, including toolbar overflow and vertical bars.
- [ ] Provide a discoverable alternative for essential swipe and reorder gestures. Check forms, validation and recovery with the keyboard open.
- [ ] With Reduce Motion on, confirm that feedback and progress remain clear.
- [ ] Check first run, replay and any private widget or activity states. Listen for hidden details and offscreen tour pages.
- [ ] Match each published Accessibility Nutrition Label to the common tasks tested on that device. [Apple’s evaluation criteria](https://developer.apple.com/help/app-store-connect/manage-app-accessibility/overview-of-accessibility-nutrition-labels)

## Close The Findings

1. Save the raw audit and a screenshot. Record the element and visible bounds after accounting for system bars and pinned controls.
2. For a scroll-edge contrast report, match the same row by ID or content position. Scroll it fully into view and rerun the audit. Recheck fixed controls over different rows.
3. Keep visible failures open until a fix passes the original check. Keep unidentified clipping reports and any untested cases open. Record a boundary retest separately from the raw warning.
4. Record the fix, regression check and remaining gaps. An [automated audit](https://developer.apple.com/documentation/accessibility/performing-accessibility-audits-for-your-app) complements a hands-on pass with assistive technology.
