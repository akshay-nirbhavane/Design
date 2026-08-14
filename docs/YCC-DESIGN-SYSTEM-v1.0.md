# YCC Design System v1.0 — Single Source of Truth

**Creator & maintainer:** Prithivkumar R (prithivkumar.r@yosicare.com)
**Version:** 1.0 · **Last updated:** 2026-08-13
**Audience:** the design team only — for designing new YCC surfaces and for vibe-coding them with AI tools while staying consistent with the shipped product.

> **How this document was made and why to trust it:** every value below was extracted from the live codebase (Workspace/hub, Workflow Builder, and Intake modules), not from mockups or older docs. Where the codebase disagrees with itself, this document names the **canonical** recipe and lists the drift in [§14](#14-known-drift--traps) so you don't copy the wrong one. When in doubt, this file wins over the in-app `/design-system` pages (several of which are stale — see §14).

> **Vibe-coding quickstart:** paste [§13 AI context block](#13-ai-context-block-copy-paste-for-vibe-coding) into your AI tool before generating any YCC screen.

---

## Table of contents

1. [Brand foundations](#1-brand-foundations)
2. [Color](#2-color)
3. [Typography](#3-typography)
4. [Spacing, radii, elevation](#4-spacing-radii-elevation)
5. [Iconography](#5-iconography)
6. [Motion](#6-motion)
7. [Core components](#7-core-components)
8. [Page anatomy — Workspace (hub)](#8-page-anatomy--workspace-hub)
9. [Patient profile page](#9-patient-profile-page)
10. [Workflow Builder](#10-workflow-builder)
11. [Intake module](#11-intake-module)
12. [Voice, copy & interaction rules](#12-voice-copy--interaction-rules)
13. [AI context block](#13-ai-context-block-copy-paste-for-vibe-coding)
14. [Known drift & traps](#14-known-drift--traps)

---

## 1. Brand foundations

YCC is a **calm, clinical, high-contrast** product. The visual language in one sentence: *white surfaces and slate text on a warm off-white shell, one near-black action color, color reserved for status and for workflow-node identity, subtle borders over heavy shadows, generous 8–16px radii.*

Principles the codebase actually follows:

- **Borders, not shadows.** Surfaces separate with `1px` slate borders (`#e2e8f0`) and at most `shadow-sm`. Elevation is reserved for overlays (popovers, modals, drawers).
- **One action color.** Primary actions are charcoal `#1a1a1a`, hover `#141414`. Color never signals "primary" — it signals *status* or *node type*.
- **Status is a triad.** Every status chip pairs `50`-tint background + `700`-shade text + `200`-tint border of one hue. Never mix hues inside a triad.
- **Density with air.** Tables run 70px rows; text runs small (11–13px) but never cramped — padding does the work.
- **Quiet motion.** 120–300ms ease-out fades and slides. No bounces except the intentional `scale-in` spring on modals.

---

## 2. Color

### 2.1 Neutrals — Tailwind `slate` (the workhorse ramp)

Used for all text, borders, and surfaces across all three modules.

| Token | Hex | Use |
|---|---|---|
| `slate-900` | `#0f172a` | Primary headings, emphasized values |
| `slate-800` | `#1e293b` | Active count badges, dark chips |
| `slate-700` | `#334155` | Strong body text, table names |
| `slate-600` | `#475569` | Secondary-button text, icons |
| `slate-500` | `#64748b` | Secondary/body text |
| `slate-400` | `#94a3b8` | Meta text, placeholders, section labels, muted icons |
| `slate-300` | `#cbd5e1` | Disabled text, faint separators (breadcrumb chevrons) |
| `slate-200` | `#e2e8f0` | **The** border color for cards, inputs, buttons |
| `slate-100` | `#f1f5f9` | Hover fills, inactive chips, icon tiles, row dividers |
| `slate-50`  | `#f8fafc` | Table headers, hover rows, sunken wells |
| white | `#ffffff` | Card and page surfaces |

**App shell background:** `#f7f7f7` (`bg-[#f7f7f7]`) — the warm off-white behind sidebars and headers in all three modules. Page content areas inside the hub use `bg-slate-50`.

### 2.2 Primary — Charcoal (brand action color)

`primary` scale in Tailwind; `primary-600` is the brand color.

| Token | Hex | Use |
|---|---|---|
| `primary-600` | `#1a1a1a` | Primary buttons, active tab underline, bulk-action bar |
| `primary-700` | `#141414` | Primary button hover |
| `primary-500` | `#444444` | Focus rings on legacy `ui/` primitives |
| `primary-300` | `#ababab` | Completed stepper connectors (Intake) |
| `primary-200` | `#d1d1d1` | Chip borders on primary-tinted chips |
| `primary-100` | `#e8e8e8` | — |
| `primary-50`  | `#f7f7f7` | Primary-tinted chip backgrounds, app shell |

### 2.3 Secondary — Teal

`secondary-600` = `#0d9488` (full 50–900 teal scale exists). Used sparingly — mostly in the legacy admin/editor surfaces. Do **not** use teal for primary actions.

### 2.4 Status triads (semantic color)

The universal chip formula: `bg-{hue}-50 text-{hue}-700 border border-{hue}-200`.

| Meaning | Hue | bg / text / border hexes |
|---|---|---|
| Positive, verified, active, paid, confirmed-completed | `emerald` | `#ecfdf5` / `#047857` / `#a7f3d0` |
| Confirmed (appointments) | `green` | `#f0fdf4` / `#15803d` / `#bbf7d0` |
| Pending, warning, refunded, unverified-soft | `amber` | `#fffbeb` / `#b45309` / `#fde68a` |
| Failed, cancelled, unverified-hard, destructive | `red` | `#fef2f2` / `#b91c1c` (or `#dc2626`) / `#fecaca` |
| Checked-in, informational | `blue` | `#eff6ff` / `#1d4ed8` / `#bfdbfe` |
| Neutral, inactive, no-show | `slate` | `#f1f5f9` / `#64748b` / `#e2e8f0` |

Concrete assignments in the product:

- **Patient status:** active→emerald · inactive→slate (uses `slate-100` bg, `slate-500` text) · pending→amber
- **Appointment status:** confirmed→green · pending→amber · cancelled→red (`text-red-600`) · checked-in→blue · no-show→slate · completed→emerald
- **Insurance/eligibility:** verified/eligible→emerald · unverified/ineligible→red · pending→amber
- **Payments:** paid→emerald · refunded→amber · failed→red

### 2.5 Avatar palette

Patient avatars are initials on a `100`-tint circle with `700` text, assigned per patient:

violet `#ede9fe`/`#6d28d9` · blue `#dbeafe`/`#1d4ed8` · emerald `#d1fae5`/`#047857` · amber `#fef3c7`/`#b45309` · pink `#fce7f3`/`#be185d` · cyan `#cffafe`/`#0e7490` · orange `#ffedd5`/`#c2410c` · indigo `#e0e7ff`/`#4338ca`

Bulk/derived rosters fall back to neutral `bg-slate-100 text-slate-700`. Doctor avatars invert: solid `bg-{color}-400` circle with white initials.

### 2.6 Workflow node accents (the LIVE palette)

Each node type owns a `600`-shade accent used for its icon badge, its type label (at the `500` shade), and its config-panel header (selection rings are mostly charcoal — see §10):

| Node type | Accent | Hex |
|---|---|---|
| Trigger | `emerald-600` | `#059669` |
| Message (group) | `indigo-600` | `#4f46e5` |
| SMS | `blue-600` | `#2563eb` |
| Email | `violet-600` | `#7c3aed` |
| Delay | `orange-600` | `#ea580c` |
| Condition | `teal-600` | `#0d9488` |
| Landing page | `amber-600` | `#d97706` |
| End | `slate-700` | `#334155` |

> ⚠️ `tailwind.config.js` also declares a `node.*` color group (purple/pink/green…). It is **dead** — no component uses it. The table above is the real node language. (See §14.)

---

## 3. Typography

### 3.1 Families

| Tailwind class | Family | Role |
|---|---|---|
| `font-display` | **Plus Jakarta Sans** (400–800) | Headings, labels, buttons, data values, pills |
| `font-body` | **Plus Jakarta Sans** | Body and secondary text |
| `font-sans` | Plus Jakarta Sans | Default |
| `font-mono` | JetBrains Mono (400, 500) | Code, tokens |
| `font-email-serif` | Fraunces | Email-template rendering only |
| *(inline)* | DM Serif Display | Email node **preview headings** only (Workflow Builder email preview) — never UI chrome |

**One family, two semantic roles.** `font-display` vs `font-body` is a *semantic* split (weight/role), not a family split — both are Plus Jakarta Sans. Keep using the classes semantically so a future family split stays possible.

> ⚠️ Anything claiming YCC headings are "Public Sans" and body is "Inter" (including the in-app Typography page) is **wrong**. The product loads and renders Plus Jakarta Sans everywhere. (See §14.)

### 3.2 Scale (pixel-exact, as shipped)

| Size | Weight / class recipe | Role |
|---|---|---|
| 26px | `text-[26px] font-display font-bold tracking-[-0.5px] leading-[32px]` | Dashboard greeting H1 |
| 22px | `text-[22px] font-display font-bold tracking-[-0.4px]` | List-page H1 (Patients, Campaigns) |
| 20px | `text-[20px] font-display font-bold tracking-[-0.3px]` | Record-page H1 (patient profile name), big stat values |
| 18px | `text-[18px] font-display font-bold tracking-[-0.3px]` | Pane headers (messaging inbox) |
| 15px | `text-[15px] font-display font-bold tracking-[-0.2px]` | Card titles, Intake header title |
| 14px | `text-[14px] font-display font-bold` | Sub-card titles, node titles, empty-state lead |
| 13px | `text-[13px]` | Table primary text (`font-display font-semibold`), inputs (`font-body`) |
| 12.5px | `text-[12.5px]` | Body default (`font-body`), button labels (`font-display font-semibold/bold`) |
| 12px | `text-[12px] font-body` | Secondary text, table cell text |
| 11.5px | `text-[11.5px] font-body` | Hints, sidebar meta |
| 11px | `text-[11px]` | Pills (`font-display font-semibold`), meta/timestamps (`font-body text-slate-400`) |
| 10px | **Section label / eyebrow** — see below | Table headers, card section labels |

**Canonical section label (eyebrow):**

```
text-[10px] font-display font-bold text-slate-400 uppercase tracking-[0.5px]
```

Table column headers widen slightly to `tracking-[0.55px]`; sidebar cards go up to `tracking-[0.6px]`. Stay in the 0.5–0.6px band. (The codebase has over a dozen different tracking values for this label — don't add another. See §14.)

**Negative tracking rule:** headings ≥15px take `-0.2px` to `-0.5px` tracking, scaling with size. Body text never gets negative tracking.

---

## 4. Spacing, radii, elevation

### 4.1 Spacing rhythm

Base scale used everywhere: **2 / 4 / 6 / 8 / 10 / 12 / 14 / 16 / 20 / 24 / 32 px**.

| Zone | Value |
|---|---|
| Page gutter (hub content) | `px-6 py-4` (24 / 16) |
| Header horizontal padding | `px-8` (32) |
| Card padding | 14–20px (`p-3.5` … `p-5`); tab bodies `px-6 py-5` |
| Between cards in a stack | `gap-3` (12) or `gap-2` (8) for dense lists |
| Between page sections | `gap-5` (20) |
| Table cell gap | `gap-3` (12), row padding `px-4` |

### 4.2 Radii

| Radius | Class | Use |
|---|---|---|
| 8px | `rounded-lg` | Buttons, inputs, small tiles, menu rows |
| 12px | `rounded-xl` | Cards, table containers, nav items, alerts |
| 16px | `rounded-2xl` | Modals, popovers, workflow nodes, config panels, builder cards |
| 24px | `rounded-[24px]` | Workflow add-step floating menu |
| 28px | `rounded-[28px]` | Mobile device preview frame (Intake) |
| Full | `rounded-full` | Pills, avatars, filter pills, Intake search |

### 4.3 Elevation

| Level | Recipe | Use |
|---|---|---|
| 0 | `border border-slate-200` only | Most cards and inputs |
| 1 | `shadow-sm` + border | Cards on `slate-50`/`#f7f7f7` backgrounds, buttons |
| Header | `shadow-[0px_1px_1px_rgba(0,0,0,0.05)]` | The 64px workspace header |
| 2 | `shadow-md` | Selected/lifted workflow nodes |
| 3 | `shadow-xl rounded-2xl` | Popovers, dropdown panels, modals |
| 4 | `shadow-2xl` | Right-side drawers, workflow add-step menu |

Selection is a **ring, not a shadow**: `ring-1`/`ring-2` in the accent hue (e.g. `ring-primary-600/55` on Intake builder cards, per-type rings on workflow nodes).

> ⚠️ `shadow-node`, `shadow-node-hover`, `shadow-node-selected` exist in the config but are only referenced by dead code. Don't use them. (See §14.)

---

## 5. Iconography

- **Library: [lucide-react](https://lucide.dev)** — named imports only (`import { Search } from 'lucide-react'`). Never hand-draw SVGs; never mix icon sets.
- Stroke icons only, inheriting `currentColor`.

| Context | Size |
|---|---|
| Inside buttons / pills | 13 |
| Menu rows, quick actions, small tiles | 14–15 |
| Nav items, table row icons, input affordances | 15–18 |
| Chevrons / carets | 12–14 |
| Empty-state hero icon | 20 |

Icon tiles (list rows): `w-8 h-8 rounded-lg bg-slate-100 text-slate-600` with a size-15 icon. Larger feature tiles: `w-9 h-9` or `w-10 h-10`.

---

## 6. Motion

All motion is fast and easing-out. Available keyframe animations (Tailwind classes):

| Class | Effect | Duration |
|---|---|---|
| `animate-fade-in` | opacity 0→1 | 200ms ease-out |
| `animate-slide-up` | +10px rise & fade | 300ms ease-out |
| `animate-slide-right` | −10px slide & fade | 300ms ease-out |
| `animate-scale-in` | 0.95→1 spring `cubic-bezier(0.34,1.56,0.64,1)` | 200ms — modals |
| `animate-fade-up` | +8px rise & fade | 300ms ease-out — guided-flow cards |
| `animate-chip-in` | 0.92→1 pop | 140ms ease-out — chips |
| `animate-pulse` | opacity pulse | 2s loop |

Rules:

- Hover states: `transition-colors` (~120–200ms). Width/panel toggles: `transition-all duration-300`.
- Buttons that commit something important may press with `active:scale-[0.98]` (workflow Save & Continue).
- **No entrance animation on full pages** — only overlays and chips animate in.

---

## 7. Core components

These are the canonical recipes used across Workspace, Workflow Builder, and Intake. (The legacy `src/components/ui/` primitives use a parallel gray-based language for old admin screens — for new work, use the recipes below.)

### 7.1 Buttons

**Primary (charcoal):**
```
flex items-center gap-1.5 h-9 px-3.5 rounded-lg bg-primary-600 text-white
text-[12px] font-display font-bold hover:bg-primary-700 transition-colors shadow-sm
```
Variants: `h-9 px-4 text-[12.5px]` in forms; full-width sidebar CTA uses `h-9 w-full justify-center`.

**Secondary (outlined):**
```
flex items-center gap-1.5 h-9 px-3 rounded-lg border border-slate-200 bg-white
text-[12px] font-display font-semibold text-slate-600
hover:border-slate-300 hover:bg-slate-50 transition-colors shadow-sm
```

**Small/inline secondary:** `h-8 px-3 text-[12px]` — used inside cards (e.g. Reschedule, Verify eligibility).

**Icon button:** `w-9 h-9 rounded-lg border border-slate-200 bg-white text-slate-600 hover:bg-slate-50`, icon 15. Disabled: `disabled:opacity-40 disabled:cursor-not-allowed`.

**Workflow commit button (Save & Continue):**
```
w-full bg-slate-900 text-white font-display font-extrabold py-4 rounded-2xl
hover:bg-slate-800 active:scale-[0.98] shadow-lg shadow-slate-200
```

### 7.2 Inputs

**Text input / search (hub):**
```
pl-8 pr-4 py-1.5 text-[13px] font-body border border-slate-200 rounded-lg bg-slate-50
placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-slate-900/10
focus:border-slate-300 focus:bg-white transition-colors
```
Search icon: lucide `Search` size 13, absolutely positioned left-3. Form fields drop the sunken bg: `px-3 py-2 bg-white`.

Focus convention: hub uses `focus:ring-2 focus:ring-slate-900/10 focus:border-slate-300`; Intake uses `focus:ring-2 focus:ring-primary-500/20` (its sidebar search alone uses `/15`) — same visual weight, pick per module.

**Textarea:** same recipe + `resize-none rows={3}`.

### 7.3 Status pill

```
inline-flex px-2.5 py-0.5 rounded-full text-[11px] font-display font-semibold
capitalize whitespace-nowrap bg-{hue}-50 text-{hue}-700 border border-{hue}-200
```
Always include the border (some legacy chips dropped it — the border is canonical). Hues per §2.4.

### 7.4 Count badge

`min-w-[16px] h-4 px-1 rounded-full text-[10px] font-bold` — active context: `bg-slate-800 text-white`; inactive: `bg-slate-200 text-slate-600`. Only render when count > 0.

### 7.5 Filter pills & chips

- **Filter pill (segmented count filter):** `h-8 pl-3 pr-2.5 rounded-full border text-[13px] font-display font-semibold` — active `bg-slate-100 border-slate-200 text-slate-900 shadow-sm`, inactive `bg-white border-slate-200 text-slate-600 hover:border-slate-300 hover:bg-slate-50`; embeds a count badge.
- **Removable chip:** `h-[26px] rounded-full bg-slate-100` with an X affordance.
- **Data chip (Intake):** `animate-chip-in pl-3 pr-1.5 py-1.5 rounded-full bg-primary-50 border border-primary-200 text-[13px] font-display font-semibold text-primary-700`.

### 7.6 Cards

```
bg-white border border-slate-200 rounded-xl shadow-sm
```
Card header row: `flex items-center justify-between gap-3 px-5 py-3.5 border-b border-slate-100` with a 15px `font-display font-bold` title and an 11.5px `text-slate-400` hint right-aligned. Inner info cards drop the shadow: `rounded-xl border border-slate-200 bg-white p-3.5`.

### 7.7 Tables

- Container: card recipe (§7.6), `overflow-hidden` optional.
- Header row: `grid bg-slate-50 border-b border-slate-200 px-4 py-2.5 sticky top-0 z-20 shadow-sm`; cells use the eyebrow label at `tracking-[0.55px]`.
- Rows: **`h-[70px]`**, `border-b border-slate-100` (via `divide-y divide-slate-100`), hover `bg-slate-50/60`, `cursor-pointer`, `transition-colors`.
- First column may be sticky: `sticky left-[16px] z-10 bg-white group-hover:bg-slate-50/60`.
- Pagination: infinite scroll — render 12, load 10 more via an IntersectionObserver sentinel; footer `border-t border-slate-100 px-5 py-3 bg-slate-50/50` with "Showing X of Y".
- Compact 3-column data tables (audit log, payments): header `grid gap-2 px-3.5 py-2 bg-slate-50 border-b border-slate-200`, rows `py-2.5 border-b border-slate-100`.

### 7.8 Tabs

**Page-level (underline) tabs** — patient profile:
```
h-[38px] px-3 text-[12.5px] font-display font-semibold border-b-2 gap-1.5
active:  text-slate-900 border-primary-600
inactive: text-slate-500 border-transparent hover:text-slate-800
```
Leading lucide icon size 13; optional count badge (§7.4). Bar: `flex items-center gap-0.5 overflow-x-auto`.

**Panel (pill) tabs** — inside cards/panels: `h-8 px-3 rounded-lg text-[12.5px] font-display font-semibold`, active `bg-slate-100 text-slate-900`, inactive `text-slate-500 hover:bg-slate-50`.

### 7.9 Overlays

- **Modal:** centered, `bg-white rounded-2xl shadow-xl animate-scale-in`, header/footer separated by `border-slate-100`; backdrop dims. Sizes `max-w-sm` → `max-w-[90vw]`.
- **Dropdown / popover:** `bg-white border border-slate-200 rounded-2xl shadow-xl z-50` (notification panel `w-[340px]`, user menu `w-[220px]`, search results `min-w-[420px]`).
- **Slide-in panel (push-aside):** column that animates width `w-0 ↔ w-[320px]`/`w-[360px]` with `border-l border-slate-200 bg-white transition-all duration-300`; content keeps fixed width inside so it doesn't squish.
- **Right drawer (over content):** `fixed top-0 right-0 h-full w-[400px] bg-white shadow-2xl` (shipped in the admin shell's journey drawer; the 400px width matches Workflow config panels — reuse it for any new over-content drawer).
- **Confirm dialog:** small modal; destructive confirm button uses red only when truly destructive.

### 7.10 Menus

**Compact action menu** (three-dot row menus, `DropdownMenu`): panel `w-[220px] bg-white border border-slate-200 rounded-xl shadow-lg py-1.5`; rows `w-full text-left px-3 py-2 rounded-lg text-[13px] font-display font-semibold hover:bg-slate-50 transition-colors`; destructive rows separated by `border-t border-slate-100 my-1` and colored red. Canvas context menus use lighter rows: `px-3 py-2 text-[12px] font-body text-slate-700 hover:bg-slate-50`.

**Large popovers** (notifications, search results): `bg-white border border-slate-200 rounded-2xl shadow-xl` — bigger panel, bigger radius (§7.9).

Row hover affordances (three-dot triggers, drag handles) hide until `group-hover` (opacity 0→100).

### 7.11 Empty states

```
px-6 py-16 text-center
line 1: text-[14px] font-display font-semibold text-slate-400
line 2: text-[13px] font-body text-slate-300 mt-1
```
Line 1 states the situation ("No patients match your filters"); line 2 suggests the fix ("Try adjusting the search or filters above"). Optionally a `w-11 h-11 rounded-full bg-slate-100` icon circle above.

### 7.12 Inline confirmations vs toasts

**Workspace (hub)** confirms actions **inline, next to the trigger**, with a 3-second auto-dismiss:
`<span class="text-[11px] font-body text-emerald-600">Sent ✓</span>`
No toast host is mounted in the Workspace shell — use the inline pattern there.

**Intake and the legacy admin shell** mount a `ToastContainer` (`fixed bottom-4 right-4`, colored `50`-tint cards, 5s auto-dismiss) — toasts are sanctioned in those shells. Don't mix both patterns on one surface.

### 7.13 Alerts (sidebar callouts)

```
flex items-start gap-2.5 px-3.5 py-3 rounded-xl border
amber: bg-amber-50 border-amber-200, title text-amber-700
red:   bg-red-50 border-red-200,     title text-red-700
slate: bg-slate-50 border-slate-200, title text-slate-600
```
Icon 15 top-aligned; title `text-[12px] font-display font-bold` in the accent; body `text-[11.5px] font-body text-slate-600`.

### 7.14 Bulk action bar

Dark floating pill anchored over the table: `bg-primary-600 text-white rounded-2xl` with count + actions.

---

## 8. Page anatomy — Workspace (hub)

```
┌────────────┬──────────────────────────────────────────────┐
│  Sidebar   │  Header (64px, white, px-8, shadow 1px)      │
│  216px     ├──────────────────────────────────────────────┤
│  (#f7f7f7  │  Page topbar (white, px-6 py-4, border-b)    │
│  collapses ├──────────────────────────────────────────────┤
│  to 64px)  │  Content (bg-slate-50, px-6 py-4, scrolls)   │
└────────────┴──────────────────────────────────────────────┘
```

- **Shell:** `flex h-screen overflow-hidden bg-[#f7f7f7]`.
- **Sidebar (216px):** nav items `rounded-xl px-3 py-2`, active `bg-slate-100 text-slate-900 font-display font-bold`, inactive `text-slate-600`; icons 15–18. Houses the Create button, location picker, and utility widgets.
- **Header (64px):** global search (rounded-full, `bg-slate-100`), notifications, user avatar (`w-8 h-8 rounded-full`).
- **Page topbar:** 22px H1 left; right cluster = search input → filter → divider (`w-px h-5 bg-slate-200 mx-1`) → secondary buttons → one primary button. Below: filter pills row.
- **Content:** cards and tables per §7. Optional push-aside panels (checklist `w-[320px]`) sit right of content.
- **Deep links:** cross-module navigation uses router state (e.g. `openPatientId` into Messages) or direct routes — never hash fragments.

---

## 9. Patient profile page

The record-page pattern (Jira-style full page), reusable for any entity detail:

- **Sticky header block** (white, `px-8 pt-3.5`, `border-b`): breadcrumbs (12px, `text-slate-500 hover:text-slate-900`, `ChevronRight` 12 separators, current page `font-display font-semibold text-slate-900`) → identity row → tab bar.
- **Identity row:** 52px avatar · 20px bold name · status pill · MRN meta (11px `text-slate-400`) · demographics sub-line (12.5px `text-slate-500`, `·`-separated). Right cluster: prev/next icon buttons + "n of total" (11.5px), divider, secondary Message, primary Edit.
- **Tab bar:** underline tabs (§7.8), 11 tabs, count badges on data tabs.
- **Body:** `grid grid-cols-1 xl:grid-cols-[minmax(0,1fr)_300px] gap-5 max-w-[1440px] mx-auto px-6 pt-5 pb-10`. Left: one content card hosting the active tab. Right: sticky 300px sidebar — alerts (§7.13), "At a glance" key-value card (rows `py-[9px] px-4 border-t border-slate-50`; 12px label `slate-400` / 12.5px semibold value), an amount card with a full-width primary CTA, and a quick-actions list (`h-[34px] px-2.5 rounded-lg` rows, icon 14 `text-slate-400`).
- Below ~1200px the sidebar stacks under the content.
- **Behavior rules:** tab in the URL (`?tab=`), tab switch replaces card body only; quick actions perform the real action on arrival (run the check, focus the composer), not just a tab switch.

---

## 10. Workflow Builder

- **Canvas:** `#f7f8fa` background with a 24px dot grid (`radial-gradient(circle, #c8cdd6 1px, transparent 1px)`).
- **Node card:** fixed **320×96px**, `rounded-2xl border px-5 py-4 flex items-start gap-4`.
  - Icon badge: `w-10 h-10 rounded-full` solid accent (§2.6) with white icon.
  - Default surface: `bg-white border-slate-200`; trigger nodes tint `bg-emerald-50/50 border-emerald-200`; end nodes `bg-slate-50/50`.
  - Title 14px `font-display font-extrabold text-slate-900 leading-tight`; type label in the accent's `500` shade; meta/subtitle 11px `font-body text-slate-500`/`slate-400`.
  - **Selected:** `ring-1` + `shadow-md -translate-y-0.5` (lift, no color flood). Ring hue: trigger `ring-emerald-500`, message/group `ring-indigo-500`, end `ring-slate-500`; **all other types use charcoal `ring-primary-600`** — the accent lives in the icon badge and type label, not the ring.
  - **Incomplete:** orange dot badge (`w-3.5 h-3.5`) + `border-orange-300 ring-1 ring-orange-400`.
- **Group node:** 320px wide, `rounded-2xl border-2`, indigo identity (`bg-indigo-50` header, `border-indigo-200` → `ring-1 ring-indigo-500` selected, `ring-2 ring-indigo-300` drag-over).
- **Edges:** 2px paths — default `#94a3b8` (slate-400); condition branches color by outcome: Yes `#10b981`, No `#f87171`, with a 10px bold Yes/No label in the same color at the midpoint. Drag-preview edge: dashed (`6 3`) `#1a1a1a` at 50% opacity. A transparent 14px path underlays each edge as the hit target.
- **Config panel:** `w-[400px] bg-white rounded-2xl border border-slate-200 shadow-sm`; **colored header** in the node's accent (`text-white px-6 py-6 shadow-lg`, `w-12 h-12 rounded-2xl bg-white/20` icon badge, uppercase type pill); footer = the Save & Continue recipe (§7.1).
- **Add-step menu:** floating `w-[280px] bg-white rounded-[24px] shadow-2xl border border-slate-100`; rows `px-3 py-3 rounded-xl hover:bg-slate-50` with `w-9 h-9 rounded-xl` accent icon tiles.
- **Zoom controls:** bottom-right stack of three `w-8 h-8 bg-white border border-slate-200 rounded-lg` buttons (+ / − / reset) with a % readout; zoom range 0.3×–2×.

---

## 11. Intake module

- **Layout:** global admin sidebar + module sidebar side-by-side; shell `bg-[#f7f7f7]`.
- **Module sidebar:** `w-[272px] bg-[#fcfcfd] border-r border-slate-200`. Search is **rounded-full** `bg-slate-100`. Tree rows with rotating `ChevronRight` expanders; hover-revealed three-dot menus; drag handles (`GripVertical`) hidden until row hover.
- **Module header:** white, `px-6 py-3`, auto-height, 15px bold title — intentionally quieter than the hub header.
- **Builder cards** (screens & questions share one recipe):
  ```
  rounded-2xl border bg-white transition-colors
  selected: border-transparent ring-2 ring-primary-600/55 shadow-lg
  default:  border-slate-200 hover:border-slate-300
  ```
  Drag handle: `GripVertical` 16, `opacity-30` idle → full on card hover, `cursor-grab active:cursor-grabbing`.
- **Guided flow stepper:** header bar with numbered `w-6 h-6 rounded-full text-[11px] font-display font-bold` circles — completed `bg-primary-600 text-white`; connectors `h-px` (`bg-primary-300` done / `bg-slate-200` todo). Step body max-width 760px (1100px for wide steps).
- **Device preview frames:** desktop 760px gets the light frame (`rounded-2xl border border-slate-200`); tablet 620px and mobile 380px share the dark device frame (`rounded-[28px] border-4 border-slate-800` with a simulated notch bar: `h-6 bg-slate-800` + `w-16 h-1.5 rounded-full bg-slate-600`).

---

## 12. Voice, copy & interaction rules

- **Buttons & menu items:** Title Case ("Add Patient", "Collect Payment", "Send Intake Packet").
- **Section labels/eyebrows:** written normally, styled uppercase by CSS.
- **Status values:** lowercase in data, `capitalize` in CSS.
- **Meta separators:** middot with spaces — `Apr 12, 1990 · 34 yrs · Female`.
- **Dates:** `MMM D, YYYY` ("Apr 28, 2026").
- **Numbers in context:** "Showing 12 of 141 patients", "3 of 141".
- **Empty states:** two lines — fact, then suggestion (§7.11).
- **Confirmation language:** past-tense + check — "Sent ✓", "Verified ✓", "Merged ✓".
- **Destructive actions** always confirm first; merge/archive language names both records.
- **Honest recording:** system events must attribute the true actor (staff action ≠ patient action) — this is a healthcare product; the audit log renders whatever you record.

---

## 13. AI context block (copy-paste for vibe-coding)

Paste this into your AI tool as system/context before generating YCC UI:

```
You are building UI for YCC, a healthcare workspace app. React 18 + TypeScript + Tailwind + lucide-react.
STACK RULES: named lucide imports; Tailwind arbitrary values for exact px; no external CSS or UI kits.
FONTS: font-display and font-body both = Plus Jakarta Sans (semantic split). NEVER use Public Sans or Inter.
SHELL: app bg #f7f7f7; page content bg-slate-50; sidebar 216px; header h-[64px] white border-b border-slate-200.
COLOR: neutrals = Tailwind slate. Primary action = bg-primary-600 (#1a1a1a) hover bg-primary-700 (#141414),
white text. Color only for status: pills = bg-{hue}-50 text-{hue}-700 border border-{hue}-200 with
emerald=positive, amber=pending, red=failed/cancelled, blue=checked-in, slate=neutral/inactive.
TYPE SCALE: H1 22px/26px bold tracking -0.4/-0.5px; card title 15px bold; body 12.5px; secondary 12px;
meta 11px slate-400; eyebrow = text-[10px] font-display font-bold uppercase tracking-[0.5px] text-slate-400.
COMPONENTS: primary btn = h-9 px-3.5 rounded-lg bg-primary-600 text-white text-[12px] font-display font-bold
shadow-sm; secondary btn = h-9 px-3 rounded-lg border border-slate-200 bg-white text-slate-600 font-semibold;
input = py-1.5 text-[13px] border border-slate-200 rounded-lg bg-slate-50 focus:ring-2 focus:ring-slate-900/10;
card = bg-white border border-slate-200 rounded-xl shadow-sm; table rows h-[70px] hover:bg-slate-50/60;
pills rounded-full text-[11px] font-semibold capitalize; modal rounded-2xl shadow-xl animate-scale-in;
popover rounded-2xl shadow-xl border-slate-200; empty state = centered 14px slate-400 + 13px slate-300 lines.
RADII: 8px controls, 12px cards, 16px overlays/nodes, full pills/avatars. Borders over shadows; selection = ring.
MOTION: transition-colors on hover; overlays animate-scale-in 200ms; no page entrance animations.
ICONS: lucide, 13px in buttons, 14-15 menus, 15-18 nav/tables.
CONFIRMATIONS: inline "Done ✓" text (3s) next to the trigger, emerald-600, not toasts.
```

---

## 14. Known drift & traps

Things in the repo that will mislead you. This doc's recipes above are canonical; the items below are what to *avoid copying*.

| # | Trap | Reality |
|---|---|---|
| 1 | In-app Typography page says `font-display` = Public Sans, `font-body` = Inter | Both are **Plus Jakarta Sans** (tailwind.config.js). |
| 2 | In-app Colors page "Secondary Teal" swatches | Half the hexes are corrupted (charcoal values pasted into the teal ramp). Real teal: `secondary-600 #0d9488`. |
| 3 | In-app Colors page "semantic tokens" (`#172B4D`, `#DFE1E6`…) | Foreign (Atlassian-style) values used nowhere in the product. Use the slate ramp. |
| 4 | In-app Icons page (hand-drawn SVG set) | The product uses **lucide-react** exclusively. |
| 5 | `node.*` color tokens in tailwind.config.js and `--color-node-*` in globals.css (which also disagree with each other) | Both dead. Live node accents are §2.6. |
| 6 | `shadow-node*` utilities (defined twice with different values) | Only referenced by dead components. Live nodes use `ring` + `shadow-md`. |
| 7 | `spacing.sidebar` (280px) / `spacing.panel` (400px) tokens | Unused. Real widths: hub sidebar 216px, intake sidebar 272px, config panels/drawers 400px, add-step menu 280px. |
| 8 | `insuranceBadge` in PatientsPage drops the pill border | Canonical pill keeps the border (§7.3). |
| 9 | Over a dozen different `tracking-*` values on eyebrow labels | Canonical band: `0.5–0.6px` (§3.2). |
| 10 | H1 sizes drift per page (26/22/18/15px) | Intentional hierarchy by page type (§3.2) — don't invent new sizes between them. |
| 11 | `ui/` primitives (Button/Badge/Card/Input) use gray-based recipes without borders on badges | Legacy admin shell only. New surfaces use §7. |
| 12 | One stray `fontFamily: 'Public Sans, sans-serif'` inline style on the canvas's Yes/No edge labels | Public Sans is never loaded — it renders the fallback. Don't copy it; the font rule in §3.1 stands. |
| 13 | Search input radius: hub `rounded-lg` vs intake/global-search `rounded-full` | Both are sanctioned: **rounded-lg inside page topbars, rounded-full in sidebars/global chrome**. |

### Maintenance

- This file lives at `docs/YCC-DESIGN-SYSTEM-v1.0.md`. Change it via PR like code; the creator (Prithivkumar R) reviews design-system changes. Breaking revisions bump the version in the filename and title.
- When a new pattern ships in the product, add it here in the same release; when a recipe here and the code disagree, fix one of them — never let a third variant appear.
