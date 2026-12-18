---
name: ios-interface-polish
description: Use to refine a working iOS screen, flow, widget or Live Activity, especially consistency across tabs, Liquid Glass, typography and tactile feedback.
---

# iOS Interface Polish

Polish is usually not a big redesign. It is a series of small corrections that remove friction and visual hesitation.

## Use This Skill For

- screens that feel flat, noisy, or slightly awkward
- controls that work but do not feel tactile
- cards, rows, sheets, and grouped settings that need refinement
- SwiftUI interfaces that feel web-shaped instead of iOS-shaped

Use after the screen works. For information architecture, feature requirements, accessibility compliance, or motion behavior, use the corresponding specialist skill first.

## Compare Before Editing

1. Capture a representative task in the last shipped design and the current build with matching data, device, appearance and text size. Name the details that make this product recognizable.
2. Compare related tabs side by side. Give each a clear purpose, then align shared headers, row insets, icons, amounts and actions. Fix the shared component before adding screen-specific overrides.
3. Repeat the task after the change. Record what improved, what stayed familiar, which build was tested and which states remain unchecked.

## Polish Rules

- make spacing feel intentional, not evenly distributed by default
- keep nested corner radii visually related
- align icons and text optically, not only mathematically
- use semantic hierarchy before adding more color
- prefer one clear emphasis point per section
- keep shadows soft and sparse
- use tabular numbers for changing totals, prices, and stats
- make touch feedback subtle and consistent
- preserve the motion decisions already established by `ios-motion-and-microinteractions`

## Common Fixes

- reduce visual clutter before adding styling
- turn hard dividers into whitespace when the layout can support it
- tighten row layouts so labels and values read as pairs
- remove one-off font weights, opacities, and radii that weaken consistency
- make exits calmer than entrances
- center a selected symbol and its unselected counterpart in the same frame. Add the selection label beside it
- draw a ring and track from the same inset and stroke width. Check zero, full and over-limit states
- scroll a populated list behind system glass. Remove duplicate bar backgrounds and reserve room for pinned controls so the final row stays reachable
- check an accent against its actual fill. Give symbols on arbitrary category colors a legible foreground and test selected and tinted states separately

## Native Feel Checks

- does the screen still feel clear in dark mode?
- do large numbers stay aligned while changing?
- do grouped sections read like Apple settings, not dashboard cards?
- does pressing a control feel acknowledged immediately?
- is animation fast enough that it never feels like waiting?

## Outside The App

For widgets, controls or an ongoing activity, use the [widget and Live Activity review](references/widgets-and-live-activities.md). Check all supported sizes, empty and private states, long values, tap destinations and undo. Keep visual preview evidence separate from tests of real actions.

## Avoid

- decorative gradients on utility screens
- thick borders everywhere
- overusing haptics
- scaling or bouncing every interaction
- using visual polish to mask unclear behavior or inaccessible interaction
