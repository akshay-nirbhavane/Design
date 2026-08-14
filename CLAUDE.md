# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Design system is the source of truth

[docs/YCC-DESIGN-SYSTEM-v1.0.md](docs/YCC-DESIGN-SYSTEM-v1.0.md) is the single source of truth for all UI work on YCC/Yosi — colors, typography, spacing, radii, elevation, iconography, motion, and component recipes. It was extracted from the live product, not from mockups, so it takes precedence over any other design reference, including stale in-app `/design-system` pages (see its §14 "Known drift & traps").

Before creating or modifying any UI, read the relevant section(s) of that file first.

## Rules

- **Reuse, don't reinvent.** Existing design tokens and components must be reused. Check §2–§7 (color, typography, spacing/radii/elevation, iconography, motion, core components) before writing new styling.
- **No invented visual values.** Never invent colors, typography, spacing, radii, shadows, or component styles when the design system already defines an equivalent. Use the documented Tailwind classes and pixel values exactly as specified.
- **New components follow the system.** Any new component should be built from the documented recipes (§7) and be reusable, not a one-off.
- **Gaps get the smallest consistent extension.** If the design system doesn't cover a case, propose the smallest extension consistent with existing patterns (e.g. an unused shade already in a defined ramp, an existing spacing/radius step) rather than introducing an unrelated visual style. Flag the gap so it can be added back into the design system doc.
- **Apply consistently product-wide.** These rules apply across the entire YCC/Yosi product — Workspace/hub, Workflow Builder, Intake, and any new module — not just the surface currently being edited.

## Copy-paste AI context

For quick UI generation, §13 of the design system doc ("AI context block") is a condensed, paste-ready summary of the same rules — use it as a fast primer, but defer to the full sections above for anything it doesn't cover in detail.
