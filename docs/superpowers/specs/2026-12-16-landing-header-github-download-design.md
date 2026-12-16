# Design Spec: Landing Page Header GitHub Link & Download Button

**Date:** 2026-12-16
**Status:** Approved

## 1. Intent & Why
Now that ATBCmder is open-source at `https://github.com/aitobox/ATBCmder`, visitors arriving on the landing page and user guide need direct, immediate access in the top navigation bar both to the GitHub source repository and to the self-hosted CDN download directory (`https://storage.aitobox.com/@s/atbcenter/ATBCmder`), alongside existing Mac App Store and User Guide entry points.

## 2. Goals, Non-Goals, and Anti-Goals
- **Goals:**
  - Add a **Download** primary pill button (`https://storage.aitobox.com/@s/atbcenter/ATBCmder`) and a **GitHub** link (`https://github.com/aitobox/ATBCmder`) to the landing page header (both desktop `.header-actions` and mobile `.header-actions-mobile`).
  - Add a matching **Download** button (`https://storage.aitobox.com/@s/atbcenter/ATBCmder`) right after the `AppStore` button in the User Guide header (`overrides/partials/header.html`).
  - Synchronize the new `btn_download` translation key across all 11 supported languages in `landing/i18n/*.json`.
  - Maintain light/dark mode visual contrast, accessibility (`title`/`aria-label`), and single-row desktop header fit across long-copy languages (e.g. German, Russian, French).
- **Non-Goals:**
  - Do not modify Hero, Pricing, or Conversion Banner sections on the landing page.
  - Do not modify documentation markdown files.
  - Do not modify legacy unused `landing/index.html`.
- **Anti-Goals:**
  - Avoid crowding or wrapping the desktop header at common laptop widths (1280px–1360px) when adding two new header controls.
  - Avoid low-contrast icon or button styling in dark mode.

## 3. Approaches Considered
- **Approach A (Selected):** Coexist `Download` (`btn_download`, brand-blue primary pill) with `Mac App Store` (`.btn-app-store`), and render `GitHub` as a compact circular Octocat icon button on desktop (expanding to a full-width pill with text `"GitHub"` inside the mobile drawer). Preserves both distribution channels while keeping desktop header width compact.
- **Approach B (Rejected):** Render full-text buttons for `Download`, `Mac App Store`, and `GitHub` on desktop. Raises horizontal width significantly and forces an earlier collapse into the hamburger menu on ~1280px laptops.
- **Approach C (Rejected):** Replace `Mac App Store` in the header with `Download`. Cleans up width, but removes immediate App Store visibility from the top bar.

## 4. Design & Technical Specifications
- **Buttons & Links (`landing/template.html`):**
  - `.btn-download`: Links to `https://storage.aitobox.com/@s/atbcenter/ATBCmder` (`target="_blank" rel="noopener noreferrer"`), styled with `var(--accent-blue)` background, white text, download arrow SVG, placed first in `.header-actions` and `.header-actions-mobile`.
  - User Guide header (`overrides/partials/header.html`): Adds `.atb-header-download` reusing `.atb-header-appstore` pill styling right after the `AppStore` button, linking to `https://storage.aitobox.com/@s/atbcenter/ATBCmder`.
  - `.btn-github`: Links to `https://github.com/aitobox/ATBCmder` (`target="_blank" rel="noopener noreferrer"`), styled as a `32px × 32px` circular outlined Octocat icon button (`title="GitHub"`, `aria-label="GitHub"`) on desktop after `User Guide`, and overridden in `.mobile-nav-drawer` to a full-width pill button displaying the Octocat icon + `GitHub` label.
- **Dark Mode:**
  - `.btn-download` retains `var(--accent-blue)` / `var(--accent-blue-hover)` with white text.
  - `.btn-github` uses `#1e293b` background, `var(--text-primary)` foreground, `#475569` border, and `#334155` hover background.
- **Responsive Breakpoints:**
  - `nav` gap tightened from `0.9rem` to `0.75rem`.
  - `@media (max-width: 1360px)` hides `.version-pill` (`macOS Native`) to preserve horizontal space.
  - Mobile drawer breakpoint adjusted from `max-width: 1060px` to `max-width: 1220px`, with uniform full-width pill styling for `.btn-download`, `.btn-app-store`, and `.btn-github` inside `.mobile-nav-drawer`.
- **i18n Key (`btn_download`, 11 files in `landing/i18n/*.json`):**
  - `en`: `"Download"`
  - `zh`: `"下载"`
  - `zh-hant`: `"下載"`
  - `ja`: `"ダウンロード"`
  - `ko`: `"다운로드"`
  - `de`: `"Download"`
  - `fr`: `"Télécharger"`
  - `es`: `"Descargar"`
  - `it`: `"Scarica"`
  - `pt`: `"Baixar"`
  - `ru`: `"Скачать"`

## 5. Acceptance Criteria
- `python3 scripts/build_landing.py --check` exits 0 with `[PARITY OK]` and `120 keys` across all 11 languages.
- `python3 scripts/build_landing.py` and `./test.sh -b` succeed with exit code 0.
- Zero `MISSING_` placeholders in `landing/*/index.html` and `site/*/index.html`, and every generated language page contains both `https://storage.aitobox.com/@s/atbcenter/ATBCmder` and `https://github.com/aitobox/ATBCmder` in both desktop and mobile header containers.
- Every generated User Guide page under `site/guide/*/index.html` contains the `atb-header-download` link to `https://storage.aitobox.com/@s/atbcenter/ATBCmder` immediately following `atb-header-appstore`.
