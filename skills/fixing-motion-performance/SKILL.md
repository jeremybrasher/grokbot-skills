---
name: fixing-motion-performance
description: >-
  Audit and fix animation rendering performance defects (compositor vs layout/paint properties, layout thrashing, scroll-linked jank, layer promotion, blur cost, and view transitions). Confirm target scope, project stack, and profiling/render access first; HOLD when scope or runtime evidence is missing.
---

# Fixing Motion Performance

## Intake — before you proceed

Confirm all of the following before auditing or editing:

1. **Target scope:** the exact file(s), component(s), or stylesheet(s) to inspect, and whether you want a read-only audit (default) or targeted fixes. If missing or ambiguous, ask and stop — do not review from a description alone.
2. **Project stack:** framework, styling system, and existing animation library. Never migrate or rewrite animation libraries unless explicitly requested.
3. **Profiling / render access:** whether a browser Performance profile, frame-rate recording, or rendered view is available.

## HOLD — stop and return this, not a polished guess

Stop and return `HOLD — need <exact input>` when:

| Condition | What is missing | Return instead |
| --- | --- | --- |
| No file, component, or stylesheet supplied | Inspectable target | `HOLD — need the exact file path(s) or component(s) to audit for motion performance.` |
| Performance claim (jank, dropped frames, GPU memory pressure) is requested without code or a Performance profile/recording | Source code or runtime profile | `HOLD — need source code or a browser Performance trace/recording to diagnose frame drops.` |
| Rule belongs to an animation library the project does not use | Matching stack | Skip the rule; apply fixes strictly within the existing animation system. |

## Defaults: cut and reuse first

- Default to no finding: if no inspected line triggers unnecessary layout, paint, or compositor overhead, report `No supported findings.`
- Prefer deleting unnecessary animations or choosing the least expensive rendering path (`transform`, `opacity`) within the existing stack over adding new libraries, wrappers, or permanent `will-change` hints.
- Project brand motion tokens override any custom easing curves when they conflict, and `light-surface-logo-contrast-gate` remains unoverridden on light headers or brand marks.

## Will not produce

- Partial API migrations or mixed animation styles inside the same component.
- Unverified frame-rate claims or speculative `will-change` spray without measured need.
- A visual or performance `PASS` based on code inspection alone without a render witness / profile.

## Before you return

1. Re-open every cited file and line to verify the animated property, listener, or filter exists and triggers the named rendering step; drop any finding that fails.
2. Confirm every suggested fix stays inside the project's existing animation stack and states the concrete constraint for any non-default choice.
3. Require a **render witness** (browser Performance trace, screen recording, or rendered verification) before marking a visual or smoothness `PASS`; otherwise report `Unverified — needs render witness`.
4. Confirm `light-surface-logo-contrast-gate` remains intact if headers or logos were touched.

## Required Report Format

Group findings by rendering cost (Critical → High → Medium → Low). For every finding, include:
- `file:line` — exact CSS property, JS listener, or animation call
- **Rendering step triggered** — Layout, Paint, or Compositor (and why that matters for frame budget)
- **Why it matters** — one plain sentence explaining the constraint or cost so the reader can carry the method forward
- **Minimal fix** — least expensive alternative inside the existing animation stack
- **Verification** — Performance profile / recording witness or `Unverified — needs render witness`
- End with **Needs a human or a real device** (low-end mobile GPU/thermal check and real-device smoothness).

## Limits and human judgment

Static code review can identify known layout/paint hazards, but real frame drops, thermal throttling, low-end mobile GPU cost, and perceived smoothness require a Performance profile on real hardware. Always include a **Needs a human or a real device** section listing what must be profiled or felt on a real device.

---

Fix animation performance issues.

## how to use

- `/fixing-motion-performance`
  Apply these constraints to any UI animation work in this conversation.

- `/fixing-motion-performance <file>`
  Review the file against all rules below and report:
  - violations (quote the exact line or snippet)
  - why it matters (one short sentence)
  - a concrete fix (code-level suggestion)

Do not migrate animation libraries unless explicitly requested. Apply rules within the existing stack.

## when to apply

Reference these guidelines when:
- adding or changing UI animations (CSS, WAAPI, Motion, rAF, GSAP)
- refactoring janky interactions or transitions
- implementing scroll-linked motion or reveal-on-scroll
- animating layout, filters, masks, gradients, or CSS variables
- reviewing components that use will-change, transforms, or measurement

## rendering steps glossary

- composite: transform, opacity
- paint: color, borders, gradients, masks, images, filters
- layout: size, position, flow, grid, flex

## rule categories by priority

| priority | category | impact |
|----------|----------|--------|
| 1 | never patterns | critical |
| 2 | choose the mechanism | critical |
| 3 | measurement | high |
| 4 | scroll | high |
| 5 | paint | medium-high |
| 6 | layers | medium |
| 7 | blur and filters | medium |
| 8 | view transitions | low |
| 9 | tool boundaries | critical |

## quick reference

### 1. never patterns (critical)

- do not interleave layout reads and writes in the same frame
- do not animate layout continuously on large or meaningful surfaces
- do not drive animation from scrollTop, scrollY, or scroll events
- no requestAnimationFrame loops without a stop condition
- do not mix multiple animation systems that each measure or mutate layout

### 2. choose the mechanism (critical)

- default to transform and opacity for motion
- use JS-driven animation only when interaction requires it
- paint or layout animation is acceptable only on small, isolated surfaces
- one-shot effects are acceptable more often than continuous motion
- prefer downgrading technique over removing motion entirely

### 3. measurement (high)

- measure once, then animate via transform or opacity
- batch all DOM reads before writes
- do not read layout repeatedly during an animation
- prefer FLIP-style transitions for layout-like effects
- prefer approaches that batch measurement and writes

### 4. scroll (high)

- prefer Scroll or View Timelines for scroll-linked motion when available
- use IntersectionObserver for visibility and pausing
- do not poll scroll position for animation
- pause or stop animations when off-screen
- scroll-linked motion must not trigger continuous layout or paint on large surfaces

### 5. paint (medium-high)

- paint-triggering animation is allowed only on small, isolated elements
- do not animate paint-heavy properties on large containers
- do not animate CSS variables for transform, opacity, or position
- do not animate inherited CSS variables
- scope animated CSS variables locally and avoid inheritance

### 6. layers (medium)

- compositor motion requires layer promotion, never assume it
- use will-change temporarily and surgically
- avoid many or large promoted layers
- validate layer behavior with tooling when performance matters

### 7. blur and filters (medium)

- keep blur animation small (<=8px)
- use blur only for short, one-time effects
- never animate blur continuously
- never animate blur on large surfaces
- prefer opacity and translate before blur

### 8. view transitions (low)

- use view transitions only for navigation-level changes
- avoid view transitions for interaction-heavy UI
- avoid view transitions when interruption or cancellation is required
- treat size changes as potentially layout-triggering

### 9. tool boundaries (critical)

- do not migrate or rewrite animation libraries unless explicitly requested
- apply these rules within the existing animation system
- never partially migrate APIs or mix styles within the same component

## common fixes

```css
/* layout thrashing: animate transform instead of width */
/* before */ .panel { transition: width 0.3s; }
/* after */  .panel { transition: transform 0.3s; }

/* scroll-linked: use scroll-timeline instead of JS */
/* before */ window.addEventListener('scroll', () => el.style.opacity = scrollY / 500)
/* after */  .reveal { animation: fade-in linear; animation-timeline: view(); }
```

```js
// measurement: batch reads before writes (FLIP)
// before — layout thrash
el.style.left = el.getBoundingClientRect().left + 10 + 'px';
// after — measure once, animate via transform
const first = el.getBoundingClientRect();
el.classList.add('moved');
const last = el.getBoundingClientRect();
el.style.transform = `translateX(${first.left - last.left}px)`;
requestAnimationFrame(() => { el.style.transition = 'transform 0.3s'; el.style.transform = ''; });
```

## review guidance

- enforce critical rules first (never patterns, tool boundaries)
- choose the least expensive rendering work that matches the intent
- for any non-default choice, state the constraint that justifies it (surface size, duration, or interaction requirement)
- when reviewing, prefer actionable notes and concrete alternatives over theory

