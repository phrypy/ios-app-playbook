---
name: ios-empty-states-and-first-run
description: Use when designing onboarding, first-run, zero-state, or no-data experiences for iOS apps so people understand what the product does, what to do next, and how to reach value quickly without heavy setup friction.
---

# iOS Empty States And First Run

The first useful action matters more than a long explanation.

## Principles

- teach the next move, not the whole product
- keep onboarding narrow
- let users reach the real interface quickly
- empty states should reduce uncertainty

## Good Empty State

- one clear title
- one useful supporting sentence
- one obvious action
- optional secondary hint only if needed

## From Welcome To First Success

- Name the real action. “Log my first expense” opens the ordinary editor. Show the saved result in the main interface.
- Keep optional methods such as scanning or automation in a quieter group. Explain whether a tap starts setup, previews a sample or saves a record.
- Keep Skip or Done easy to find. Offer a route back through Settings. Replaying the welcome screen should preserve existing data, preferences and setup progress.
- In a tour, teach one task per page with a realistic example. Separate Next from Try it. Keep Back and Done reachable, expose the current step to VoiceOver and keep offscreen pages out of focus.
- At large text sizes, shrink optional artwork first and let content scroll vertically. Check that a vertical drag cannot advance the tour. Respect Reduce Motion.

Test fresh launch, skip, cancellation, first successful save and replay with existing data. Confirm the right destination opens once and permission requests happen in context.

## Avoid

- forcing setup before value
- long educational walls
- vague encouragement without an action
- dead-end empty states
