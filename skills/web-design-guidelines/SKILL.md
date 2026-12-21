---
name: web-design-guidelines
description: >-
  Review UI source files against a pinned offline snapshot of Vercel's MIT-licensed Web Interface Guidelines (accessibility, focus, forms, animation, typography, images, performance, touch, dark mode, and i18n). Zero network fetch. Confirm target files and stack first; HOLD when scope or runtime evidence is missing.
---

# Web Design Guidelines

## Intake — before you proceed

Before reviewing any file, confirm:

1. **Target scope:** the exact file(s), glob pattern, or component(s) to review. If no files are specified, ask the user which files to review and stop — do not review from a description alone.
2. **Project stack:** framework, styling system, and component primitives already in use.
3. **Render availability:** whether rendered screenshots or a live browser session exist alongside the source files.
4. Load the pinned offline rules snapshot from [references/command.md](references/command.md) (MIT upstream `vercel-labs/web-interface-guidelines@434b7f9`). **Do not fetch rules from the network.**

## HOLD — stop and return this, not a polished guess

Stop and return `HOLD — need <exact input>` when:

| Condition | What is missing | Return instead |
| --- | --- | --- |
| No files or components specified | Inspectable target scope | `HOLD — need the exact file path(s) or component(s) to review.` |
| Rule belongs to a stack or framework the project does not use | Matching stack | Skip the rule; pin all checks to the project's existing stack. |
| Claim requires live keyboard navigation, screen-reader announcement, focus visibility, or rendered contrast and only static source (or only a screenshot) exists | Missing runtime/render evidence | `HOLD — need a live render or source code to verify <specific check>; will not guess.` |

## Defaults: cut and reuse first

- Default to no finding: if no inspected line breaks a rule in [references/command.md](references/command.md), report `No supported findings.`
- Prefer deleting unnecessary code/attributes or reusing existing native HTML elements, project tokens, and primitives over adding wrappers or dependencies.
- Never force Tailwind, `motion/react`, Base UI, or any library onto a repo that does not already use it.
- Project brand motion tokens override any motion defaults when they conflict.
- Never weaken, skip, or override `light-surface-logo-contrast-gate` on light headers or brand marks.

## Will not produce

- Network fetches to download guidelines or remote scripts.
- Invented line numbers, quota-filling findings, or rules from a framework the project does not use.
- Direct source edits during a review unless the user explicitly asks for fixes.
- A visual `PASS` based on code inspection alone without a render witness.

## Review Method & Output Format

1. Read [references/command.md](references/command.md) from disk (offline only).
2. Inspect each target file against the applicable categories (Accessibility, Focus States, Forms, Animation, Typography, Content Handling, Images, Performance, Navigation & State, Touch & Interaction, Safe Areas & Layout, Dark Mode & Theming, Locale & i18n, Hydration Safety, Hover & Interactive States, Content & Copy, Anti-patterns).
3. Group findings by file. For each finding, include:
   - `file:line` — exact citation
   - **Rule violated** — named rule from [references/command.md](references/command.md)
   - **Why it matters** — one plain sentence so the reader can apply the check themselves
   - **Minimal fix** — concrete fix pinned to the project's existing stack

## Before you return

1. Re-open every cited `file:line` to verify the symbol/property exists and the rule actually applies; drop any finding that fails.
2. Confirm zero network requests were made and every finding fits the project's actual stack.
3. For any visual `PASS` (contrast, focus ring visibility, dark mode, layout), require a **render witness** (rendered screenshot or live browser check); otherwise mark visual checks `Unverified — needs render witness`.
4. Confirm `light-surface-logo-contrast-gate` remains unoverridden if headers or logos were inspected.

## Limits and human judgment

A static pass over source files cannot prove screen-reader announcements, real-device touch/focus ergonomics, rendered contrast across themes, or perceived animation smoothness. Always end the report with a **Needs a human or a real device** section listing what requires live verification or human judgment.
