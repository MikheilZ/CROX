# CROX — How Each Page Was Built

Companion to `DDD.md`: what every major segment is made with, and why. Short by design — one line per idea.

**The site-wide grammar** (applies everywhere below): a **4px ink grid** — every page is a stack of blocks separated by `gap-1` (4px) hairlines, paper/ink/brand palette, `@theme` tokens per page, utilities in markup, semantic class names kept as hooks, and shared residue (fonts, Safari gates, menu lock, reveals) in `css/tw-shared.css`.

---

## index.html — home (hand-written CSS: `css/base.css` + `css/home.css`)

| Segment | Built with | Why |
|---|---|---|
| **Hero** | CSS grid, `clamp()`-free fit-text title (`vw` sizes + a Safari Helvetica gate in `tw-shared.css`); badge/sequence/status are absolutely positioned art | The title must span edge-to-edge without JS measuring; gate covers the no-webfont fallback |
| **Video band** | Plain `<video autoplay muted loop playsinline>` + poster | Autoplay needs no JS when muted; poster paints before load |
| **Showreel modal** | `:target` modal — opens via `href="#reel"`, closes via `href="#showreel"` | The one pure-CSS dialog pattern: URL fragment is the state |
| **Intro** | Panel grid + pinstripe/barcode decorations, a marquee (duplicated track, `translateX` keyframes), the rail animates on `animation-timeline: view()` | Decoration is background-image/clip; scroll-scrubbed entrance is free progress, no JS |
| **Work / Services strips** | Grid of media cards / service rows with hover states | Reuses the same card language as the dedicated pages |
| **Infra** | Card grid with SVG line drawings, strokes drawn via `stroke-dashoffset` on a `view()` timeline | Line-art "draws itself" as it enters the viewport |
| **Process ("How we work")** | **3 stacked sticky panels**: each `100svh`, `position: sticky; top: 0`, siblings in one tall parent — next panel scrolls up over the pinned one (DOM order = paint order, no z-index) | The pinned-scroll illusion with zero JS |
| **Philosophy / Blog** | Dense cell grids with hairline borders | Keeps the "engineer's ledger" texture |
| **Footer** | Ink block, orange wordmark, CTA band, link columns, legal row | Same grid grammar, terminal emphasis |
| **Mobile menu** | Hidden checkbox + `label` hamburger; `body:has(.nav-toggle:checked)` locks scroll; bars morph to ✕ via `:checked` CSS | Full menu behavior without a line of JS |

## work.html

| Segment | Built with | Why |
|---|---|---|
| **Hero** | `lg:grid-cols-[minmax(0,1.542fr)_minmax(0,1fr)]` split — title left, dense description right; fit-text + Safari gate | Split matches the Framer original; `minmax(0,…)` stops text from blowing out the track |
| **List head** | `h-14` flex strip, `>>>>><<<<` glyph stream on the right | The site's section-divider motif |
| **Project grid** | `md:grid-cols-2` of `work-card`s: media `aspect-[714/476]`, orange 3px underline via `after:` that `scale-x-0 → 100` on hover, image `scale/contrast` drift on a `group-hover`, fixed-height body with clipped 2-line summary | Hover language shared by every card on the site |

## services.html

| Segment | Built with | Why |
|---|---|---|
| **Hero** | `lg:grid-cols-[minmax(0,641.7fr)_minmax(0,786.3fr)]` split, fit-text via container units `text-[22.5cqw]` on a `@container` | Font-size follows the *column*, not the viewport — closest CSS gets to Framer's fit-text |
| **Engagement models** | Same custom-fraction grid, three model cards + a hatch-pattern tile (`repeating-linear-gradient`) | Pattern tile breaks the card monotony, still pure CSS |
| **CTA** | Orange band, copy left / dark button right, button fill slides up on hover (`before:` pseudo, `translate-y`) | Terminal nudge on every page |

## service.html (one service, deep-dive)

| Segment | Built with | Why |
|---|---|---|
| **Tabs** | Radio inputs + `peer-checked:` — the "page" switcher is one HTML file, sections swap by `:checked` | CSS-only tab navigation between three service detail views |
| **Panel** | `lg:grid-cols-[minmax(0,502.7fr)_minmax(0,925.3fr)]`; media frames sized per breakpoint (`max-md/md/lg`) | The original's exact asymmetric split preserved at all three screens |
| **Scope / Facts** | `md:grid-cols-4` label/value cells and a custom-fraction facts grid | Ledger tables, no borders needed |
| **Related work + CTA** | The shared `work-grid` cards and orange CTA band | Consistency across pages |

## process.html

| Segment | Built with | Why |
|---|---|---|
| **Hero** | Paper panel, fit-text title + Safari gate, scroll-progress ticker | Ticker says "how we work" without a paragraph |
| **Facts** | `grid-cols-2 lg:grid-cols-4` stat cells | Two-up on phone, four-up on desktop, one rule each |
| **Story zones** | Big editorial blocks; phase 3 carries an **orange slab + 5 white pills** (Build/Test/Stress/Iterate/Sign-off) as a flex row | The one loud color moment on the page |
| **Gates** | `lg:grid-cols-[minmax(0,641.7fr)_minmax(0,786.3fr)]`, numbered gate cards with fill bars | Gate = checklist = bar, the metaphor writes itself |
| **Deliverables** | Rows are `flex-col` stacking below 1080, `flex-row` with fixed label column (`lg:flex-[0_0_200px]`) at desktop | Fixed columns only exist where they fit |
| **FAQ accordion** | Checkbox + `peer-checked:` + `grid-template-rows: 0fr → 1fr` collapse (child `overflow-hidden`) | The smoothest JS-free height animation there is |
| **CTA** | Shared orange band | — |

## about.html

| Segment | Built with | Why |
|---|---|---|
| **Hero** | `lg:grid-cols-[minmax(0,754fr)_minmax(0,674fr)]` split, fit-text + gate | Same family as services/work heroes |
| **Photo** | `aspect-[1.6/1]` tablet crop, `lg:aspect-[2/1]` desktop — `lg:` must override `md:` at 1440 | Tailwind gotcha documented in code: desktop overrides are `lg:` |
| **Principles** | Custom-fraction grid of principle cells | Ledger texture |
| **Milestones** | Single-column flex rows, year left / text right | A timeline that reads like a spec sheet |
| **Team** | `md:grid-cols-2 lg:grid-cols-4` with a pattern tile mixed in | Same hatch motif as services |
| **CTA** | Shared orange band | — |

## case-study.html

| Segment | Built with | Why |
|---|---|---|
| **Hero** | Flex column on paper — meta row (industry/year), 60/72 title, lede | Case pages are the quiet ones; no split needed |
| **Cover** | `aspect-[1.4/1]` phone → `[1.6/1]` tablet (`max-h-720`) → `[2/1]` desktop; `animate-cover-in` settles the zoom on load | One photo, three crops, one entrance |
| **Facts** | `md:grid-cols-4` `<dl>` cells | Ledger again |
| **Results** | Three ink metric cards; numbers `animate-metric-in` on `animation-timeline: view()` | The result is the punchline — it lifts in when you reach it |
| **Editorial** | Fixed `max-w-[600px]` reading column on white | Long-form prose wants one comfortable measure |
| **Gallery** | Two 3:2 crops, wipe open from the top on a `view()` timeline, hover language matches work cards | Same hover everywhere = same site |
| **CTA + More projects** | Shared orange band + the standard `work-grid` | Funnel continues |

## case-study-humanoid.html / case-study-assembly.html / case-study-motor-controller.html

Generated from the gantry template (`_ref/gen_case_pages.py`) — identical anatomy, real copy from the original, covers reuse each project's thumbnail, gallery images downloaded from the original into `assets/media/`. The controller's "−40 to +85 °C" metric drops `whitespace-nowrap` so it wraps instead of overflowing narrow columns.

## journal.html

| Segment | Built with | Why |
|---|---|---|
| **Hero** | `Journal` title + lede on paper | The site's index-page voice |
| **Featured entry** | Full-width card, `lg:grid-cols-2` media + body on the 4px grid | One lead story gets more room than the list |
| **All entries** | `md:grid-cols-3` post cards — the `work-card` anatomy with "Read article" and a "3 min read" tag | Both indexes read as one site |

## article.html

| Segment | Built with | Why |
|---|---|---|
| **Hero** | The case-page anatomy: meta row (category · date · read time), 60/72 title, lede | An article is a case study for an idea |
| **Body** | The 600px `case-body` reading column; the review questions render as `→` bullets in brand orange | One reading template everywhere |
| **More entries** | Shared strip + two post cards | Same pattern as "More projects" |

## careers.html

| Segment | Built with | Why |
|---|---|---|
| **Hero** | `Careers` title + lede | Index-page voice |
| **Open positions** | Four role rows in the `work-index` grammar — number + (discipline · location · type) tags, title + arrow; only number/arrow react on hover | The two ledgers (work, roles) share one row language |
| **Why engineers stay** | `lg:grid-cols-4` perk cells | Ledger cells again |
| **CTA** | Shared orange band → `contact.html` | — |

## job.html

| Segment | Built with | Why |
|---|---|---|
| **Hero** | Case anatomy with the role's facts as the meta row | Same hero voice |
| **Body** | 600px reading column: The role / What you'll do / What you bring | Short-form of the case editorial |
| **Other positions** | Role rows → back to `careers.html` | One detail page covers the type; the index is one hop away |

## contact.html

| Segment | Built with | Why |
|---|---|---|
| **Hero** | Plain title + lede | The one page that talks instead of shows |
| **Channels** | Three ledger cells: `mailto:` email, `tel:` phone, address + hours | Real links, no forms, no scripts |
| **What happens next** | Shared strip + three dark step cards, meta as `→` pills (Reply 2 days / 30-min call / 1-week plan) | The funnel in the site's pill vocabulary |

## 404.html

The one invented page (the original has none): a quiet paper panel, an oversized `404` in display type, one orange way out. Same chrome, no nav state.

## Batch 2 — the type-complete tail (9 pages)

All generated from the templates above (`_ref/gen_batch2.py`) — zero new layouts, one anatomy per type:

| Pages | Template | Content |
|---|---|---|
| `article-inference.html`, `article-validation.html`, `article-one-team.html` | `article.html` | The original's three remaining articles, full real text, `→` bullet lists where the copy has them |
| `job-controls.html`, `job-firmware.html`, `job-validation.html` | `job.html` | The three remaining roles; each page's "Other open positions" rows point at the *real* detail pages now |
| `legal-privacy.html`, `legal-imprint.html`, `legal-terms.html` | `legal_main` — the dated hero + 600px reading column, inline `mailto:`/`tel:` links | The original's three legal texts |

With this batch, every internal link on the site resolves to a real page — including the footer's legal links, which were `#` placeholders on all pages before.
