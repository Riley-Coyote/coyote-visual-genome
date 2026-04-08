# coyote-visual-genome

A monochromatic, token-driven design system built for dark interfaces. Color only when purposeful — never decorative.

**[Live Site](https://riley-coyote.github.io/coyote-visual-genome/design-system.html)**

## Architecture

Three-tier color hierarchy:

- **Tier 1 — Neutral**: Backgrounds, text, borders. Pure white at varying opacity on dark surfaces. The monochromatic foundation that does 90% of the visual work.
- **Tier 2 — Semantic**: Green, amber, red, blue, purple. Functional meaning only — success, warning, error, informational, accent. If tone can communicate it, color doesn't appear.
- **Tier 3 — Brand/Identity**: Agent-luca, agent-vektor, agent-anima. Identity markers. Remove them entirely and the interface remains fully comprehensible.

## File Map

| File | Purpose |
|------|---------|
| `design-system.html` | Unified shell — tabbed iframe interface. Main entry point. |
| `design-system-foundation.html` | 11-chapter foundation document with live specimens and JS-computed WCAG grids. |
| `design-system-tokens.html` | Canonical token reference — the single source of truth for all CSS custom properties. |
| `design-system-components.html` | 10 components with spec cards, both density variants, interactive states. |
| `design-system-states.html` | 8 component types across 5 interactive states (resting, hover, focus, active, disabled). |
| `design-system-accessibility.html` | 30-cell contrast grid, text tier usage mapping, focus ring specimens, ARIA patterns. |
| `design-system-layout.html` | 4 layout contexts, container queries, fluid typography, density variants, grid system. |
| `claude-code-masterclass.html` | Masterclass on the Claude Code autonomous build protocol. |

## Principles

- Monochromatic by default — color only for semantic meaning
- Tones and values do the heavy lifting
- Minor third (1.2x) type scale from 14px base
- 4px base spacing grid
- CSS `@property` for animatable custom properties
- Prime-number breathing intervals for organic animation
- Dark mode only. No deep black. `#141414` is the darkest surface.

## Usage

Open `design-system.html` in a browser. Arrow keys or number keys 1-8 navigate between pages.
