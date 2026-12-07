# Design Spec: User Guide Download & Architecture Update (v3.2.0+)

**Date:** 2026-12-07
**Status:** Approved

## 1. Intent & Why
Starting from **v3.2.0**, ATBCmder's distribution channels split by architecture and minimum macOS version:
- **Mac App Store** (`https://apps.apple.com/app/atbcmder/id6792398333`): publishes **`arm64` (Apple Silicon) only**, with a minimum requirement of **macOS 13.0 (Ventura)**.
- **Standalone DMG** (`https://storage.aitobox.com/@s/atbcenter/ATBCmder`): split inside the download directory into separate **`arm64` DMG** (Apple Silicon) and **`x86_64` DMG** (Intel) installers, both supporting **macOS 12.0 (Monterey)+**.

Previously, the User Guide described both channels as shipping Universal dual-architecture binaries supporting macOS 12.0+. This update aligns the User Guide across all 11 supported languages so users on any Mac chip and macOS version can immediately pick the right installer without confusion.

## 2. Goals, Non-Goals, and Anti-Goals
- **Goals:**
  - Update `docs/<lang>/download.md` across all 11 languages (`en`, `zh`, `zh-hant`, `ja`, `de`, `fr`, `es`, `pt`, `ko`, `ru`, `it`) with updated requirements, a 3-row quick-selection matrix table, an ` > About This Mac` tip, updated Section 1 (App Store `arm64` / macOS 13.0+ + guidance for Intel / macOS 12 users), and updated Section 2 (separate `arm64` and `x86_64` DMGs on macOS 12.0+).
  - Synchronize cross-references that still carry outdated "Universal dual-architecture" claims in `docs/<lang>/index.md` (architecture badge + Chapter 11 summary), `docs/<lang>/getting_started.md` (opening paragraph), and `docs/<lang>/faq_howtos.md` (Q6 on Intel `x86_64` support).
  - Maintain 1:1 structural parity across all 11 languages (`./test.sh --check-parity`), MD032 list/table blank-line compliance (`./test.sh -l`), and clean static site builds (`./test.sh -b`).
- **Non-Goals:**
  - Do not modify `landing/` pages or `landing/i18n/*.json`.
  - Do not alter historical Release Notes (`### 3.2.0` and earlier) or the `### ⚠️ Grant Full Disk Access` section in `download.md`.
- **Anti-Goals:**
  - Do not add or remove `H1`/`H2`/`H3` headings that would break `check_parity.py` alignment.
  - Do not alter unrelated occurrences of "Universal" (such as **Universal Lister** / **Universal Viewer**).

## 3. Approaches Considered
- **Approach A (Minimal text-only edit in `download.md`):** Smallest diff, but forces users to cross-read paragraphs to match chip and OS, and leaves contradictory "Universal" claims in `index.md`, `getting_started.md`, and `faq_howtos.md` Q6.
- **Approach B (Selected — Quick-selection matrix in `download.md` + cross-page sync across 11 languages):** Adds a scannable "Mac Configuration -> Recommended Option -> Minimum OS" table at the top of `download.md`, clarifies Section 1 & Section 2, and aligns `index.md`, `getting_started.md`, and `faq_howtos.md` Q6 across all 11 languages.
- **Approach C (Quick-selection matrix in `download.md` only, no cross-page sync):** Scopes changes strictly to `download.md`, but leaves outdated Universal claims on the portal homepage and FAQ Q6.

## 4. Detailed Changes (4 Files × 11 Languages)
1. **`docs/<lang>/download.md` (Lines 1–25):**
   - Replace the opening `> [!IMPORTANT]` block with v3.2.0+ requirements split by channel (App Store: `arm64` only, macOS 13.0+; Standalone DMG: separate `arm64` and `x86_64` packages, macOS 12.0+).
   - Add the 3-row quick-selection table and ` > About This Mac` tip.
   - Update Section 1 (Mac App Store) to specify Apple Silicon (`arm64`) + macOS 13.0+ only starting v3.2.0, and direct Intel / macOS 12 users (including existing App Store users on v3.1.0 or earlier) to standalone DMGs.
   - Update Section 2 (DMG Installer Download) to keep `https://storage.aitobox.com/@s/atbcenter/ATBCmder` and list the separate `arm64` DMG and `x86_64` DMG packages (both macOS 12.0+).
2. **`docs/<lang>/index.md`:**
   - Update architecture badge URL from `arch-Universal%20(ARM64%20%7C%20x86__64)-blue.svg` to `arch-ARM64%20%7C%20x86__64-blue.svg`.
   - Update Chapter 11 summary paragraph to reflect App Store (`arm64` / macOS 13.0+) vs standalone `arm64` / `x86_64` DMGs (macOS 12.0+).
3. **`docs/<lang>/getting_started.md`:**
   - Update opening paragraph to accurately reflect `arm64` and `x86_64` support across standalone DMG (macOS 12.0+) and Mac App Store (Apple Silicon / macOS 13.0+ from v3.2.0).
4. **`docs/<lang>/faq_howtos.md` (Q6):**
   - Update Q6 answer to confirm native Intel (`x86_64`) support on macOS 12.0+ via standalone `x86_64` DMG and explain the v3.2.0+ App Store (`arm64`, macOS 13.0+) change with a link to `download.md`.

## 5. Acceptance Criteria
- `./test.sh -l` exits 0 (zero MD032 violations).
- `./test.sh --check-parity` exits 0 across all 11 languages.
- `./test.sh -b` exits 0 and builds `site/` cleanly.
- No `arch-Universal` badge or stale "Universal" download-channel descriptions remain in the updated sections.
