---
name: fixing-accessibility
description: >-
  Audit and fix HTML and UI accessibility defects by severity (accessible names, keyboard access, focus/dialogs, semantics, forms, announcements, contrast, and reduced motion). Use when reviewing or remediating accessibility issues in UI code. Confirm target files and stack first; HOLD when scope or runtime evidence is missing.
---

# Fixing Accessibility

## Intake — before you proceed

Before reviewing or editing, confirm:

1. **Target scope:** the exact file(s), component(s), or route(s) to inspect. If missing or ambiguous, ask and stop — do not review from a description alone.
2. **Mode:** read-only audit (default) or targeted fix with explicit edit scope.
3. **Project stack:** framework, component library, and styling system already in use. Pin all fixes to the existing stack.
4. **Render / runtime access:** whether a live browser, rendered screenshot, or assistive-technology check is available.

## HOLD — stop and return this, not a polished guess

Stop and return `HOLD — need <exact input>` instead of guessing when:

| Condition | What is missing | Return instead |
| --- | --- | --- |
| No file, route, or component supplied | Inspectable target | `HOLD — need the exact file path, component, or route to audit.` |
| Rule belongs to a stack or primitive library the project does not use | Matching stack | Skip the rule; do not migrate UI libraries or add dependencies. |
| Claim requires screen-reader announcement order, live-region timing, or real keyboard focus traversal and only a screenshot exists | Source code and/or live browser | `HOLD — need source code or a live browser session to verify keyboard and focus behavior.` |

## Defaults: cut and reuse first

- Default to no finding: if no inspected line violates an accessibility rule, report `No supported findings.`
- Prefer native HTML semantics over added ARIA attributes, and minimal targeted fixes over large UI rewrites.
- Reuse existing accessible primitives and styling tokens in the repo; never introduce a new component library or styling framework.
- Respect project brand motion tokens for reduced-motion paths, and never weaken or override `light-surface-logo-contrast-gate` on light headers or brand marks.

## Will not produce

- Invented ARIA attributes where native HTML elements already solve the problem.
- Quota-filling violations or rules from a framework the project does not use.
- A visual or contrast `PASS` based on code inspection alone without a render witness.
- Claims that screen-reader announcements or real-device focus work without testing them.

## Before you return

1. Re-open every cited file and line to verify the element, attribute, and rule match; drop any finding that fails.
2. Confirm every fix stays within the project's existing stack and preserves existing functionality.
3. For any visual contrast or focus-ring `PASS`, require a **render witness** (rendered screenshot or live browser inspection); otherwise label visual verification `Unverified — needs render witness`.
4. Confirm `light-surface-logo-contrast-gate` contrast checks remain intact on light surfaces.

## Required Report Format

Group findings by severity (Critical → High → Medium → Low). For every finding, include:
- `file:line` — exact element or attribute citation
- **Rule violated** — named category from the priority table
- **Why it matters** — one plain sentence explaining the real user impact (keyboard, screen reader, or focus) so the reader can spot the same issue independently
- **Minimal fix** — concrete fix using native HTML semantics and the project's existing stack
- **Verification** — how it was checked (code read vs render witness)
- End with **Needs a human or a real device** (VoiceOver/NVDA/JAWS announcement check, real keyboard traversal, rendered contrast).

## Limits and human judgment

A static code read cannot prove actual screen-reader announcement text across VoiceOver/NVDA/JAWS, real-device touch/keyboard ergonomics, or visual contrast in rendered themes. Include a **Needs a human or a real device** section in every report listing these checks.

---

Fix accessibility issues.

## how to use

- `/fixing-accessibility`
  Apply these constraints to any UI work in this conversation.

- `/fixing-accessibility <file>`
  Review the file against all rules below and report:
  - violations (quote the exact line or snippet)
  - why it matters (one short sentence)
  - a concrete fix (code-level suggestion)

Do not rewrite large parts of the UI. Prefer minimal, targeted fixes.

## when to apply

Reference these guidelines when:
- adding or changing buttons, links, inputs, menus, dialogs, tabs, dropdowns
- building forms, validation, error states, helper text
- implementing keyboard shortcuts or custom interactions
- working on focus states, focus trapping, or modal behavior
- rendering icon-only controls
- adding hover-only interactions or hidden content

## rule categories by priority

| priority | category | impact |
|----------|----------|--------|
| 1 | accessible names | critical |
| 2 | keyboard access | critical |
| 3 | focus and dialogs | critical |
| 4 | semantics | high |
| 5 | forms and errors | high |
| 6 | announcements | medium-high |
| 7 | contrast and states | medium |
| 8 | media and motion | low-medium |
| 9 | tool boundaries | critical |

## quick reference

### 1. accessible names (critical)

- every interactive control must have an accessible name
- icon-only buttons must have aria-label or aria-labelledby
- every input, select, and textarea must be labeled
- links must have meaningful text (no “click here”)
- decorative icons must be aria-hidden

### 2. keyboard access (critical)

- do not use div or span as buttons without full keyboard support
- all interactive elements must be reachable by Tab
- focus must be visible for keyboard users
- do not use tabindex greater than 0
- Escape must close dialogs or overlays when applicable

### 3. focus and dialogs (critical)

- modals must trap focus while open
- restore focus to the trigger on close
- set initial focus inside dialogs
- opening a dialog should not scroll the page unexpectedly

### 4. semantics (high)

- prefer native elements (button, a, input) over role-based hacks
- if a role is used, required aria attributes must be present
- lists must use ul or ol with li
- do not skip heading levels
- tables must use th for headers when applicable

### 5. forms and errors (high)

- errors must be linked to fields using aria-describedby
- required fields must be announced
- invalid fields must set aria-invalid
- helper text must be associated with inputs
- disabled submit actions must explain why

### 6. announcements (medium-high)

- critical form errors should use aria-live
- loading states should use aria-busy or status text
- toasts must not be the only way to convey critical information
- expandable controls must use aria-expanded and aria-controls

### 7. contrast and states (medium)

- ensure sufficient contrast for text and icons
- hover-only interactions must have keyboard equivalents
- disabled states must not rely on color alone
- do not remove focus outlines without a visible replacement

### 8. media and motion (low-medium)

- images must have correct alt text (meaningful or empty)
- videos with speech should provide captions when relevant
- respect prefers-reduced-motion for non-essential motion
- avoid autoplaying media with sound

### 9. tool boundaries (critical)

- prefer minimal changes, do not refactor unrelated code
- do not add aria when native semantics already solve the problem
- do not migrate UI libraries unless requested

## common fixes

```html
<!-- icon-only button: add aria-label -->
<!-- before --> <button><svg>...</svg></button>
<!-- after -->  <button aria-label="Close"><svg aria-hidden="true">...</svg></button>

<!-- div as button: use native element -->
<!-- before --> <div onclick="save()">Save</div>
<!-- after -->  <button onclick="save()">Save</button>

<!-- form error: link with aria-describedby -->
<!-- before --> <input id="email" /> <span>Invalid email</span>
<!-- after -->  <input id="email" aria-describedby="email-err" aria-invalid="true" /> <span id="email-err">Invalid email</span>
```

## review guidance

- fix critical issues first (names, keyboard, focus, tool boundaries)
- prefer native HTML before adding aria
- quote the exact snippet, state the failure, propose a small fix
- for complex widgets (menu, dialog, combobox), prefer established accessible primitives over custom behavior
