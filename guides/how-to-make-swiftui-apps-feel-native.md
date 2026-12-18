# How To Make SwiftUI Apps Feel Native

Start with the reason someone opened the app. In an expense tracker, can they see what they spent today, add lunch and see the total change? Walk that path before adjusting a single corner radius.

## Keep What People Recognize

Compare the last shipped version and the redesign on the same device, with the same data, theme and text size. Pick two or three details worth keeping. A centered wordmark, a wallet picker and a rounded spending total can make the app recognizable even after every row changes.

Give the system familiar jobs like back navigation, sheets, search and dismissal. Give the product its own hierarchy, language and color. Check that people can exit a detail, cancel an edit and get back to their previous selection without knowing a gesture.

## Give Each Tab One Job

Use one set of row, header, amount and button styles. Vary what leads each screen.

| Destination | First question | What earns space |
|---|---|---|
| Home | How much have I spent today? | One total, the active wallet and a reachable Log Expense action |
| History | Where did that amount come from? | Search, the active date range, day totals and grouped transactions |
| Insights | What changed? | A period, a comparison in currency and the categories behind it |
| Settings | What can I change? | Grouped controls, current values and consequences where they matter |

Keep a label close to its value. Use more space between groups. Align category icons, text edges and trailing amounts across tabs. A whole group can share a surface. Add a divider only where adjacent rows run together.

Use the same category colors and order wherever the same breakdown appears. For a proportional bar, subtract the gaps before allocating width, include the remainder and skip the strip when one segment tells the whole story. Pair a change with words and direction, such as “$4 less than yesterday.” Check the neutral and unavailable cases too.

## Let Content Move Under Liquid Glass

Scroll a populated list from the first item to the last. Watch the status area, search field, navigation bar, tab bar and any pinned action while rows move behind them.

1. Extend the screen background through the safe areas. If a list paints a different background, check whether hiding its scroll background reveals the intended color.
2. Inspect custom toolbar backgrounds, opaque wrappers and duplicate insets before changing the system bars. Remove any that create a hard strip above or below the list.
3. Reserve space for a pinned action with `safeAreaInset` where appropriate. Check that the last row scrolls fully clear and can be tapped with the keyboard open. Use local backing behind a control if moving content harms its contrast.
4. Reuse the native prominent button treatment across first run, entry and confirmation. Recheck with Increase Contrast and Reduce Transparency. Keep an earlier-OS button style and layout for every supported version that lacks the newer glass treatment.

## Let Type Change The Layout

Start with semantic text styles. Use rounded type where it carries the product identity and monospaced digits for changing values. Scale dimensions tied to text with `@ScaledMetric`. Give a large label room to wrap and let the row grow.

For a merchant, time and amount, try a single row first. Use `ViewThatFits` to try a stacked arrangement when the full row needs more width. Make the first candidate report its natural width so a truncated line cannot win. At accessibility sizes, go straight to the stack when that reads better. Move a section action below its heading if the two compete.

For a regression test, keep the same screen mounted and change its width and text size. On a 320-point-wide test canvas, measure the frames of the welcome button and setup group after layout settles. Check that both stay within the side margins and the button ends above the group. Scroll to the final option and tap it. Repeat in a wider layout with an active draft or selection.

Use 44 × 44 pt as the default app touch target. A small symbol can sit inside that area. Keep its visible shape and hit area aligned. When a selected circle expands into a pill, keep the symbol centered in the same square and add the label beside it. Draw a progress ring and its track from the same inset circle.

## Make The First Action Real

“Log my first expense” should open the same editor people use tomorrow. Place receipt capture, automatic setup and currency choices below it when optional. Let people skip setup and find it later. A fresh install and a replay from Settings need separate checks because replay must preserve existing choices.

Keep an optional tour short. Show one realistic example per page, a clear next step and a direct way to try the feature. Check vertical scrolling at large sizes, horizontal paging, Back, Skip, VoiceOver focus and Reduce Motion.

## Check The Whole Product

- Try empty, populated, loading, failed and incomplete states where applicable. Keep drafts and selection through resizing. Repeat with a sheet or keyboard open. See the [iOS 27 layout checks](./ios-27-update-playbook.md#3-test-real-resizing-on-iphone-and-ipad).
- Follow one sample transaction through the app, widgets and Live Activity. Check the amount, units, privacy state and tap destination using the [widget and Live Activity review](../skills/ios-interface-polish/references/widgets-and-live-activities.md).
- Compare light, dark and branded appearances with long names, large values and the largest accessibility text size. Test a narrow phone and a wider window. Check motion and haptics for immediate feedback, including the reduced-motion path.
- Run the [UI checklist](../checklists/clean-ios-ui-review.md) and [accessibility review](../checklists/accessibility-review.md). Keep the before and after screenshots, tested build, device, settings and unresolved findings together. Repeat the original task on the build you intend to distribute.
