# Design Spec: Landing Page macOS + Linux Positioning & Dual-Card Pricing

**Date:** 2026-12-18
**Status:** Approved

## 1. Intent & Why
ATBCmder now ships natively for both **macOS** (`arm64` Apple Silicon & `x86_64` Intel) and **Linux** (`x86_64` & `arm64`/`aarch64`). Visitors arriving on the landing page need to see that both operating systems are supported, while clearly understanding the current commercial model:
- **macOS:** 90-day free trial followed by a one-time purchase for a lifetime license via the Mac App Store.
- **Linux:** Currently in **Beta** and completely **free** to give back to the open-source/Linux community.

## 2. Goals, Non-Goals, and Anti-Goals
- **Goals:**
  - Lightly extend top-level cross-platform metadata and messaging (`version_pill`, `page_title`, `meta_description`, `hero_banner`, `theme1_desc`) to include Linux alongside macOS.
  - Expand the 4-card Specs Matrix (`spec_arch_*`, `spec_sys_*`, `spec_sec_*`, `spec_keys_desc`) to cover both macOS and Linux architectures, OS/display compatibility (Wayland & X11), distribution verification (App Store notarization + GPG-signed repos & SHA-256/Ed25519), and dual keyboard layouts.
  - Upgrade `#pricing` from a single centered card to a side-by-side two-card comparison (`ATBCmder Pro (macOS)` lifetime license vs. `ATBCmder (Linux)` Free Beta), linking the Linux card CTA directly to `/guide/{{ lang }}/download/#2-linux`.
  - Maintain 1:1 key parity across all 11 languages in `landing/i18n/*.json` (`130` keys total: `120` existing + `10` new `pricing_linux_*` keys), preserving all existing localized macOS prices.
- **Non-Goals:**
  - Do not modify Hero H1/H2, hero description, or Hero action buttons (`Mac App Store`, `User Guide`, `Explore 5 Core Workflows`).
  - Do not modify the `Who Needs` cards, Themes 2–5 copy or macOS screenshots, `Conversion Banner`, header navigation/buttons, or legacy unused `landing/index.html`.
- **Anti-Goals:**
  - Avoid diluting Mac App Store conversion focus in the Hero or making the header `version-pill` wide enough to crowd desktop navigation.
  - Avoid uneven CTA button vertical alignment across languages in the side-by-side Pricing grid, or low-contrast badge/button styling in dark mode.

## 3. Approaches Considered
- **Approach A (Rejected):** Rework the entire landing page (Hero H1/H2, hero CTAs, Who Needs, Conversion Banner) to treat macOS and Linux with equal visual weight. Maximizes Linux visibility above the fold, but requires rewriting macOS-tailored hero messaging and screenshots, and dilutes primary App Store conversion focus.
- **Approach B (Selected):** Keep macOS as the primary visual and Hero conversion focus while extending `version_pill`, SEO meta, `hero_banner`, `theme1_desc`, and the Specs Matrix to reflect macOS + Linux native support, and upgrading `#pricing` to a two-card comparison (`macOS Pro` one-time purchase + `Linux Beta` free for community). Minimizes churn while communicating both platform support and the commercial strategy clearly.

## 4. Design & Technical Specifications
- **Pricing Dual-Card Layout (`landing/template.html`):**
  - `.pricing-card-wrapper`: responsive 2-column CSS grid (`max-width: 1020px`, `grid-template-columns: repeat(2, minmax(0, 1fr))`, `gap: 2rem`, `align-items: stretch`), collapsing to 1 column (`max-width: 600px`) at `@media (max-width: 860px)`.
  - `.pricing-card`: `display: flex; flex-direction: column;` with `.pricing-features { flex: 1; }` so both cards maintain equal height and horizontally aligned CTA buttons across all 11 languages.
  - Left card (`.pricing-card`): existing macOS Pro card (`ATBCmder Pro (macOS)`), retaining brand-blue accent border, lifetime license badge, localized Mac App Store pricing (`$6.99`, `¥48.00`, etc.), and primary blue App Store CTA.
  - Right card (`.pricing-card.pricing-card--linux`): Linux Beta card featuring an emerald badge (`Beta · Free for Community`), `Free` pricing display, 4 feature bullets (zero paywalls, native Wayland/X11 on `x86_64`/`arm64`, GPG-signed `apt`/`dnf`/`zypper`/Arch/AppImage/`.tar.gz`, community-driven Beta on GitHub), and a CTA linking to `/guide/{{ lang }}/download/#2-linux`.
- **Light & Dark Mode Tokens:**
  - Light mode: `.pricing-card--linux` subtle emerald border (`rgba(16, 185, 129, 0.28)`), `.pricing-card-badge--linux` emerald pill (`#047857` on `#d1fae5`–`#a7f3d0`), `.pricing-cta-btn--linux` high-contrast `var(--text-primary)` fill with white text.
  - Dark mode (`@media (prefers-color-scheme: dark)`): `.pricing-card--linux` border `rgba(52, 211, 153, 0.3)`, `.pricing-card-badge--linux` `#34d399` on `rgba(16, 185, 129, 0.22)`, `.pricing-cta-btn--linux` `#10b981` fill with `#052e16` text (`#34d399` on hover).
- **i18n Updates (`landing/i18n/*.json`, 11 files):**
  - Updated existing keys (15): `page_title`, `meta_description`, `version_pill`, `hero_banner`, `theme1_desc`, `spec_arch_title`, `spec_arch_desc`, `spec_sys_title`, `spec_sys_desc`, `spec_sec_title`, `spec_sec_desc`, `spec_keys_desc`, `theme6_title`, `theme6_desc`, `pricing_tier_title`.
  - New keys (10): `pricing_linux_badge`, `pricing_linux_title`, `pricing_linux_price`, `pricing_linux_price_sub`, `pricing_linux_feat_1`, `pricing_linux_feat_2`, `pricing_linux_feat_3`, `pricing_linux_feat_4`, `pricing_linux_btn_cta`, `pricing_linux_guarantee_note`.

## 5. Acceptance Criteria
- `python3 scripts/build_landing.py --check` exits 0 with `[PARITY OK]` and `130 keys` across all 11 languages.
- `python3 scripts/build_landing.py` and `./test.sh -b` succeed with exit code 0, and all other CI checks (`format_markdown_lists.py --check`, `check_parity.py --all`, `generate_configs.py --check`, `node scripts/test_language_detector.js`) exit 0.
- Every generated `landing/<lang>/index.html` and `site/<lang>/index.html` contains zero `MISSING_` placeholders, displays `<span class="version-pill">macOS &amp; Linux</span>` (or `macOS & Linux`), includes `.pricing-card--linux` with `href="/guide/<lang>/download/#2-linux"`, preserves its original localized macOS `pricing_price`, and targets an existing `id="2-linux"` heading in `site/guide/<lang>/download/index.html`.
