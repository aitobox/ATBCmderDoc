# Design Spec: Landing Page "Who Needs ATBCmder Most?" Section (`#who-needs`)

**Date:** 2026-11-29
**Status:** Approved

## 1. Intent & Why
Visitors arriving on the ATBCmder landing page need immediate self-qualification before scrolling through five full screens of feature showcases. By drawing an honest boundary between casual Finder usage and power-user file workflows right beneath the Hero section, visitors can tell within seconds whether ATBCmder solves their daily friction—and jump straight to the matching feature section.

## 2. Goals, Non-Goals, and Anti-Goals
- **Goals:**
  - Insert a dedicated `<section id="who-needs" class="theme-section">` immediately after `.hero` and before `#dual-panel`.
  - Preserve the exact Chinese copy provided by the user ("谁最需要 ATBCmder？", Finder boundary intro, and 4 scenario cards).
  - Include a lightweight bottom anchor link (`who-card-link`) on each of the 4 cards routing to `#dual-panel`, `#instant-search`, `#system-tools`, and `#remote-vfs`.
  - Synchronize all 15 new i18n keys across all 11 supported languages in `landing/i18n/*.json`.
  - Maintain full light/dark mode contrast, smooth anchor scrolling with fixed-header offset, and responsive mobile stacking.
- **Non-Goals:**
  - Do not add a new link to the top navigation bar (preserving header fit for long-copy languages such as German and Russian).
  - Do not modify Hero copy, the 5 existing feature showcase sections, screenshots, or pricing copy.
- **Anti-Goals:**
  - Avoid cluttering the Hero above-the-fold area or pushing the main product screenshot down.
  - Avoid card height misalignment or low-contrast card-on-background collisions after section parity flips.

## 3. Approaches Considered
- **Approach A (Selected):** Independent section directly below Hero featuring a centered header (badge, `<h2>`, Finder boundary intro) and a 2×2 grid of scenario cards with bottom anchor links. Matches the site's Apple-minimalist centered rhythm, handles long German/Russian translations comfortably, and routes qualified visitors directly to relevant workflows.
- **Approach B (Rejected):** Asymmetric 1/3 ("Finder is enough") + 2/3 (2×2 scenarios) split. Stronger binary contrast, but breaks the centered visual symmetry used across all other sections.
- **Approach C (Rejected):** Embedded inside Hero above the main screenshot. Earliest visibility, but overloads the Hero with text and pushes the primary product window off-screen.

## 4. Design & Technical Specifications
- **Placement:** Between `</section>` (`.hero`) and `<section id="dual-panel" class="theme-section">` in `landing/template.html`.
- **Card Grid & Mapping:**
  1. **Card 1 (`who_card_1_*`):** Total Commander / Dual-Panel Veterans → `#dual-panel`
  2. **Card 2 (`who_card_2_*`):** Heavy File Operators → `#instant-search`
  3. **Card 3 (`who_card_3_*`):** Organizers & Precision Perfectionists → `#system-tools`
  4. **Card 4 (`who_card_4_*`):** Multi-Storage Power Users → `#remote-vfs`
- **CSS & Dark-Mode Parity Fix:**
  - Add `html { scroll-behavior: smooth; }` (respecting `prefers-reduced-motion: reduce`) and `scroll-margin-top: 64px;` on `.theme-section`.
  - `.who-grid`: 2-column CSS grid (`repeat(2, 1fr)`) collapsing to `1fr` at `@media (max-width: 768px)`. Flex column cards (`flex-grow: 1` on `<p>`) keep `.who-card-link` aligned at the bottom of each row.
  - Inserting `#who-needs` flips `.theme-section:nth-child(even)` parity so `#who-needs` and `#pricing` receive the even-section background (`white` in light mode, `#1e293b` in dark mode). Update light-mode `.spec-card` (`#f8fafc`), dark-mode `.spec-card` (`rgba(15, 23, 42, 0.65)`), and dark-mode `.pricing-card` (`#0f172a`, border `rgba(96, 165, 250, 0.25)`) to preserve crisp card contrast.
- **i18n Keys (15 keys added to all 11 `landing/i18n/*.json`):**
  - `who_needs_badge`, `who_needs_title`, `who_needs_desc`
  - `who_card_1_title`, `who_card_1_desc`, `who_card_1_link`
  - `who_card_2_title`, `who_card_2_desc`, `who_card_2_link`
  - `who_card_3_title`, `who_card_3_desc`, `who_card_3_link`
  - `who_card_4_title`, `who_card_4_desc`, `who_card_4_link`

## 5. Acceptance Criteria
- `python3 scripts/build_landing.py --check` passes for all 11 languages (`121 keys` each).
- `python3 scripts/build_landing.py` and `./test.sh -b` succeed with exit code 0.
- Zero `MISSING_` placeholders in `landing/*/index.html` and `site/*/index.html`, `#who-needs` precedes `#dual-panel`, and all 4 card anchor targets exist.
