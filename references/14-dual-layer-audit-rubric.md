# Concentric — Reference 14: Dual-Layer Audit Rubric, Scorecard & Remediation Protocol

> **When to Load:** Load this file ONLY during a **Full Baseline Audit** (immediately after locking a new profile on a brownfield repo) or an explicit **UI / PR / Accessibility Audit** (`AUDIT_UI`).

---

## 4. Dual-Layer Audit Protocol (Layer 1 HIG + Layer 2 Design Profile)

### 4.1 Audit Modes & Trigger Cadence

| Audit Mode | When Triggered | Scope | Deliverable |
| :--- | :--- | :--- | :--- |
| **Full Baseline Audit** | Immediately after locking a new `design-profile.md` on a **Brownfield** project (State B, Step B6). | Entire UI codebase (all mapped surfaces) + Live Multi-Viewport Inspection if runnable. | Full 12-Category Dual-Layer Scorecard (0–100) + File:Line Citations + Phased Remediation Roadmap. |
| **Targeted / On-Demand Audit** | User asks to audit a screen, feature, PR, landing page, or entire app (State A `AUDIT_UI`). | Requested scope (or full app if unspecified). | Scoped Dual-Layer Scorecard + Findings + Actionable Fix List. |
| **Pre-Delivery Self-Audit Gate** | Automatically at the end of every UI design/build/refactor task (State A, Step A4). | Only files created or modified in the current task. | Silent internal verification (zero findings → concise 1-line confirmation; any P0/P1 found → fix immediately before reporting done!). |

---

### 4.2 Two-Stage Inspection Methodology (Static + Live Multi-Viewport/8-State)

#### Stage 1: Static Code, Token & Component Audit (Always Mandatory)
Inspect across every mapped surface in `design-profile.md`:
1. **Token & Stylesheet Audit:** Verify all colors, surfaces, borders, radii, shadows, and font families flow from declared tokens; flag hardcoded hex values, competing radii, missing dark/elevated/high-contrast/reduced-transparency definitions, and `<16px` mobile input sizes.
2. **Layout & Responsive Query Audit:** Verify `viewport-fit=cover`, `env(safe-area-inset-*)`, `100dvh`, size-class + `(pointer: coarse/fine)` + `(hover: hover)` media queries, zero `navigator.userAgent` layout branching, and proper container/concentric radius math.
3. **Component & Chrome Audit:** Inspect navigation shells (tab count, sidebar depth, toolbar groups, prominent CTA count, logo placement), modality wrappers (sheet vs. popover vs. alert, March 2026 sheet button combinations, alert button count & default button), and form primitives (persistent labels, switch immediacy, button hit target dimensions).
4. **Copy, Icon, Motion & Shell Audit:** Check capitalization/punctuation rules, verb specificity, blameless error copy, icon set unity, spring/interruptible motion + `prefers-reduced-motion`, GenAI UX patterns (if present), ARIA/keyboard handlers, RTL logical CSS properties, and native/hybrid shell configs (Electron traffic lights, Capacitor safe areas/haptics, Safari 26 edge-to-edge).

#### Stage 2: Live Runtime Visual & Accessibility Audit (Mandatory Whenever App Can Run Locally)
> *Passing static checks and unit tests never proves a screen looks and feels right.* Whenever the project has a runnable dev server (`pnpm dev`, `npm run dev`, Astro preview, iOS Simulator, etc.), execute Stage 2 via browser/CDP inspection (e.g., `browser-harness` / Playwright) or Simulator capture:

1. **Mandatory Viewport Matrix:**
   * **Mobile Touch:** `390 × 844` (iPhone portrait, emulate `pointer: coarse`, `hover: none`) — verify iOS feel, `44×44px` tap targets, bottom tab bar / detent sheets, safe-area breathing room, no horizontal overflow, no input auto-zoom.
   * **Tablet Hybrid:** `820 × 1180` (iPad portrait) & `1180 × 820` (iPad landscape) — verify iPadOS feel, top tab bar ↔ collapsible sidebar, split view / popovers instead of stretched mobile screens.
   * **Desktop Pointer + Keyboard:** `1440 × 900` (standard desktop, `pointer: fine`, `hover: hover`) + `1280 × 720` (compact laptop check) — verify macOS feel, leading sidebar + top toolbar, anchored popovers/inspectors, keyboard focus & shortcuts, no stretched bottom tab bar.
   * **Landing Mode Breakpoints (when `landing-mode` surface exists):** `1440px` Desktop, `1024px` Tablet (`<=1068px`), `768px` Nav/Footer collapse (`<=833px`), `390px` Mobile (`<=734px` — verify footer accordions & hero framing).
2. **Mandatory 8-State System & Accessibility Sweep:**
   Test key screens across:
   * `Light` × `Dark` (verify Base vs. Elevated depth on modals/sheets/popovers)
   * `prefers-contrast: more` (verify sharper borders, labels, and contrast)
   * `prefers-reduced-transparency: reduce` (verify chrome degrades cleanly to opaque surfaces with hairline borders, zero muddy legibility loss)
   * `prefers-reduced-motion: reduce` (verify transitions switch to cross-fades/instant swaps; no parallax/sliding dizziness)
   * `200% Text Zoom` (verify zero text clipping, zero overlapping badges/buttons, rows reflow vertically)
   * `Keyboard-Only Sweep` (`Tab` / `Shift+Tab` / `Enter` / `Space` / `Esc` / Arrow keys — verify `:focus-visible` ring and zero focus traps)
   * `RTL Sweep` (`dir="rtl"`, if localization is in scope)
3. **When Live Inspection Is Blocked:** If no local dev server or runtime is available (e.g., missing credentials, native Xcode build on Linux, CI-only environment), explicitly mark Stage 2 as `SKIPPED (Static-Only Audit)` in the Scorecard header with the exact reason—never pretend live verification occurred.

---

### 4.3 Complete 12-Category Dual-Layer Audit Rubric

Every audit evaluates **all 12 categories** against **BOTH Layer 1 (Universal Apple HIG)** and **Layer 2 (Project `design-profile.md`)**:

| # | Audit Category | Layer 1 Checks (Universal Apple HIG Invariants) | Layer 2 Checks (Project `design-profile.md` Fidelity) | Primary Reference |
| :- | :--- | :--- | :--- | :--- |
| **1** | **Principles, Focus & Prominence Budget** | Simplicity without hiding essential controls; `≤ 1` prominent CTA per toolbar, `≤ 2` per view; no dark patterns or coercive modals; reversible actions (Undo); no splash/nav-bar logo clutter. | Overall calm/pro/vibrant tone matches declared `brand_archetype` and emotional adjectives; zero off-brand dashboard bloat. | `01-principles-and-platforms.md` |
| **2** | **Form-Factor Morphing & Responsiveness** | Layout adapts via size classes + `pointer: coarse/fine` + `hover: hover` + `@container` (zero UA layout sniffing); **Mobile→iOS**, **Tablet→iPadOS**, **Desktop→macOS**; zero feature drops in compact layouts; App Mode vs. Landing Mode cleanly separated. | Matches declared `targets` and `surfaces` map (`app-mode` vs. `landing-mode` rules never bleed across packages). | `01`, `10`, `11-web-app-responsive-hig.md` |
| **3** | **Layout, Safe Areas, Spacing & Concentricity** | `viewport-fit=cover`, `env(safe-area-inset-*)`, `100dvh`; `~12pt` bezeled / `~24pt` borderless spacing; concentric radius math $R_{\text{inner}} = \max(R_{\min}, R_{\text{outer}} - d)$; edge-to-edge scroll views; no fixed-px heights clipping at 200% zoom. | Container radii, spacing cadence, and layout density match declared `base_radius` and `density` tier. | `03-layout-spacing-geometry.md` |
| **4** | **Hit Targets, Touch & Pointer/Keyboard Ergonomics** | `≥ 44×44 pt/px` coarse touch targets (`28pt` absolute edge floor); `≥ 28×28 pt/px` fine desktop targets; mobile web `<input>` `≥ 16px`; visible `:focus-visible` rings; `Esc`/`Return`/standard shortcuts (`⌃⌥⇧⌘` order); pointer hover states. | Honors project's desktop power-user shortcuts / command palette and mobile reachability expectations. | `03`, `08-inputs-controls-gestures.md`, `11` |
| **5** | **Color System, Contrast & Dark Mode Elevation** | WCAG AA `≥ 4.5:1` normal text, `≥ 3.0:1` large/bold text in Light & Dark; 4-level label hierarchy; Base vs. Elevated Dark Mode luminance step; Increased Contrast variants; never communicate state by color alone. | Uses declared neutral temperature & semantic tokens; single brand accent restraint; zero rogue hardcoded hex values outside token files. | `04-color-darkmode-materials.md` |
| **6** | **Surface Materials & Layer Separation** | Strict functional-chrome vs. content-layer separation; **zero** chrome glass/heavy blur on repeating content cards; **zero** glass-on-glass nesting; monochromatic chrome over colorful content; subtle scroll edge fade; clean `prefers-reduced-transparency` fallback. | Consistent execution of declared `surface_strategy` (`liquid-glass` \| `frosted-blur` \| `solid-elevated`) and border/elevation recipe. | `04-color-darkmode-materials.md`, `11` |
| **7** | **Typography, Optical Scale & Prose** | Platform size floors (`11pt` iOS / `10pt` macOS / `16px` mobile inputs); weight floor `400–700` on small text (no Ultralight/Thin/Light); no tight leading on `≥ 3` lines; `tabular-nums` on numbers/timers/tables; Dynamic Type reflow. | Exact declared UI, Display, Prose, and Mono font families; reading measure (`ch`) and line-height match profile. | `02-typography-writing-rtl.md`, `10` |
| **8** | **Navigation Chrome & IA** | Tab bars `≤ 5` tabs, no actions in tabs, never hide/disable empty tabs; sidebars `≤ 2` hierarchy levels, visible by default on desktop; toolbars `≤ 3` control groups, titles `< 15` chars; Landing nav `44px` global + `52px` sticky local ribbon. | Matches declared navigation architecture per surface and cleanly separates App chrome from Landing chrome. | `06-navigation-chrome-menus.md`, `10` |
| **9** | **Presentation, Modality & Containers** | Right container for task (Sheet vs. Popover vs. Alert vs. Action Sheet vs. Inspector); March 2026 Sheet button rules (never `Done` alone; never `Back+Cancel+Done`); Alert `≤ 3` buttons, `Cancel` never default; no Context+Edit menu collision. | Sheet detent styles, popover framing, and backdrop dimming match project's surface strategy and calm/crisp tone. | `07-lists-sheets-modality.md` |
| **10** | **Forms, Controls & UX Writing** | Persistent input labels (never placeholder-only); immediate Switches (no Save button); Checkbox vs. Radio (2–5) vs. Pop-up (>5) vs. Pull-down (≥3); Title Case buttons/menus/titles, Sentence Case messages/checkboxes/tooltips (60–75 chars, no period); specific verb CTAs; no *"we"*; blameless errors; no forced ALL-CAPS headers. | Microcopy voice, warmth, and domain terminology match the project's declared copy voice in `design-profile.md`. | `02`, `08-inputs-controls-gestures.md` |
| **11** | **Iconography, Media, Motion & GenAI UX** | Icon weight matches adjacent text; filled tab icons vs. outlined toolbar/list icons; purposeful interruptible spring motion; `prefers-reduced-motion` cross-fade; Pause control on auto-play media/carousels; GenAI disclosure, specific progress verbs, Undo/Retry/Cancel. | Single unified icon library & stroke width; motion speed/character matches declared `motion_personality`. | `05-icons-symbols-media.md`, `09-motion-a11y-genai-system.md` |
| **12** | **Accessibility, VoiceOver/ARIA, RTL & Shell Craft** | Semantic HTML/ARIA/VoiceOver labels & grouped rows; logical focus order; RTL mirroring rules (flip directional icons, never flip clocks/checkmarks/photos/digits); native/hybrid shell polish (Safari 26 edge-to-edge, Capacitor status bar/back gesture, Electron traffic-light inset, blank Launch Screen). | Meets project's declared platform shell commitments and localization/RTL scope. | `02`, `09`, `11-web-app-responsive-hig.md` |

---

### 4.4 Severity Taxonomy, Scoring Formula & Hard Release Gates

#### Severity Levels

| Severity | Label | Deduction / Finding | Cap / Category | Definition & Examples |
| :---: | :--- | :---: | :---: | :--- |
| **`P0`** | **Critical HIG / A11y Blocker** | **−12 pts** | Uncapped | Breaks accessibility, touch ergonomics, or core usability: WCAG contrast `< 4.5:1` / `< 3:1`, mobile hit target `< 44px` on primary controls, `< 16px` mobile web input causing Safari zoom, keyboard focus trap or missing focus ring, missing `prefers-reduced-motion` / `prefers-reduced-transparency` break, broken safe-area overlap with notch/home indicator, Alert with `Cancel` as default or destructive ambiguity. |
| **`P1`** | **Platform Feel & Architecture Mismatch** | **−6 pts** | −18 pts max | Breaks Apple structural grammar or platform respect: desktop clone on mobile or stretched bottom tab bar on desktop, chrome blur/glass inside repeating content cards, glass-on-glass nesting, UA layout sniffing, wrong presentation modality, `> 5` tabs, `> 1` prominent toolbar CTA, missing Dark Mode Elevated depth step, invalid Sheet button combo (`Done` alone or `Back+Cancel+Done`), App/Landing CSS cross-contamination. |
| **`P2`** | **Profile, Token, Spacing & Type Drift** | **−3 pts** | −9 pts max | Violates Layer 2 `design-profile.md` or secondary HIG discipline: hardcoded off-token hex colors/radii/fonts, non-concentric nested corners, missing `tabular-nums`, mixed icon libraries, ALL-CAPS forced section headers, placeholder-only labels on non-critical fields, Title/Sentence case mismatches, off-tone error copy (`"we"` / blaming). |
| **`P3`** | **Craft & Micro-Polish** | **−1 pt** | −3 pts max | Subtle craft refinement opportunities: optical icon alignment, scroll edge fade smoothness, tooltip `> 75` chars or trailing period, hover micro-feedback, empty-state polish. |

#### Composite Scoring Formula & Readiness Bands
$$\text{Score} = \max\!\left(0,\; 100 - \sum_{c=1}^{12} \text{Deduction}_c\right)$$

* **Per-Category Status:**
  * `PASS` — `0` `P0`, `0` `P1`, and `≤ 1` `P2` (minor `P3` allowed).
  * `WARN` — `0` `P0`, and `1` `P1` OR `≥ 2` `P2`.
  * `FAIL` — `≥ 1` `P0` OR `≥ 2` `P1`.
* **Overall Release Readiness Band:**
  * **90–100 (and 0 `P0`)** — `SHIP-READY (Apple Craft Standard)`
  * **75–89 (and 0 `P0`)** — `SOLID (Address P1/P2 Before Release)`
  * **55–74 (and 0 `P0`)** — `SIGNIFICANT GAPS (Targeted Refactor Needed)`
  * **< 55** — `STRUCTURAL REWORK REQUIRED`
  * **Hard Gate Override:** **Any unresolved `P0` finding automatically stamps the overall status `BLOCKED (P0 A11y/HIG Blocker)` regardless of numeric score.**

---

### 4.5 Exact Finding Citation Format, Scorecard & Phased Remediation Roadmap

Every Dual-Layer Audit report **must** emit these three structured blocks:

#### 1. Scorecard Summary Header
```markdown
## Dual-Layer Design Audit Scorecard

- **Project / Surfaces Audited:** `<repo>` (`apps/web` [app-mode], `apps/site` [landing-mode])
- **Profile Reference:** `.agents/design-profile.md` (`schema v1.0`, `status: locked`)
- **Inspection Coverage:** Stage 1 Static (`COMPLETE`) · Stage 2 Live Visual (`COMPLETE: 390×844, 820×1180, 1440×900 × Light/Dark/HighContrast/ReducedTransparency/ReducedMotion/200%Zoom` | or `SKIPPED: <reason>`)
- **Composite Score:** **74 / 100** — **Status: `BLOCKED (3 P0 findings)`** *(Counts: `3 P0` · `4 P1` · `6 P2` · `5 P3`)*

| # | Category | Layer 1 (HIG) | Layer 2 (Profile) | P0 | P1 | P2 | P3 | Status |
| :- | :--- | :---: | :---: | :-: | :-: | :-: | :-: | :---: |
| 1 | Principles, Focus & Prominence | PASS | PASS | 0 | 0 | 0 | 1 | `PASS` |
| 2 | Form-Factor Morphing | FAIL | PASS | 0 | 2 | 0 | 0 | `FAIL` |
| 3 | Layout, Safe Areas & Concentricity | FAIL | WARN | 1 | 0 | 2 | 0 | `FAIL` |
| ... | *(all 12 categories listed)* | ... | ... | ... | ... | ... | ... | ... |
```

#### 2. Exact File-Level Finding Citation Block
```markdown
### [AUD-001] P0 · Layer 1 (HIG) · Category 4: Hit Targets & Ergonomics
- **Location:** `apps/web/src/components/IconButton.tsx:11-24`
- **Surface:** `apps/web` (`app-mode` — Mobile Touch / Capacitor iOS & Android)
- **Evidence:** `.icon-btn` hardcodes `width: 32px; height: 32px;` across all pointer modalities.
- **Rule Violated:** Layer 1 Hit Target Floor (`references/03-layout-spacing-geometry.md` §5, `references/11-web-app-responsive-hig.md` §2.2) — coarse touch targets must be `≥ 44×44px`.
- **Concrete Fix:** Keep `28–32px` on `@media (pointer: fine)` desktop while enforcing `min-width: 44px; min-height: 44px;` under `@media (pointer: coarse)` (or invisible `::after` hit-target expansion to `44×44px`) with `≥ 12px` spacing.
```

#### 3. Phased Remediation Roadmap
```markdown
## Phased Remediation Roadmap

### Phase 1 — P0 Blockers & Token Foundation (Do First — Unblocks Release)
1. **[AUD-001..003]** Establish canonical token layer (`tokens.css` Light/Dark/Elevated/HighContrast/ReducedTransparency), add `viewport-fit=cover` + `100dvh` + `env(safe-area-inset-*)`, raise mobile inputs to `≥ 16px` and touch targets to `≥ 44×44px`.
   - *Blast radius:* Low–Medium (global styles + 3 base primitives).
   - *Verification:* Live check at `390×844` Light/Dark + `prefers-reduced-transparency` + `prefers-contrast`.

### Phase 2 — P1 Platform Feel & Structural Architecture
1. **[AUD-004..007]** Strip chrome blur off repeating content cards, replace mobile centered modals with bottom detent sheets, morph navigation chrome cleanly (`Sidebar` desktop ↔ `Tab Bar` mobile), fix Sheet button combinations.
   - *Blast radius:* Medium (layout shell + modal primitives).
   - *Verification:* Live 3-viewport sweep (`390×844`, `820×1180`, `1440×900`) + keyboard/Esc sweep.

### Phase 3 — P2 Profile Unification, Concentric Geometry & Copy Sweep
1. **[AUD-008..013]** Replace hardcoded hex colors & ad-hoc radii with semantic + concentric tokens, unify icon library, add `tabular-nums`, normalize capitalization & blameless error copy.
   - *Blast radius:* Low (mechanical component cleanup).

### Phase 4 — P3 Craft, Micro-Motion & Final Re-Audit
1. **[AUD-014..018]** Add scroll edge fades, refine optical alignment & tooltips, re-run full 8-state visual sweep, and stamp `last_audited` in `design-profile.md`.
```

---
