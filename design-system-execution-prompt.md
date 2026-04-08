# Design System Evolution — Autonomous Execution Prompt

## Mission

Transform the existing design language from a style guide into a world-class, scalable design system. The canonical token set (Phase 1) is already complete at `GLOBAL-DESIGN-DOCS/design-system-tokens.html`. Your job is to build Phases 2-7: interactive states, accessibility, layout, components, the foundation document, and file propagation.

## Source of Truth

**`GLOBAL-DESIGN-DOCS/design-system-tokens.html`** — the canonical token reference (Phase 1, complete). Read the `:root` block at the top of this file FIRST. Every value you use must come from this block. Do not invent new tokens without documenting them.

**`GLOBAL-DESIGN-DOCS/design-system-evolution-plan.html`** — the full plan document. Read this to understand the rationale behind each phase.

**`luca-terminal/luca-terminal-design-language.html`** — the current 4,849-line design language guide. This is what Phase 6 will restructure and replace.

## Critical Constraints

- **Dark mode only.** No light mode. No `prefers-color-scheme` media queries.
- **No deep black.** `--bg-base: #141414` is the darkest body surface. Never use `#000000`, `#060608`, `#0a0a0c`, or anything below `#111111`.
- **No frameworks.** Vanilla HTML/CSS/JS. No React, Vue, Tailwind, or any build tool for the design system documents themselves.
- **Monochromatic by default.** Color only for semantic meaning (Tier 2) or agent identity (Tier 3). If something can be communicated through tone, it must be.
- **No decorative color.** Apply the Tier 3 test: remove all brand color. If comprehension breaks, the color usage is wrong.
- **Typography pairing rules:** Mono at `--type-xs` (10px) and `--type-sm` (12px) only. Always uppercase and letter-spaced (≥0.05em) when used as labels. Sans for everything `--type-base` (14px) and above.
- **Spacing on 4px grid.** All margins, padding, and gaps must use `--space-*` tokens. No magic numbers.
- **All animations use motion tokens.** `--ease-out`, `--ease-premium`, `--ease-spring`, `--ease-settle` for curves. `--dur-micro` through `--dur-slow` for UI timing. `--ease-settle` exclusively for breathing/organic animations.
- **6-level text hierarchy only.** `--ink`, `--text-primary`, `--text-secondary`, `--text-tertiary`, `--text-ghost`, `--text-invisible`. No `--text-body`, `--text-mid`, `--text-soft`, `--text-faint`, `--text-whisper`.
- **Font stacks:** `--font-sans` and `--font-mono` only. No other font declarations.
- **Code style:** No semicolons in JS. `const` over `let`. Never `var`. TypeScript strict when applicable.

## Architecture

All deliverables are self-contained HTML files in `GLOBAL-DESIGN-DOCS/`. Each file embeds its own CSS and JS (no external dependencies except CDN-hosted fonts). Files share the canonical token `:root` block by copying it verbatim from the source of truth.

### File structure after completion:
```
GLOBAL-DESIGN-DOCS/
├── design-system-tokens.html          ← Phase 1 (DONE — do not modify)
├── design-system-evolution-plan.html  ← Plan doc (DONE — do not modify)
├── design-system-states.html          ← Phase 2: Interactive states
├── design-system-accessibility.html   ← Phase 3: Accessibility framework
├── design-system-layout.html          ← Phase 4: Layout & density
├── design-system-components.html      ← Phase 5: Component library
├── design-system-foundation.html      ← Phase 6: THE foundation doc (replaces current guide)
├── claude-code-masterclass.html       ← Phase 7: Updated with canonical tokens
└── [historical files preserved as-is]
```

## Execution Protocol

### Core Loop: BUILD → VERIFY → FIX → VERIFY

Every stage follows this cycle:
1. Read this prompt's stage brief (self-contained — no other docs needed beyond the token source)
2. Build the implementation
3. Verify against the stage's acceptance criteria
4. Fix each failing criterion
5. Re-verify until all pass (max 5 iterations per failing check)
6. Commit: `git add -A && git commit -m "Design System Phase N: [description]"`
7. Move to next stage

### Subagent Delegation

**Delegate each stage to a subagent.** Pass:
- The stage brief from this document (self-contained)
- The canonical `:root` token block from `design-system-tokens.html`
- These constraints: "No semicolons in JS. Dark mode only. No frameworks. No deep black. Monochromatic by default. Color only for Tier 2 semantic or Tier 3 brand. All spacing from 4px grid tokens. All motion from motion tokens. 6-level text hierarchy."

For stages with independent sub-deliverables, delegate to parallel subagents then integrate.

### Failure Handling
- If a criterion fails 5 times: log as BLOCKED, continue with other criteria
- If >50% of criteria fail: review the token source to ensure you're reading it correctly
- Never silently skip a failure

---

## STAGE 1: Interactive State System

### Goal
Create `design-system-states.html` — a live specimen page defining and demonstrating hover, focus, active, and disabled states for every component archetype.

### What to Build

**1. State Matrix Definition**

Copy the state tokens from the canonical `:root` block:
```css
--state-hover-bg:     rgba(255, 255, 255, 0.04);
--state-hover-border: rgba(255, 255, 255, 0.10);
--state-hover-text:   rgba(255, 255, 255, 0.87);
--state-focus-ring:   0 0 0 2px var(--bg-base), 0 0 0 4px rgba(255, 255, 255, 0.16);
--state-active-bg:    rgba(255, 255, 255, 0.02);
--state-active-scale: 0.98;
--state-disabled-opacity: 0.35;
```

**2. Component Specimens (all interactive — hover, tab, click them)**

For each of these 8 component types, create a row of 5 specimens showing: resting, hover, focus, active, disabled.

| Component | Hover behavior | Focus behavior | Active behavior |
|-----------|---------------|----------------|-----------------|
| **Card** | bg → `--state-hover-bg`, border → `--state-hover-border` | Focus ring | bg → `--state-active-bg`, scale 0.98 |
| **Button (filled)** | Lighten bg by one step | Focus ring | Darken, scale 0.98 |
| **Button (ghost)** | bg → `--state-hover-bg` | Focus ring | bg → `--state-active-bg` |
| **Text link** | Color → `--text-primary` | Underline + focus ring | Color → `--text-secondary` |
| **Input field** | border → `--state-hover-border` | Focus ring + border → `--border-focus` | (N/A — inputs don't have press state) |
| **Toggle/switch** | Track lightens | Focus ring on track | Snap animation |
| **List item** | bg → `--state-hover-bg` | Focus ring | bg → `--state-active-bg` |
| **Icon button** | bg → `--state-hover-bg` (circular) | Focus ring (circular) | Scale 0.95 |

**3. Transition Specification**

Show the canonical transition shorthand that every interactive element should use:
```css
transition:
  background var(--dur-micro) var(--ease-out),
  border-color var(--dur-micro) var(--ease-out),
  color var(--dur-micro) var(--ease-out),
  box-shadow var(--dur-fast) var(--ease-out),
  opacity var(--dur-fast) var(--ease-out),
  transform var(--dur-fast) var(--ease-spring);
```

**4. State Composition Rules**

Document in prose:
- Hover and focus can coexist (hovering a focused element shows both)
- Active overrides hover visually
- Disabled overrides everything — no hover, no focus, no active
- Focus ring always uses the double-shadow approach (inner matches bg, outer is visible ring)
- All transitions use `--dur-micro` for visual changes, `--dur-fast` for spatial changes (scale, shadow)

### Page Structure
- Same layout as design-system-tokens.html: 860px max-width, page header, chapters
- Copy the canonical `:root` block verbatim
- Follows all design constraints (dark mode, monochromatic, spacing tokens, etc.)
- Page title: "Interactive States"
- Subtitle: explains the state matrix concept in one sentence

### Acceptance Criteria
1. File exists at `GLOBAL-DESIGN-DOCS/design-system-states.html`
2. `:root` block matches canonical token source exactly
3. All 8 component types have live specimens
4. First card specimen is actually hoverable, focusable (tab), and clickable
5. Focus ring visible when tabbing through specimens
6. Disabled specimens show `opacity: 0.35` and `cursor: not-allowed`
7. No color used outside Tier 1 (neutral) — this page is pure monochromatic
8. All spacing values come from `--space-*` tokens (grep for `px` values outside `:root` — should only find `0`, `1px` borders, and `2px`/`4px` in focus ring)
9. All font sizes come from `--type-*` tokens
10. All transitions use motion tokens
11. Page renders correctly in Chrome
12. No JS frameworks, no external CSS

---

## STAGE 2: Accessibility Framework

### Goal
Create `design-system-accessibility.html` — the accessibility chapter of the system, with live contrast calculators, tier documentation, and focus specimens.

### What to Build

**1. Computed Contrast Ratio Grid**

Build an interactive grid using JavaScript that computes ACTUAL contrast ratios (not hardcoded approximations). The formula for relative luminance:

```
L = 0.2126 * R + 0.7152 * G + 0.0722 * B
```

Where R/G/B are linearized: `c <= 0.04045 ? c/12.92 : ((c+0.055)/1.055)^2.4`

Contrast ratio: `(L1 + 0.05) / (L2 + 0.05)` where L1 > L2.

Grid: 6 text levels × 5 background levels = 30 cells. Each cell shows:
- Computed ratio (2 decimal places)
- WCAG badge: AAA (≥7:1), AA (≥4.5:1), AA-lg (≥3:1 for large text), Fail
- Color-coded: green (pass all), amber (large text only), red (fail)
- Live text sample in that color on that background

**2. Text Tier → Usage Mapping**

For each of the 6 text levels, create a card showing:
- The token name and opacity value
- Its accessibility tier (★★★, ★★, ★)
- **SAFE usage contexts** (what elements can use this level)
- **UNSAFE usage contexts** (what elements must NOT use this level)
- A live specimen of correct usage
- A live specimen of incorrect usage (crossed out / marked with ⚠)

Mapping:
| Token | Tier | Safe for | Not safe for |
|-------|------|----------|--------------|
| `--ink` | ★★★ | Everything | — |
| `--text-primary` | ★★★ | Everything | — |
| `--text-secondary` | ★★★ | Everything | — |
| `--text-tertiary` | ★★ | Large text (≥18px or ≥14px bold), mono labels at --type-xs uppercase | Body copy, links, buttons |
| `--text-ghost` | ★ | Decorative only (with `aria-hidden="true"`) | Any informational text |
| `--text-invisible` | ★ | Purely atmospheric | Any text a user needs to read |

**3. Focus Ring Specimens**

Show the focus ring on:
- Light background card (`--bg-base`)
- Dark inset card (`--bg-inset`)
- Medium elevated card (`--bg-elevated`)
- Overlay card (`--bg-overlay`)

The focus ring must be visible on ALL backgrounds. Demonstrate that the double-shadow approach (inner shadow matches bg, outer is the ring) works across the elevation stack.

**4. Semantic Color Accessibility**

Show each Tier 2 semantic color (green, red, amber, blue, purple) with its contrast ratio against `--bg-base` and `--bg-raised`. These colors are used for status indicators — they must meet at least AA-large (3:1).

**5. ARIA Pattern Reference**

A concise reference section documenting which ARIA attributes the system's components should use:
- Cards: `role="article"` or default (no special role needed unless interactive)
- Interactive cards: `role="button"` or `<button>` with `tabindex="0"`
- Toggles: `role="switch"` + `aria-checked`
- Dot grid (decorative): `aria-hidden="true"`
- Shimmer/breathing text (decorative): `aria-hidden="true"`
- Status badges: `role="status"` if live-updating

### Page Structure
- Same layout pattern as other system pages
- Copy canonical `:root` block
- JS for contrast ratio computation (no external libraries)
- Page title: "Accessibility"

### Acceptance Criteria
1. File exists at `GLOBAL-DESIGN-DOCS/design-system-accessibility.html`
2. Contrast grid has 30 cells with JS-computed ratios
3. Computed ratios are within ±0.2 of actual WCAG ratios (verify a few manually)
4. Every text tier has a usage card with safe/unsafe contexts
5. Focus ring visible on all 4 background levels
6. All 5 semantic colors have contrast ratios shown
7. ARIA reference section exists
8. No color used decoratively — all color on this page serves the accessibility documentation function
9. Page is itself accessible: proper heading hierarchy, all images have alt text, all interactive elements focusable

---

## STAGE 3: Layout System & Density Variants

### Goal
Create `design-system-layout.html` — defining layout contexts, density variants, responsive strategy, and grid utilities.

### What to Build

**1. Layout Contexts**

Define and demonstrate 4 layout contexts. For each, show a live wireframe specimen:

| Context | Max-width | Padding | Use case |
|---------|-----------|---------|----------|
| **Article** | 860px | `--space-20` top/bottom, `--space-10` sides | Long-form docs, guides, design system itself |
| **Panel** | 280-400px | `--space-4` | Side panels (Sovereign Mind), tool palettes |
| **Dashboard** | 100% (responsive grid) | `--space-6` gutter | Multi-card layouts, analytics, monitoring |
| **Canvas** | None (infinite) | None | Spatial UIs, node graphs, freeform layouts |

For Article: show the current page layout.
For Panel: show a narrow column with compact cards, chat messages, a mini input field.
For Dashboard: show a responsive CSS Grid with 3 columns that collapses to 2 then 1.
For Canvas: show a positioned-element demo with connected nodes.

**2. Density Variants**

Define two density modes via `data-density` attribute:

```css
[data-density="comfortable"] {
  --density-padding: var(--space-5);   /* 20px */
  --density-gap: var(--space-4);       /* 16px */
  --density-text: var(--type-base);    /* 14px */
  --density-label: var(--type-xs);     /* 10px */
  --density-radius: var(--radius-md);  /* 10px */
}

[data-density="compact"] {
  --density-padding: var(--space-3);   /* 12px */
  --density-gap: var(--space-2);       /* 8px */
  --density-text: var(--type-sm);      /* 12px */
  --density-label: 9px;               /* Below scale — exception for compact */
  --density-radius: var(--radius-sm);  /* 6px */
}
```

Show the SAME card component rendered at both densities side-by-side. The card should use `--density-*` tokens for all its sizing so it adapts automatically.

**3. Responsive Strategy**

Define and demonstrate:
- **Fluid typography** using `clamp()` for `--type-lg` through `--type-3xl`
- **Breakpoints**: 480px (mobile), 768px (tablet), 1024px (desktop), 1280px (wide)
- **Container queries** for components that respond to their container width, not viewport
- Show a card that re-layouts at different container widths

**4. Grid Utilities**

Define a minimal grid system for the Dashboard context:
```css
.grid { display: grid; gap: var(--density-gap); }
.grid-2 { grid-template-columns: repeat(2, 1fr); }
.grid-3 { grid-template-columns: repeat(3, 1fr); }
.grid-auto { grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); }
```

Show live grid specimens with cards that reflow.

**5. Spacing Composition Rules**

Document in prose:
- Within a component: use `--space-2` through `--space-5`
- Between sibling components: use `--space-3` through `--space-6`
- Between sections: use `--space-8` through `--space-12`
- Between major page regions: use `--space-16` through `--space-20`
- Never use `margin` on components — always `gap` on parents

### Acceptance Criteria
1. File exists at `GLOBAL-DESIGN-DOCS/design-system-layout.html`
2. All 4 layout contexts have live wireframe specimens
3. Density toggle exists — clicking switches all specimens between comfortable and compact
4. Card component adapts to density without component-level overrides
5. Fluid typography demo shows smooth scaling on window resize
6. Dashboard grid reflows at breakpoints
7. Container query demo responds to container width
8. All spacing uses `--space-*` tokens
9. Composition rules documented in prose
10. Page renders correctly at 375px, 768px, and 1280px viewports

---

## STAGE 4: Component Library

### Goal
Create `design-system-components.html` — 10 core components rebuilt on canonical tokens, each showing all interactive states, both densities, and its token dependencies.

### What to Build

For EACH of the 10 components below, create:
- A **spec card** listing: token dependencies, states supported, density behavior, accessibility requirements
- A **live specimen** in comfortable density with all states visible
- A **live specimen** in compact density
- The component must be actually interactive (hoverable, focusable, clickable where applicable)

### The 10 Components

**1. Card**
- Background: `--bg-raised`
- Border: `--border`
- Padding: `--density-padding`
- Radius: `--density-radius`
- Optional: `--shadow-sm`
- States: hover (bg + border lighten), focus (ring), active (darken + scale), disabled
- Regions: optional header, body, footer separated by `--border-subtle`

**2. Input**
- Background: `--bg-inset`
- Border: `--border` → `--border-focus` on focus
- Padding: `--space-3` vertical, `--space-4` horizontal
- Font: `--font-sans` at `--density-text`
- Placeholder: `--text-tertiary`
- States: resting, hover (border lightens), focused (focus ring + border-focus + optional glow), disabled
- Auto-grow behavior for textarea variant (JS: adjust height to scrollHeight)
- Include a specimen with the breathing glow (Tier 3 brand — agent-luca) and one without (pure monochromatic)

**3. Button**
Three variants:
- **Primary**: `--bg-elevated` bg, `--text-primary` text, filled
- **Secondary**: transparent bg, `--border` outline, `--text-secondary` text
- **Ghost**: no bg, no border, `--text-secondary` text, hover shows `--state-hover-bg`
- All: `--radius-sm`, `--space-2` vertical padding, `--space-4` horizontal, `--font-sans` at `--type-sm`, `--weight-semibold`, uppercase? No — sentence case with `--weight-medium`
- States: hover, focus, active (scale 0.98), disabled, loading (with dot animation)
- Loading state: 3 dots animating with staggered `--dur-breath` / 3 timing

**4. Code Block**
- Background: `--bg-inset`
- Border: `--border-subtle`
- Font: `--font-mono` at `--type-sm`
- Padding: `--space-4` `--space-5`
- Syntax colors: keywords `--blue`, strings `--green`, numbers `--amber`, functions `--purple`, comments `--text-ghost`
- Note: syntax colors use Tier 2 SEMANTIC colors, not Tier 3 brand. Keywords are NOT agent-colored.
- Optional line numbers in `--text-ghost`
- Collapsible wrapper using `<details>` with mono summary label

**5. Callout / Alert**
Four variants:
- **Neutral**: left border `rgba(255,255,255,0.10)`, bg `rgba(255,255,255,0.02)`, strong text `--text-primary`
- **Warning**: left border `--amber`, bg `--amber-dim`, strong text `--amber`
- **Error**: left border `--red`, bg `--red-dim`, strong text `--red`
- **Success**: left border `--green`, bg `--green-dim`, strong text `--green`
- All: 2px left border, `--radius-sm` on right corners, padding `--space-4` `--space-5`

**6. Badge / Tag**
- Neutral: `rgba(255,255,255,0.06)` bg, `--text-tertiary` text
- Semantic variants: green, red, amber (each uses `--[color]-soft` bg, `--[color]` text)
- Brand variant: `--agent-luca-dim` bg, `--agent-luca` text (Tier 3 — optional)
- Size: `--type-xs`, mono, uppercase, `--space-1` vertical, `--space-2` horizontal, `--radius-sm`

**7. Tooltip**
- Background: `--bg-overlay`
- Shadow: `--shadow-md`
- Radius: `--radius-sm`
- Text: `--text-secondary` at `--type-sm`
- Arrow: CSS triangle matching `--bg-overlay`
- Appears on hover/focus of a trigger element
- Entrance: `--dur-fast` `--ease-out`, fade + translate-y 4px
- Exit: `--dur-micro`
- Accessible: `role="tooltip"`, `aria-describedby` linking trigger to tooltip

**8. Dot Grid**
The signature 3×3 animation element. Build 3 variations in both sizes:
- **Inline** (3.5px dots, 2px gap — total ~14.5px, sits next to text)
- **Display** (5px dots, 3px gap — for standalone use)

Variations:
- Random Twinkle: each dot has unique prime-ish duration + delay
- Drift Wave: diagonal sweep with varied durations
- Firefly: long pauses, brief flares

All use `--ease-settle` for their animation timing function. All dots use `rgba(255,255,255,*)` — Tier 1 neutral. Decorative: `aria-hidden="true"`.

**9. Skeleton / Loading**
Content placeholders during loading states:
- Rounded rectangles matching content dimensions
- Background: `rgba(255,255,255,0.04)`
- Shimmer sweep: linear gradient highlight moving left-to-right, `--dur-breath` duration
- Variants: text line (various widths), card, avatar (circle), paragraph (3 lines)
- `aria-hidden="true"` + `aria-busy="true"` on parent

**10. Feed Item**
The Sovereign Mind observation feed pattern:
- Compact density by default
- Left: platform icon or dot grid (inline size)
- Center: content preview (1-2 lines, `--text-secondary`), source label (mono, `--type-xs`)
- Right: timestamp (`--text-tertiary`, `--type-xs`)
- Bottom border: `--border-subtle`
- Hover: `--state-hover-bg`
- Interactive: focusable, clickable
- Dwell time indicator: thin progress bar at bottom, `rgba(255,255,255,0.06)`

### Acceptance Criteria
1. File exists at `GLOBAL-DESIGN-DOCS/design-system-components.html`
2. All 10 components have spec cards + live specimens
3. Every component shown at both comfortable and compact density
4. All interactive specimens respond to hover, focus (tab), and click
5. Button loading state animation works
6. Tooltip appears on hover/focus with proper animation
7. Dot grid animations run smoothly (check for jank)
8. Code block uses Tier 2 semantic colors for syntax (NOT Tier 3 brand)
9. Input auto-grow works for textarea variant
10. Callout/alert shows all 4 variants
11. All spacing from `--space-*` tokens
12. All colors traceable to a tier (Tier 1/2/3)
13. Every decorative element has `aria-hidden="true"`
14. Page loads in under 2 seconds (no heavy assets)

---

## STAGE 5: Foundation Document

### Goal
Create `design-system-foundation.html` — THE definitive design system document. 11 chapters. This replaces the current `luca-terminal-design-language.html` as the primary reference.

### What to Build

This is the crown jewel. It combines everything from Phases 1-5 into a single, beautiful, authoritative document. It is not just documentation — it IS the design system, alive and demonstrable.

### Structure

**Read `design-system-tokens.html` for the token definitions, principles, and organic animation chapter.** These get folded into the foundation document along with content from the other phase deliverables.

The 11 chapters:

1. **Philosophy** — The 7 principles from the tokens page, expanded with rationale and counter-examples. What this system is not. Why monochromatic. Why biological rhythm. The legacy intent.

2. **Color System** — Three-tier classification with every swatch. Background elevation stack. The Tier 3 test explained with a before/after visual (same screen with and without brand color). Semantic color usage examples (status badges, alerts, syntax).

3. **Typography** — Type scale with live specimens. Font weight tokens. Text hierarchy with accessibility tiers. Typography pairing rules (sans as content voice, mono as structural voice). Fluid typography examples.

4. **Spacing & Layout** — Spacing scale visualization. Spacing composition rules (within components, between siblings, between sections). Layout contexts (article, panel, dashboard, canvas) with wireframes. Density variants with side-by-side specimens. Grid system. Responsive strategy.

5. **Motion** — Easing curves with animated specimens (hover to see). Duration scale. The breathing system: prime-number intervals visualized, the `@property` technique explained, the `--ease-settle` rule for organic animation. Live breathing border specimen. Dot grid variations. Shimmer text.

6. **Depth & Surface** — Background palette swatches. Elevation stack visualization. Border tokens. Shadow tokens on live cards. The principle: "flat surfaces, narrow band." Negative space philosophy.

7. **Interactive States** — The state matrix. Every state on every component type. The rule: "Components pick which properties, the system picks which values." Transition specification. State composition rules.

8. **Accessibility** — Contrast ratio grid (JS-computed). Text tier → safe usage mapping. Focus ring specimens on all backgrounds. Semantic color contrast. ARIA pattern reference. The principle: "if a screen reader should announce it, it can't use --text-ghost."

9. **Components** — All 10 components with spec cards, live specimens at both densities, all interactive states. Each component shows its token dependency list. The breathing input with and without Tier 3 glow.

10. **Signature Animations** — The animations that define the system's identity. Breathing border glow with all 8 prime-interval control points. 3×3 dot grid with all 3 variations at both sizes. Shimmer text. Skeleton loading. The reasoning window state machine (waiting → streaming → complete). Combined specimens showing multiple animations coexisting.

11. **Token Reference** — Complete lookup table. Every token, its value, its category, its tier. A copyable `:root` block. The single source of truth.

### Design of the Page Itself

This page must be the most beautiful document in the entire system. It practices what it preaches. Specific requirements:

- Page width: 860px (article context)
- The page header should be striking but restrained — large thin-weight title, muted subtitle, generous negative space
- Each chapter separated by generous spacing (`--space-16`) and the most subtle border (`--border-subtle`)
- Chapter numbers in `--text-ghost` mono xs — atmospheric, not prominent
- Chapter titles in `--ink` at `--type-xl` `--weight-light`
- Body copy in `--text-secondary` at `--type-base`
- Live specimens centered with comfortable padding and `--bg-raised` backgrounds
- The page should feel like a premium reference book — spacious, confident, precise
- TOC at the top as a 2-column grid of links
- Smooth scroll on anchor links
- All specimens actually interactive

### Content from Previous Phases

Pull and integrate specimens from:
- `design-system-tokens.html` — principles, palette, text hierarchy, type scale, spacing, weights, motion, borders/depth, color tiers, interactive states, organic animation
- `design-system-states.html` — interactive state specimens
- `design-system-accessibility.html` — contrast grid, usage mapping, focus specimens
- `design-system-layout.html` — layout context wireframes, density specimens, grid demos
- `design-system-components.html` — all 10 component specimens

Do NOT just concatenate the files. Restructure, rewrite prose where needed, ensure narrative flow between chapters. Each chapter should feel like it builds on the previous one.

### Acceptance Criteria
1. File exists at `GLOBAL-DESIGN-DOCS/design-system-foundation.html`
2. All 11 chapters present with live specimens
3. TOC with working anchor links to every chapter
4. All specimens interactive (hover, focus, click where applicable)
5. Page uses canonical token `:root` block verbatim
6. No color outside the tier system
7. No spacing outside the `--space-*` tokens
8. No font sizes outside the `--type-*` tokens
9. Typography pairing rules followed throughout (mono only at xs/sm)
10. Breathing border glow with all 8 prime-number intervals works
11. Dot grid all 3 variations animate
12. Contrast grid computes ratios via JS
13. Density toggle switches components between comfortable and compact
14. Page renders correctly at 375px, 768px, 1280px
15. Total file size under 300KB (no external assets except fonts)
16. The page is beautiful. Not just correct — beautiful. If it doesn't feel like a premium reference, iterate on spacing, typography, and negative space until it does.

---

## STAGE 6: Propagation & Migration

### Goal
Update all actively-used files to use the canonical token set. Retire duplicates. Sync GLOBAL-DESIGN-DOCS and luca-terminal.

### What to Do

**1. Update `claude-code-masterclass.html`** (both copies)
- Replace `:root` block with canonical tokens
- Map all old text levels to new 6-level hierarchy
- Map old `--accent`/`--accent-dim`/`--accent-glow` to appropriate tier:
  - Code keyword highlighting → `--blue` (Tier 2 semantic)
  - File tree important → `--text-primary` (Tier 1) or `--amber` (Tier 2 if it means "attention")
  - Callout strong → `--text-primary` (Tier 1 — neutral callouts)
- Replace hardcoded font sizes with `--type-*` tokens
- Replace hardcoded spacing with `--space-*` tokens
- Replace hardcoded easings/durations with motion tokens
- Verify: page looks correct, no visual regressions

**2. Copy foundation document to luca-terminal/**
```
cp GLOBAL-DESIGN-DOCS/design-system-foundation.html luca-terminal/luca-terminal-design-language-v2.html
```
(Keep v1 for reference. Don't delete the original.)

**3. Copy all Phase 2-5 files to luca-terminal/**
```
cp GLOBAL-DESIGN-DOCS/design-system-states.html luca-terminal/
cp GLOBAL-DESIGN-DOCS/design-system-accessibility.html luca-terminal/
cp GLOBAL-DESIGN-DOCS/design-system-layout.html luca-terminal/
cp GLOBAL-DESIGN-DOCS/design-system-components.html luca-terminal/
```

**4. File Audit**

Check for any files in `GLOBAL-DESIGN-DOCS/` or `luca-terminal/` that still use the OLD token set (deep black palette, 10-level text hierarchy, `--luca` instead of `--agent-luca`). List them. Do NOT modify historical reference files — only flag actively-used files that need updating.

Search patterns for old tokens:
- `--bg-void: #060608` or `--bg-deep: #0a0a0c` (old deep black)
- `--text-body` or `--text-mid` or `--text-soft` or `--text-faint` or `--text-whisper` (old hierarchy)
- `--luca:` without `--agent-` prefix (old naming)
- `rgba(220, 219, 216` or `rgba(244, 243, 240` or `rgba(210, 208, 204` (old warm tints)

**5. Update GLOBAL-DESIGN-DOCS index**

If a README or index file exists, update it to list the current canonical files and their purposes.

### Acceptance Criteria
1. `claude-code-masterclass.html` uses canonical tokens (both copies)
2. Foundation document copied to luca-terminal
3. All Phase 2-5 files copied to luca-terminal
4. File audit complete — list of files still using old tokens documented
5. No actively-used file references `--bg-void: #060608`
6. No actively-used file uses the old 10-level text hierarchy
7. Masterclass page renders correctly after migration
8. All copies in sync between GLOBAL-DESIGN-DOCS and luca-terminal

---

## Quality Gates

After EACH stage is complete, before moving to the next:

1. **Visual review**: Open the HTML file in Chrome. Does it look beautiful? Is spacing generous and rhythmic? Is the text hierarchy clear? If anything feels "off," iterate.
2. **Token audit**: Grep the file for hardcoded values. Every `px` value outside `:root` should be either `0`, `1px` (borders), `2px`/`4px` (focus ring), or `50%`/`9999px` (circles). Every color should reference a `--` variable. Every font-size should use `--type-*`. Every spacing should use `--space-*`.
3. **Interaction check**: Tab through the page. Every interactive element should have a visible focus ring. Every hover should produce a visual change. Nothing should be dead.
4. **Principle check**: Apply the 7 principles. Is there any decorative color? Any mechanical-feeling animation? Any element that doesn't earn its presence? Any ad-hoc spacing that doesn't come from the grid?

## Final Note

The goal is not correctness. The goal is beauty. The tokens and constraints exist in service of a design language that aspires to be one of the most elegant in existence. Every page you produce should feel like it was designed by someone who cares deeply about craft. Generous negative space. Precise typography. Restrained color. Organic motion. If a page is technically correct but doesn't feel premium, it's not done.
