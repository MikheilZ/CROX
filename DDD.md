# CROX — Design Decision Document

**The one-liner:**
> "A multi-page engineering-agency site rebuilt as a learning project: pixel-matched to a Framer original, zero JavaScript except the Tailwind runtime, and every interaction done in pure CSS."

---

## The decisions

### 1. No JavaScript
**What:** Every interaction is CSS-only — hamburger menu is a checkbox + `:has()` scroll lock, the pinned scroll section is stacked `position: sticky` panels, reveals run on `animation-timeline: view()`, the accordion is `peer-checked` grid-rows collapse.
**Say:** *"If CSS can fake it, we don't write JS for it."*

### 2. One allowed script: Tailwind v4 browser build
**What:** `<script src=".../@tailwindcss/browser@4">` + an inline `<style type="text/tailwindcss">` holding a per-page `@theme` (colors, fonts, the three screens, keyframes). No build step.
**Say:** *"Tailwind configured in-page, no toolchain — utilities everywhere, theme tokens at the top."*

### 3. Semantic hooks beside utilities
**What:** Every component keeps its name (`.work-card__media`, `.reveal`, `.nav-toggle`) alongside the utility classes — the gates, shared CSS and QA scripts target them.
**Say:** *"Utilities style it, semantic names hook it."*

### 4. Plain CSS only where Tailwind can't reach
**What:** `css/tw-shared.css` holds the residue: `@font-face`, selection/focus, `:has()` menu lock, the Safari gates, reduced-motion fallbacks.
**Say:** *"Shared residue in one small file; everything else is utilities."*

### 5. Exactly three breakpoints
**What:** `≥1080` desktop · `720–1079` tablet · `500–719` phone · below **500 the page locks** (`min-width: 500px`) and scrolls horizontally instead of reflowing.
**Say:** *"Three screens — 1080, 720, 500 — and 500 is the floor."*

### 6. The pinned scroll illusion
**What:** The "How we work" section is three `100svh` sticky siblings in one tall parent: each pins at `top: 0` while the next DOM-sibling wipes up over it (DOM order = paint order, no z-index), then the parent's bottom edge releases the last one.
**Say:** *"Stacked sticky panels: the page never stops scrolling — the pinned card just hides it."*

### 7. Safari font gates
**What:** The dev Mac's Safari won't load webfonts (Helvetica runs ~9–13% wider), so hero fit-text has hand-sized `html`-prefixed fallback rules at each breakpoint.
**Say:** *"Fit-text titles get a Helvetica-sized escape hatch."*

### 8. Geometry as proof
**What:** A Playwright harness diffs every section's height at 1440/1199/768/390 against a captured baseline of the old build; tolerances only where the old build itself drifted, each documented in the script.
**Say:** *"Not 'looks right' — measured right, against the previous build, every section, every width."*

---

## The elevator version (30 seconds, memorize this)

> "CROX is a static multi-page site built to match a Framer original pixel-for-pixel.
> The constraint was no JavaScript, so all the life is CSS: a checkbox menu, scroll-driven
> `view()` animations, and a pinned scroll section made of stacked sticky panels.
> Styling is Tailwind v4 loaded from one browser script with an inline `@theme` — no build step —
> and the site runs on exactly three breakpoints: 1080, 720, and a 500px floor.
> Every page was verified by a headless harness that measures section geometry against a captured baseline."
