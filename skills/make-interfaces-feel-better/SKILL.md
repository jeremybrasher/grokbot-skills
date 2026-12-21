---
name: make-interfaces-feel-better
description: >-
  Polish an existing interface or component when it feels off, jumps between states, looks uneven, or responds awkwardly. Use for visual details, interaction feedback, typography, icons, surfaces, and motion, or a quick or full UI polish review. Confirm target scope and stack first; HOLD when inspectable scope is missing.
---

# Details that make interfaces feel better

## Intake — before you proceed

Confirm all of the following before reviewing or editing. If the target is missing or ambiguous, ask for it and stop — do not review or fix from a description alone.

1. **Target scope:** the exact file, route, or component to inspect.
2. **Mode and edit authority:** read-only review (default) or targeted fix.
3. **Project stack:** the framework, styling system (Tailwind, plain CSS, CSS-in-JS), and motion library already in use.
4. **Render availability:** whether a rendered view, browser session, or screenshot exists alongside source code.

## HOLD — stop and return this, not a polished guess

When you cannot proceed, stop and return `HOLD — need <exact input>` instead of guessing.

| Condition | What is missing | Return instead |
| --- | --- | --- |
| No file, route, or component named | Inspectable target scope | `HOLD — need the exact file path, route, or component to inspect.` |
| Multiple unrelated surfaces match | User scope selection | `HOLD — multiple surfaces match; specify which component or route to inspect.` |
| Timing, keyboard, or touch feel requested from a screenshot alone | Source code or live browser/device session | `HOLD — need source code or a live render to verify timing, keyboard, or touch behavior.` |
| Rule belongs to a stack the project does not use | Matching project stack | Skip the rule; never recommend migrating frameworks or styling libraries. |

## Defaults: cut and reuse first

- **Default to no finding** in both review and fix mode. If no inspected line or rendered state breaks a principle, report `No supported findings.`
- Make the smallest change that resolves the observed defect. Prefer deleting redundant styles or reusing existing tokens, primitives, and nearby components over adding new wrappers, tokens, or dependencies.
- Pin all recommendations to the project's own stack. Never introduce Tailwind, `motion/react`, Base UI, or another library into a repo that does not already use it.
- Preserve deliberate brand and product conventions. Project brand motion tokens override any custom easing curves referenced here when they conflict.
- Never weaken, skip, or override `light-surface-logo-contrast-gate` (dark mark and readable ink wordmark contrast on light/cream headers).

## Will not produce

- Invented measurements, unverified token names, or speculative fixes from a description alone.
- Quota-filling findings when the inspected surface is already clean.
- Stack-mismatched prescriptions or unsolicited redesigns of a consistent interface.
- A visual `PASS` based on code inspection alone without a render witness.

## Before you return

Run this check before delivering your review or fix:

1. Re-open every cited file and line to confirm the symbol/property exists and the rule applies; drop any finding that fails.
2. Confirm every recommendation uses the project's existing stack and tokens.
3. For any visual `PASS` claim, attach or cite a **render witness** (rendered screenshot, live browser verification, or recorded playback). Without a render witness, mark visual verification as `Unverified — needs render witness`, not `PASS`.
4. Confirm `light-surface-logo-contrast-gate` checks remain intact if headers or logos were touched.

## Limits and human judgment

A static code read or screenshot cannot prove real-device touch feel, screen-reader announcements, keyboard ergonomics, perceived animation smoothness, or brand taste. Always include a **Needs a human or a real device** section listing what could not be verified from the available artifacts.

---

Start with the moment that feels wrong. Open the menu near the edge of the screen. Save twice. Watch the label next to a changing number. A detail is worth changing when you can point to what someone sees or feels.

If the user asks for a fix, make the smallest change that resolves it and verify the result. For a review, inspect the requested scope and follow the [review format](review.md). Keep a review read-only unless the user asks for changes.

Compare with a nearby component that already works well. Reuse its tokens, primitives and styling system, whether Tailwind, plain CSS or CSS-in-JS. Preserve deliberate conventions. A different preference alone is a poor reason to change a consistent interface.

## Quick Reference

Read the references that match the symptom. In a full review, cover every category within the requested scope.

| Category | What to look for |
| --- | --- |
| [Interactions](interactions.md) | Hover sticks after a tap, focus disappears, a disabled button still presses |
| [Feedback](feedback.md) | Cancel moves during save, a spinner flashes, Copy reports success too early |
| [Animations](animations.md) | A menu opens from nowhere, an icon pops, a transition snaps on reversal |
| [Surfaces](surfaces.md) | Corners pinch, a photo loses its edge, dividers double up |
| [Typography](typography.md) | A timer shifts, a title wraps awkwardly, a filename pushes actions away |
| [Icons](icons.md) | A glyph looks heavy, changes size on selection or points the wrong way |
| [Performance](performance.md) | A transition misses a property, a theme switch fades unevenly, the first frame stalls |

## Core Principles

### 1. Follow the action through every state

Try hover, focus, press, release and cancellation. Check disabled, loading, empty, error and success states where they exist. A control that appears on hover must also be reachable by keyboard and touch.

### 2. Keep the target still

Watch the neighbors when a label, count or icon changes. Reserve enough space for predictable states. Keep focus on the same control when its contents change.

### 3. Decide whether to animate

Repeat the action quickly. Keep frequent interactions immediate. For an occasional press, try a subtle scale to `0.96`. Skip it when existing feedback is enough. Preserve the final cue with reduced motion.

### 4. Show where things came from

Open a popup from its trigger, even when it flips sides. Keep exits short. Reverse the action halfway through and check that motion continues from the current position.

### 5. Align what the eye sees

Compare the gap around nested corners, the empty space beside an icon and the weight of a glyph next to its label. Adjust the visible shape while keeping the hit area stable.

### 6. Give each edge a job

Use borders for structure and state, shadows for elevation. Preserve focus rings. Check both themes before adding an outline to a photo or increasing a shadow.

### 7. Test the content that breaks the example

Try a long name, a narrow viewport and a number that gains a digit. Keep the text someone needs to tell two items apart.

### 8. Verify at real speed

Replay the original action under the same conditions. Inspect motion at normal speed first, then at 10% to locate jumps. Check the reduced-motion path. State what you could only inspect in code or a screenshot.

## Common Mistakes

| Tempting fix | Check first |
| --- | --- |
| Add a spring to a sluggish menu | Is a delay or a long exit blocking the next action? |
| Increase every radius | Do the two corners actually share an inset? |
| Add `tabular-nums` to a shifting count | Does the digit count or separator change? |
| Fade out a closed panel | Can Tab still enter it? |
| Add `will-change` to every row | Does a recording show a first-frame problem? |

## Review Output Format

Use [review.md](review.md) for reviews. `quick` covers the primary path with up to 5 high or medium findings. `full` is the default and covers the requested scope with up to 15 findings. Include evidence, rejected candidates, verification and a verdict for the inspected scope. Never fill a quota.

