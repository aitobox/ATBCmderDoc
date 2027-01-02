# Design Spec: Landing Page Hero Trial Policy & Low-Friction Action Redesign

**Date:** 2027-01-02
**Status:** Approved

## 1. Intent & Why
Feedback from a V2EX reader visiting the Mac App Store and official website highlighted a clear conversion friction point: visitors cannot immediately tell above the fold whether downloading ATBCmder requires upfront payment or a recurring subscription, even though the `#pricing` section at the bottom of the page already explains the 90-day unrestricted free trial and one-time lifetime purchase. Visitors arriving from community shares or search also need fast reassurance on privacy/telemetry, Intel & Linux availability, and the dual-panel learning curve, plus a concrete low-friction action right after installation.

## 2. Goals, Non-Goals, and Anti-Goals
- **Goals:**
  - Consolidate the Hero CTAs into two clear options: primary **Try Free for 90 Days (Mac App Store)** and secondary **macOS DMG (90-Day Trial) & Linux Free** (linking to `/guide/{{ lang }}/download/`).
  - Replace the three duplicated Hero feature badges with a concise 4-item trust strip covering: (1) 90-day full free trial with no upfront payment, (2) localized one-time purchase with no subscription, (3) zero telemetry / 100% local execution, and (4) free Linux Beta.
  - Add a compact **30-second quickstart cue** above the promo video (`Tab` to switch panels, `F3` to preview 30+ formats, 32-step interactive tutorial) to lower the perceived learning curve.
  - Tighten Hero vertical spacing so the 16:9 promo video rises closer to / into the initial viewport on laptop screens.
  - Sync a matching `> [!TIP]` 90-day free trial callout (explicitly stating that both Mac App Store and standalone DMG installers share the same 90-day unrestricted trial) into all 11 `docs/<lang>/download.md` files.
  - Maintain 1:1 key parity across all 11 `landing/i18n/*.json` files (`131` keys total: `130 - 5 + 6`), preserving each locale's existing localized macOS price.
- **Non-Goals:**
  - Do not modify the header navigation bar, `Who Needs` section, Themes 1–5 (including their `.hotspot-container` / `.badge-hotspot` CSS), `#pricing` dual-card section, Conversion Banner, or `docs/<lang>/index.md`.
- **Anti-Goals:**
  - Avoid adding verbose copy blocks that push the promo video further below the fold.
  - Avoid dropping `.hotspot-container` / `.badge-hotspot` styles used by Themes 1–5.
  - Avoid dark-mode contrast regressions or broken admonition rendering in `download.md`.

## 3. Approaches Considered
- **Approach A (Rejected):** Keep the existing Hero layout and three feature badges; only revise CTA copy and add one line about the trial policy. Lowest diff, but keeps duplicated badges, leaves the video low on the page, and does not address learning-curve doubts.
- **Approach B (Selected):** Consolidate CTAs to 2 focused buttons, replace duplicated Hero badges with a 4-item trust strip, add a 30-second quickstart cue, tighten Hero spacing to pull the video up, and sync the 90-day trial callout into `docs/<lang>/download.md` across all 11 languages. Resolves payment, privacy, compatibility, and onboarding doubts in a single compact above-the-fold layout consistent with the existing Apple-minimal aesthetic.
- **Approach C (Rejected):** Redesign the Hero as a split-column layout or embed an interactive keyboard-shortcut widget. Overlaps with the 5 tabbed feature showcases below, breaks the centered aesthetic, and carries higher responsive and 11-locale maintenance cost.

## 4. Technical Summary
- **`landing/template.html`:**
  - Tighten `.hero` (`padding-top: 6.75rem; padding-bottom: 4.5rem`), `.hero-banner`, `.hero p`, and `.hero-actions` spacing; add `flex-wrap: wrap; align-items: center;` to `.hero-actions`; make `.btn-primary` / `.btn-secondary` `inline-flex` with `gap: 0.45rem` for clean Apple icon alignment.
  - Add `.hero-trust-strip`, `.hero-trust-item`, `.hero-trust-icon`, and `.hero-quickstart` styles with full light, dark (`prefers-color-scheme: dark`), and mobile (`max-width: 768px`) overrides.
  - Keep `.hotspot-container` and `.badge-hotspot` intact for Themes 1–5.
  - Update Hero HTML to render the 2-button action row (primary with Apple SVG icon), 4-item checkmark trust strip, and compact quickstart bar above the existing `.mac-window--hero-video`.
- **`landing/i18n/*.json` (11 locales):**
  - Remove orphaned Hero keys: `hero_btn_guide`, `hero_btn_explore`, `hero_badge_1`, `hero_badge_2`, `hero_badge_3`.
  - Update `hero_btn_appstore` and add `hero_btn_download_alt`, `hero_trust_1`, `hero_trust_2` (embedding each locale's exact existing `pricing_price`), `hero_trust_3`, `hero_trust_4`, and `hero_quickstart`.
  - Resulting key count: `131` keys per file.
- **`docs/<lang>/download.md` (11 locales):**
  - Insert a `> [!TIP]` callout block right after the `> [!IMPORTANT]` system/architecture block under `## 1. macOS`, separated by blank lines before and after so Zensical renders two distinct admonitions and preserves the following table.

## 5. Acceptance Criteria
- `python3 scripts/build_landing.py --check` exits 0 with `[PARITY OK]` (`131 keys`) for all 11 languages.
- `python3 scripts/build_landing.py` succeeds and generates `landing/<lang>/index.html` and `site/<lang>/index.html` with zero `MISSING_` placeholders, containing `.hero-trust-strip`, `.hero-quickstart`, `href="/guide/<lang>/download/"`, and each locale's exact `pricing_price`.
- `./test.sh -l`, `./test.sh --check-parity`, `./test.sh -b`, `python3 scripts/generate_configs.py --check`, and `node scripts/test_language_detector.js` all exit 0.
- `git status` and `git diff --stat` confirm changes are limited strictly to the spec, `landing/template.html`, `landing/i18n/*.json`, regenerated `landing/<lang>/index.html`, and `docs/<lang>/download.md`.
