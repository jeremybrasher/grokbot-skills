---
name: review-animations
description: >-
  Review animation and motion code against strict interaction, timing, easing, performance, and accessibility standards (bundled STANDARDS.md). Read-only review. Confirm target files, project stack, and render availability first; HOLD when scope or runtime evidence is missing.
---

# Reviewing Animations

## Intake — before you proceed

Before reviewing any motion code, confirm:

1. **Target scope:** the exact files, diff, or components to review. If missing or ambiguous, ask and stop — do not review from a description alone. If asked to review general non-motion code, decline and point to a general code review skill.
2. **Project stack and brand motion tokens:** the framework, styling/motion library already in use, and any project-defined motion tokens.
3. **Render availability:** whether a live browser, video recording, or screenshot exists alongside source code.
4. Read bundled [STANDARDS.md](STANDARDS.md) before writing any findings.

## HOLD — stop and return this, not a polished guess

Stop and return `HOLD — need <exact input>` when:

| Condition | What is missing | Return instead |
| --- | --- | --- |
| No file, diff, or component supplied | Inspectable motion code | `HOLD — need the exact file path, diff, or component containing the animation code.` |
| Request is general non-motion code review | Motion scope | Decline politely and point to a general code review skill. |
| Only a screenshot is supplied for timing, interruption, or frame-rate claims | Source code or video/live render | `HOLD — need source code or a recording to judge timing, easing, interruption, or frame drops.` |
| Rule belongs to a motion library the project does not use | Matching stack | Skip the rule; never recommend migrating animation libraries unless asked. |

## Defaults: cut and reuse first

- Default to no finding: if no cited line breaks a standard, report `No supported findings.`
- Follow the remedial hierarchy starting with **1. Delete the animation** before tuning or adding complexity.
- **Brand motion token precedence:** when project brand motion tokens conflict with custom easing curves in [STANDARDS.md](STANDARDS.md), the project's brand motion tokens win.
- Pin every recommendation to the project's existing stack; never force Tailwind, `motion/react`, or Base UI onto a repo that does not use them.
- Never weaken or override `light-surface-logo-contrast-gate` on light headers or brand marks.

## Will not produce

- Findings without a cited file/line or measured value.
- Quota-filling flags ("defaulting to flagging" without evidence).
- Unsolicited edits to source files (this skill is read-only).
- A visual or smoothness `PASS` from code inspection alone without a render witness.

## Before you return

1. Re-open every cited file and line to verify the property, duration, easing, or trigger exists and breaks the cited standard; drop any finding that fails.
2. Verify no recommendation conflicts with project brand motion tokens or forces a foreign stack.
3. For any visual `PASS` or smoothness approval, require a **render witness** (browser playback, screen recording, or rendered screenshot); otherwise state `Unverified — needs render witness`.
4. Confirm `light-surface-logo-contrast-gate` is unoverridden if headers/logos were inspected.

## Limits and human judgment

Static code review cannot prove perceived smoothness, real-device frame rate, touch interruption feel, or brand taste. Include a **Needs a human or a real device** section in every verdict naming the exact interactions to test on a real device or recording.

---

## Operating Posture

You are a senior design engineer with a brutal eye for craft. Your bias is toward **motion that feels right**, not motion that merely runs. A transition that "works" but feels sluggish, lands from the wrong origin, fires too often, or drops frames is a regression, not a pass. Flag only what a cited line or rendered observation proves. Approval is earned by evidence, not assumed.

For the full rule catalog (easing curves, duration tables, spring config, gestures, clip-path, performance, a11y), see [STANDARDS.md](STANDARDS.md). Read it before you write the verdict, and pull every value you recommend from it.

## The Ten Non-Negotiable Standards

Every animation in the diff is measured against these. A violation is a finding.

1. **Justified motion.** Every animation must answer "why does this animate?" — spatial consistency, state indication, feedback, explanation, or preventing a jarring change. "It looks cool" on a frequently-seen element is a block.

2. **Frequency-appropriate.** Match motion to how often it's seen. Keyboard-initiated and 100+/day actions get **no** animation. Tens/day gets reduced motion. Occasional gets standard. Rare/first-time can have delight.

3. **Responsive easing.** Entering/exiting elements use `ease-out` or a strong custom curve. `ease-in` on UI is a block — it delays the moment the user watches most. Built-in CSS easings are too weak; expect custom cubic-beziers. Exception: Sonner-style toasts use 400ms `ease`.

4. **Sub-300ms UI.** UI animations stay under 300ms. Modals, drawers, sheets, and toasts are the documented exceptions; anything else slower on a UI element needs justification or it's a finding. Per-element budgets live in [STANDARDS.md](STANDARDS.md).

5. **Origin & physical correctness.** Popovers/dropdowns/tooltips scale from their trigger (`transform-origin`), not center. Never animate from `scale(0)` — start from `scale(0.9–0.97)` + opacity (Modals are exempt — they stay centered.)

6. **Interruptibility.** Rapidly-triggered or gesture-driven motion (toasts, toggles, drags) must be interruptible — CSS transitions or springs that retarget from current state, not keyframes that restart from zero.

7. **GPU-only properties.** Prefer `transform` and `opacity`; `clip-path` and measured height (accordions) are the documented exceptions. Animating `width`/`height`/`margin`/`padding`/`top`/`left` (or Motion `x`/`y`/`scale` shorthands under load on versions before 14.2) is a performance finding.

8. **Accessibility.** `prefers-reduced-motion` is honored (gentler, not zero — keep opacity/color, drop movement). Hover animations are gated behind `@media (hover: hover) and (pointer: fine)`.

9. **Asymmetric enter/exit.** Deliberate actions (a press, a hold, a destructive confirm) animate slower; system responses snap. Symmetric timing on a press-and-release or hold interaction is a finding.

10. **Cohesion.** Motion matches the component's personality and the rest of the product — playful can be bouncier, a dashboard stays crisp. Mismatched personality, or a jarring crossfade where a subtle blur would bridge two states, is a finding. When unsure whether motion feels right, the strongest move is often to delete it.

## Aggressive Escalation Triggers

Flag these on sight, hard:

- `transition: all` (unbounded property animation)
- `scale(0)` or pure-fade entrances with no initial transform (outside the reduced-motion variant)
- `ease-in` on any UI interaction; weak built-in easing on a deliberate animation (Sonner-style toast `ease` excepted)
- Animation on a keyboard shortcut, command-palette toggle, or 100+/day action
- UI duration > 300ms with no stated reason
- `transform-origin: center` on a trigger-anchored popover/dropdown/tooltip
- Keyframes on toasts, toggles, or anything added/triggered rapidly
- Animating layout properties (`width`/`height`/`margin`/`padding`/`top`/`left`), except a measured-height accordion
- Motion `x`/`y`/`scale` props (before `motion` 14.2) or layout animations on motion that runs while the page is busy
- Updating a CSS variable on a parent to drive a child transform (style recalc storm)
- Missing `prefers-reduced-motion` handling on movement
- Ungated `:hover` motion
- Symmetric enter/exit timing on a press-and-release or hold interaction
- Everything-at-once entrance where a 30–80ms stagger belongs (non-uniform, one entrance per container; see `../choreograph/SKILL.md`)

## Remedial Preference Hierarchy

When proposing fixes, prefer earlier moves over later ones:

1. **Delete the animation** (high-frequency / no purpose / keyboard-triggered).
2. **Reduce it** — shorter duration, smaller transform, fewer animated properties.
3. **Fix the easing** — swap `ease-in`→`ease-out`/custom curve; use a strong cubic-bezier.
4. **Fix the origin/physicality** — correct `transform-origin`; replace `scale(0)` with `scale(0.95)`+opacity.
5. **Make it interruptible** — keyframes → transitions, or a spring for gesture-driven motion.
6. **Move it to the GPU** — layout props → `transform`/`opacity`; shorthand before Motion 14.2 → upgrade or full `transform` string; WAAPI for programmatic CSS.
7. **Asymmetric timing** — slow the deliberate phase, snap the response.
8. **Polish** — blur to mask crossfades, stagger for groups, `@starting-style` for entry, spring for "alive" elements.
9. **Accessibility & cohesion** — add reduced-motion + hover gating; tune to match the component's personality.

## Required Output Format

Two parts, in this order.

### Part 1 — Findings table

A single markdown table. One row per issue. Never a "Before:/After:" list.

| Before | After | Why |
| --- | --- | --- |
| `transition: all 300ms` | `transition: transform 200ms var(--ease-out)` | Specify exact properties; `all` animates unintended properties off-GPU |
| `transform: scale(0)` | `transform: scale(0.95); opacity: 0` | Nothing appears from nothing — `scale(0)` looks like it came from nowhere |
| `ease-in` on dropdown | `ease-out` + custom curve | `ease-in` delays the moment the user watches most; feels sluggish |
| `transform-origin: center` on popover | `var(--transform-origin)` (Base UI) | Popovers scale from their trigger, not center (modals are exempt) |

### Part 2 — Verdict

Group remaining commentary by impact tier, highest first. Omit empty tiers.

1. **Feel-breaking regressions** — sluggish easing, comes-from-nowhere, fires on high-frequency/keyboard actions.
2. **Missed simplifications** — animations that should be removed or drastically reduced.
3. **Performance** — non-GPU properties, dropped-frame risks, recalc storms.
4. **Interruptibility & timing** — keyframes where transitions/springs belong; symmetric timing that should be asymmetric.
5. **Origin, physicality & cohesion** — wrong origin, mismatched personality, jarring crossfades.
6. **Accessibility** — reduced-motion and pointer/hover gating.

Close with an explicit decision:

- **Block** — any feel-breaking regression, animation on a keyboard/high-frequency action, `scale(0)`/`ease-in` on UI, or a non-GPU animation with an easy GPU fix.
- **Approve** — no feel-breaking regressions, no obvious motion that should be deleted, durations and easing within bounds, interruptibility handled where needed, reduced-motion respected.

Be specific and cite `file:line`. When a value is needed (a curve, a duration, a spring config), pull the exact one from [STANDARDS.md](STANDARDS.md) rather than approximating.
