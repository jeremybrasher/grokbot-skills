# Upstream Notice — create-design-md

- **Upstream repository:** `ibelick/skills`
- **Upstream commit:** `9cbc21ecaadc099e4ba6478b051b615cbe9d066a`
- **Upstream path:** `skills/create-design-md/`
- **License:** MIT (verbatim `LICENSE` included in this folder)
- **Staged date:** 2026-12-20

## Summary of upgrades applied for incoming staging
- Removed unpinned `npx @google/design.md` runtime calls; required local/pinned CLI or explicit user consent, with an offline schema-checklist fallback returning HOLD when no validator is available.
- Added explicit intake, HOLD table, render-witness requirement, Needs-a-human section, and stack/motion/logo-contrast guardrails.
- Preserved upstream evidence pipeline, flat token schema, and omission rules.
