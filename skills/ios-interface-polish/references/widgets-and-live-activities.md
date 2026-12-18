# Widgets And Live Activities

Use this pass when a redesign changes the information people also see outside the app. List the families, controls and activity presentations the app actually ships. Start each comparison with the same synthetic data and time.

## Decide What Survives At Each Size

| Surface | Keep visible | Test under pressure |
|---|---|---|
| Small Home Screen widget | The question, value and one useful qualifier | Long currency prefix, large text, no activity |
| Medium widget | The same value plus a short breakdown | Long names beside right-aligned amounts |
| Large widget | Summary, budget and recent entries | Remove an optional row before compressing the main value |
| Budget ring | One track, one progress arc and a named state | Unset, zero, exactly at limit, over limit and incomplete data |
| Lock Screen inline, circular and rectangular | A short value with enough context to interpret it | Check each family separately in monochrome and with privacy enabled |
| Interactive widget or Control Center control | The action and its result or destination | No presets, repeated taps, confirmation, undo and app launch |
| Live Activity on the Lock Screen | Session identity, current state and essential actions | Long session name, optional wallet, timer, budget and private mode |
| Dynamic Island | Minimal symbol, compact identity and value, expanded context and actions | Read both compact regions together, then check minimal and expanded independently |

Start with system margins. Inspect the actual widget before adding inner padding. Check the default, tinted and background-removed appearances where supported. Carry a familiar symbol or typographic detail across sizes. Let the smallest layout drop optional detail first.

## Share The Meaning

Use the same formatter, units, semantic colors and privacy decisions across presentations. Keep a widget's theme reader small. Test a missing preference and an old theme identifier. Keep target-specific controls separate from the data they display.

- **Complete.** Show the exact value when it fits. In a narrow slot, keep the currency and use a compact value. Give VoiceOver the full amount and currency when disclosure is allowed.
- **Conversion pending.** A person logs S$20 and a US$5 expense without a conversion rate. Both entries are saved. If all pending entries are positive expenses, show “At least S$20” or “≥S$20” and explain “Conversion pending.” Never round a lower bound up. If a refund could reduce the total, label the known subtotal instead. Withhold precise remaining budget and comparisons that depend on missing conversions.
- **Private.** When amounts are hidden, offer a permitted alternative such as “3 logged.” Check secondary labels, progress, over-budget colors, preset titles and spoken values for indirect disclosure. Repeat after an update and in every Dynamic Island presentation.
- **Empty or stale.** Distinguish a confirmed zero from unavailable data. Give an unconfigured widget a useful setup action. Check refresh after a save, undo, an app relaunch and a change of day.

## Verify The Action

1. Render representative sizes with sample data. Check the smallest supported layout and larger type for clipped values, doubled margins and overlapping controls.
2. Install the app and extension together. Try the actual widget and control. Confirm which actions open an editor and which immediately save a record. Verify a single tap creates one entry, shows feedback and offers the expected recovery.
3. Start, update and end a test session. Verify each link, preset, undo and end action against the intended session. Check the real Lock Screen and Dynamic Island on supported hardware.
4. Report visual previews, simulator interactions and device observations separately. Record any untested states. A preview with inert buttons establishes layout only.

Apple references · [Widgets](https://developer.apple.com/design/human-interface-guidelines/widgets) · [Live Activities](https://developer.apple.com/design/human-interface-guidelines/live-activities)
