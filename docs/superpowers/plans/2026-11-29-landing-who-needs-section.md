# Landing Page "Who Needs ATBCmder Most?" Section Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add the `#who-needs` 4-scenario self-qualification section immediately below the Hero on the ATBCmder landing page across all 11 languages.

**Architecture:** Extend `landing/template.html` with smooth anchor scrolling, `#who-needs` HTML/CSS (including light/dark mode contrast adjustments after section parity shift), and populate 15 new `who_*` keys across all 11 `landing/i18n/*.json` dictionaries before compiling with `scripts/build_landing.py` and `./test.sh -b`.

**Tech Stack:** HTML5, CSS3 (Grid, Flexbox, `prefers-color-scheme: dark`), Python 3 (`scripts/build_landing.py`), Zensical (`./test.sh -b`).

**Spec:** `docs/superpowers/specs/2026-11-29-landing-who-needs-section-design.md`

## Global Constraints

- Place `#who-needs` immediately after `.hero` and before `#dual-panel`; do NOT add a new top navigation link.
- Preserve exact Chinese copy from user request; maintain 1:1 key parity across all 11 languages (`en`, `zh`, `zh-hant`, `ja`, `ko`, `de`, `fr`, `es`, `it`, `pt`, `ru`).
- Do NOT modify Hero copy, 5 existing feature showcase sections, screenshots, or pricing copy.
- Activate `conda activate ATBCmderDoc` before running build/verification scripts.

## Review Focus

- Section `nth-child(even)` parity flip causes `#pricing` to sit on `#1e293b` in dark mode and `white` in light mode — verify `.pricing-card` and `.spec-card` retain clear card contrast.
- Fixed header height overlapping anchor targets — verify `.theme-section` has `scroll-margin-top: 64px;`.
- Long translations (`de`, `ru`) causing uneven card heights — verify flex column layout with `flex-grow: 1` on `<p>` keeps `.who-card-link` aligned.
- Missing translation keys or fallback leakage — verify zero `MISSING_` strings in generated HTML across all 11 languages.
- Root redirect page `landing/index.html` remains untouched.

---

### Task 1: Update `landing/template.html` (CSS + HTML)

**Files:**
- Modify: `/Users/brainzhang/work/aitobox/ATBCmderDoc/landing/template.html`

- [ ] **Step 1:** Add smooth scrolling (`html { scroll-behavior: smooth; }` with `prefers-reduced-motion: reduce`) and `scroll-margin-top: 64px;` on `.theme-section`.
- [ ] **Step 2:** Add `.who-header`, `.who-badge`, `.who-desc`, `.who-grid`, `.who-card`, `.who-card-icon`, and `.who-card-link` styles, plus light-mode `.spec-card` background `#f8fafc`.
- [ ] **Step 3:** Add dark-mode rules for `.who-*` and update dark-mode `.pricing-card` (`#0f172a`) and `.spec-card` (`rgba(15, 23, 42, 0.65)`) for contrast on `#1e293b`.
- [ ] **Step 4:** Add `@media (max-width: 768px)` single-column rule for `.who-grid` and `.who-card`.
- [ ] **Step 5:** Insert `<section id="who-needs" class="theme-section">` with the 4 `<article class="who-card">` cards linking to `#dual-panel`, `#instant-search`, `#system-tools`, and `#remote-vfs` right after `.hero`.

### Task 2: Add 15 `who_*` i18n keys to all 11 `landing/i18n/*.json` files

**Files:**
- Modify: `/Users/brainzhang/work/aitobox/ATBCmderDoc/landing/i18n/{en,zh,zh-hant,ja,ko,de,fr,es,it,pt,ru}.json`

- [ ] **Step 1:** Add the 15 `who_needs_*` and `who_card_*` keys with localized copy to all 11 JSON files using UTF-8 (`ensure_ascii=False`, 2-space indent) without leaving temporary scripts in `scripts/`.
- [ ] **Step 2:** Run `eval "$(conda shell.zsh hook)" && conda activate ATBCmderDoc && python3 scripts/build_landing.py --check` and confirm `[PARITY OK]` (`121 keys`) for all 11 languages.

### Task 3: Build & Verify Output

**Files:**
- Generated: `landing/*/index.html`, `site/*/index.html`

- [ ] **Step 1:** Run `eval "$(conda shell.zsh hook)" && conda activate ATBCmderDoc && python3 scripts/build_landing.py`.
- [ ] **Step 2:** Verify zero `MISSING_` strings across `landing/*/index.html` and `site/*/index.html`, verify `#who-needs` precedes `#dual-panel` and all 4 anchor targets exist in `zh`, `en`, `de`, `ru`, and confirm `landing/index.html` is untouched.
- [ ] **Step 3:** Run `eval "$(conda shell.zsh hook)" && conda activate ATBCmderDoc && ./test.sh -b` and verify exit code 0.
- [ ] **Step 4:** Check `git status -s` and `git diff --stat`.
