# Task: Create GitHub Repository and Deploy Design System to GitHub Pages

## Context

You are in the `GLOBAL-DESIGN-DOCS` directory. It contains a complete design system — HTML specimen pages, a shell page that unifies them into a tabbed interface, reference documents, and supporting assets. Your job is to turn this directory into a GitHub repository and deploy it as a live GitHub Pages site.

## What's in this directory

**Core design system (canonical):**
- `design-system.html` — The unified shell page. Loads all canonical pages in a tabbed iframe interface. This is the main entry point.
- `design-system-foundation.html` — Crown jewel. 11-chapter foundation document with live specimens, JS-computed WCAG grids, breathing animations, density toggle.
- `design-system-tokens.html` — Canonical token reference with all CSS custom properties, live specimens, contrast ratios, organic animation chapter.
- `design-system-components.html` — 10 components with spec cards, both density variants, interactive demos.
- `design-system-states.html` — 8 component types × 5 interactive states.
- `design-system-accessibility.html` — JS-computed 30-cell contrast grid, ARIA pattern reference, focus ring specimens.
- `design-system-layout.html` — 4 layout contexts, container queries, fluid typography, density variants.

**Reference / historical:**
- `claude-code-masterclass.html` — Masterclass document on the Claude Code autonomous build protocol.
- `design-system-evolution-plan.html` — 7-phase plan that led to the current system.
- `design-system-execution-prompt.md` — The autonomous execution prompt that Claude Code used to build the system.
- `index.html` — A file index page (Claude Code created this). The shell (`design-system.html`) supersedes it as the primary entry point.
- `component-gallery.html`, `design-identity.html`, `design-identity-proposals.html`, `luca-terminal-design-language.html`, `riley-design-guide.html`, `riley-master-design-language.html`, `vektor-design-system.html` — Older design explorations. Historical artifacts, kept for reference.
- `DESIGN_REVIEW_SETUP.md` — Setup notes from a previous review session.
- `references-mockups/` — Directory with reference mockup files.
- `*.png` files — Screenshots from foundation document review.

## Steps

### 1. Initialize Git repo

```bash
cd /path/to/GLOBAL-DESIGN-DOCS
git init
```

### 2. Create `.gitignore`

```
.DS_Store
.playwright-mcp/
*.swp
*~
```

### 3. Create a proper `README.md`

Write a README that reflects the quality of the system. It should include:

- **Title**: "coyote-visual-genome"
- **One-line description**: A monochromatic, token-driven design system built for dark interfaces. Color only when purposeful — never decorative.
- **Live site link**: `https://coyote.github.io/coyote-visual-genome/design-system.html`
- **Architecture section**: Brief explanation of the token hierarchy:
  - Tier 1 (Neutral): backgrounds, text, borders — the monochromatic foundation
  - Tier 2 (Semantic): green/amber/red/blue/purple — functional meaning only
  - Tier 3 (Brand/Identity): agent-luca, agent-vektor, agent-anima — identity markers, removable without breaking comprehension
- **File map**: List the canonical files with one-line descriptions
- **Design principles** (brief, not exhaustive):
  - Monochromatic by default, color only for semantic meaning
  - Tones and values do the heavy lifting
  - Minor third (1.2×) type scale from 14px base
  - 4px base spacing grid
  - CSS @property for animatable custom properties
  - Prime-number breathing intervals for organic animation
- **How to use**: "Open `design-system.html` in a browser. Arrow keys or number keys 1-8 navigate between pages."
- Keep the tone confident and minimal. No unnecessary badges or shields. This is a design system, so the README should reflect its values — clean, purposeful, no decoration.

### 4. Set up the GitHub repository

```bash
# Check if gh is authenticated
gh auth status

# Create the repo — public, with description
gh repo create coyote-visual-genome --public --description "Monochromatic token-driven design system for dark interfaces" --source . --push

# If the above doesn't work (some gh versions), do it in steps:
# gh repo create coyote-visual-genome --public --description "Monochromatic token-driven design system for dark interfaces"
# git remote add origin https://github.com/coyote/coyote-visual-genome.git
```

**Important**: The repo name MUST be `coyote-visual-genome`. Do not change it.

### 5. Stage and commit everything

```bash
git add -A
git commit -m "Initial commit: complete design system with token architecture, components, accessibility, and unified shell"
```

### 6. Push to GitHub

```bash
git push -u origin main
```

If the branch is called `master` instead of `main`, push to whatever branch exists.

### 7. Enable GitHub Pages

```bash
# Enable Pages from the main branch, root directory
gh api repos/{owner}/{repo}/pages -X POST -f "source[branch]=main" -f "source[path]=/"
```

If that API call fails (Pages might already be enabled, or the API format might differ), try:

```bash
gh api repos/{owner}/{repo}/pages -X PUT -f "source[branch]=main" -f "source[path]=/"
```

Or use the `gh` built-in if available:

```bash
gh repo edit --enable-pages --pages-branch main --pages-path /
```

### 8. Verify deployment

```bash
# Check Pages status
gh api repos/{owner}/{repo}/pages

# The site URL will be in the response. It may take 1-2 minutes to deploy.
# Expected: https://coyote.github.io/coyote-visual-genome/
```

Print the final live URL when done.

### 9. Quick smoke test

After Pages reports deployed, verify the main entry point is accessible:

```bash
curl -s -o /dev/null -w "%{http_code}" "https://<username>.github.io/<repo-name>/design-system.html"
```

A 200 means success. A 404 means Pages hasn't propagated yet — wait 60 seconds and retry once.

## Verification checklist

When you're done, confirm:
- [ ] Git repo initialized with clean `.gitignore`
- [ ] README.md exists and looks professional
- [ ] All HTML, MD, PNG files committed (no `.DS_Store`, no `.playwright-mcp/`)
- [ ] Repo is public on GitHub
- [ ] GitHub Pages is enabled on `main` branch, root path
- [ ] Live URL is printed and accessible (or noted as "deploying, check in 2 minutes")

## Constraints

- Do not modify any HTML files. Push them exactly as they are.
- Do not add any build tools, bundlers, CI/CD pipelines, or package.json. This is a static site — HTML files served directly.
- Do not create a Jekyll `_config.yml` or any static site generator config. Raw HTML is the point.
- The `.nojekyll` file should be created in the repo root to tell GitHub Pages to skip Jekyll processing (important because some filenames have underscores or special characters).

```bash
touch .nojekyll
```

Add this in step 5 alongside the `.gitignore`.
