# CROX — Expansion Plan: 7 → 16 pages ✅ DONE

**Status: executed Dec 2026.** All 9 pages built, wired, QA'd (structure
matrix at 1080/800/500 + floor lock + console + images on every page;
all internal links across 16 pages resolve). Notable extras fixed along
the way: the case-family keyframes (`cover-in`/`metric-in`/`gallery-in`)
were missing from `case-study.html`'s @theme (lost chrome fragment) —
restored, so the gantry page's scroll animations run again; home's four
service rows pointed at a never-built `service-detail.html` — now
`service.html`. `index.html`'s work cards now point at the right case
studies.

Every new page follows the established pattern: Tailwind v4 browser script → inline `@theme`
(screens 500/720/1080) → `tw-shared.css` residue → semantic hooks → three-breakpoint QA matrix.
No JavaScript. Content is the original site's real copy (already captured).

---

## The 9 new pages

### Phase 1 — remaining case studies (3 pages)

| File | Original | Content |
|---|---|---|
| `case-study-humanoid.html` | `/work/humanoid-torso-platform` | Humanoid Robotics, 2025 — 14-joint modular torso |
| `case-study-assembly.html` | `/work/twelve-cell-robotic-assembly-line` | Industrial Automation, 2025 — 12-cell battery-tray line in 6 weeks |
| `case-study-motor-controller.html` | `/work/ruggedised-motor-controller` | Power Electronics, 2024 — sealed controller for remote pumping stations |

**How:** clone the `case-study.html` anatomy (meta/cover/facts/3 metrics/editorial/gallery/CTA/more-projects),
fetch each original page for its real facts + metrics + copy. Cover/gallery images downloaded from
the original into `assets/media/` (local originals, same as before).
**Wiring:** the 4 cards on `work.html` currently all point at `case-study.html` — each gets its real
target; same for the home work strip and "More projects" rows everywhere.
**QA:** boundary matrix + overflow; case-study sections diffed against live-original geometry where capturable.

### Phase 2 — Journal (2 pages)

| File | Original | Content |
|---|---|---|
| `journal.html` | `/blog` | Hero, featured article, "All entries" strip, 3 post cards (thumbnails: `journal-spindle.png`, `journal-robot.png`, `journal-brake.png` — already local), CTA |
| `article.html` | `/blog/designing-for-the-tolerance-not-the-drawing` | Full article copy captured: 600px reading column (reuses `case-body` rhythm), meta row, H2/H3 sections, "More entries" strip |

**Layout language:** post cards borrow the `work-card` hover grammar; the article page is the
`case-body` editorial pattern — one template, zero new inventions.
**Wiring:** home "Notes from the lab" cards → `journal.html` / `article.html`.

### Phase 3 — Careers (2 pages)

| File | Original | Content |
|---|---|---|
| `careers.html` | `/careers` | Hero, "Open positions" strip + 4 role rows (role · discipline · location · type · arrow), "Why engineers stay" 4-cell grid, "Don't see your role" CTA |
| `job.html` | `/careers/senior-mechanical-engineer` | Meta chips, title + lede, The role / What you'll do / What you bring, "Other open positions" strip, CTA |

**Layout language:** role rows = the `work-list-head` + row pattern; the 4-cell perks grid = the
`case-facts`/facts-cell grammar. Role rows on the careers page point to `job.html` (one detail page
covers the type; the other three roles remain rows, exactly like one case study covers its type).
**Wiring:** footer "Careers" link (original has it) goes live.

### Phase 4 — Contact + 404 (2 pages)

| File | Original | Content |
|---|---|---|
| `contact.html` | `/contact` | Hero, contact channels (mailto email, tel phone, address + hours), "What happens next" — 3 numbered step cards with → meta pills (Reply 2 days / 30-min call / 1-week plan) |
| `404.html` | — | The one invented page: ink background, hairline grid, oversized title, "back to safety" link home. Serves as the CSS-only not-found design |

**Note:** contact is naturally JS-free — channels are `mailto:`/`tel:` links, no form processing needed.
**Wiring:** **every CTA on the site** ("Start a project", orange bands) already points at `contact.html` —
this page makes ~15 dead links live in one stroke.

---

## Not in this batch (future, if we go past 16)

**→ Batch 2 executed Dec 2026: all of these are now built too (25 pages total).**
- Articles #2–4 (copy pattern identical to `article.html`) ✅
- Job details #2–4 ✅
- Legal × 3 (privacy / imprint / ToS) ✅
- Service details as separate pages — **deliberately not doing**: our radio-tab `service.html`
  covers the type in one file (documented in `DDD.md`); the original's 4 separate pages add
  URLs, not layouts. This remains the only deviation from the original's sitemap.

## Order of work

1. Phase 1 (biggest visual payoff, unifies Work section) → QA matrix
2. Phase 4 (contact — one page un-blocks every CTA) + 404 → QA
3. Phase 2 Journal → QA
4. Phase 3 Careers → QA
5. Nav/footer audit across all 16 pages (Journal link, Careers link, contact targets)
6. Final sweep: boundary matrix on all 16, `DDD.md` / `HOW-ITS-BUILT.md` updated
