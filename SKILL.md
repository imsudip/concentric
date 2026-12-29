---
name: concentric
description: >-
  Unified, cross-platform Design Language System and UI Audit skill grounded in
  Apple's Human Interface Guidelines (2025–2026 Liquid Glass generation) and
  Apple.com editorial web craft. Use whenever designing, building, refactoring,
  or auditing user interfaces, design tokens, components, layouts, navigation,
  sheets/modals, forms, accessibility, or marketing landing pages across iOS,
  iPadOS, macOS, visionOS, watchOS, tvOS, responsive web apps (Mobile→iOS,
  Tablet→iPadOS, Desktop→macOS), hybrid shells (Capacitor, Electron, Tauri), or
  editorial web sites. Automatically discovers existing repo styling, bootstraps
  a configurable project-specific design-profile.md, and enforces dual-layer
  HIG + brand-profile fidelity.
---

# Concentric — Unified Apple-HIG Design System Skill

## 1. The Two-Layer Concentric Model

Every project governed by `concentric` separates **invariant structural craft** from **configurable product character**:

- **Layer 1 — Universal Core (This Skill + `references/01`–`11`):** Invariant Apple-HIG grammar. Governs placement, visual hierarchy, proportions, hit targets, concentric corner math, navigation/modality/control decision trees, prominence budgets, accessibility floors, microcopy, RTL mirroring, and anti-patterns. **Never weakened by a project profile.**
- **Layer 2 — Project Design Profile (`design-profile.md`):** A project-local file instantiated from [design-profile.template.md](./templates/design-profile.template.md). Configures what gives the product unmistakable character—surface material (`liquid-glass` | `frosted-blur` | `translucent-tinted` | `solid-elevated` | `paper-flat`), neutral gray temperature, brand colors, 4-role typography pairing, corner temperament, density bias, iconography, motion/haptics/SFX, voice/AI presence, shell bindings, and real codebase token file paths—bounded by Layer 1 guardrails.

### Four Form-Factor Feel Targets (One Design Language, Zero Clone-UI)
Keep **Brand DNA** identical across platforms while morphing ergonomics and chrome by **size class + input modality** (never `navigator.userAgent` for layout):
1. **Mobile Touch (`Compact`, `pointer: coarse`) → iOS Feel**
2. **Tablet Hybrid (`Regular`, touch + pointer/stylus) → iPadOS Feel**
3. **Desktop Pointer + Keyboard (`Regular`, `pointer: fine`, `hover: hover`) → macOS Feel**
4. **Editorial / Marketing Website (`landing-mode`) → Apple.com Feel**

---

## 2. Mandatory Entry Protocol (States A / B / C / D)

On **every** invocation, run this fast read-only check before asking questions or editing UI:

### Step 1 — Deterministic Profile Lookup
Walk upward from `CWD` to `REPO_ROOT`, stopping at the first match:
1. `<nearest-package-root>/.agents/design-profile.md` *(explicit per-brand package override)*
2. `<repo-root>/.agents/design-profile.md` *(canonical default)*
3. `<repo-root>/docs/design-profile.md`
4. `<repo-root>/.design-profile.md`
5. `<repo-root>/design-profile.md`

*(If multiple root-level profiles exist across #2–#5, pause and ask the user which is authoritative.)*

### Step 2 — Route to Exact State

| Detected State | Condition | Exact Mandatory Procedure |
| :--- | :--- | :--- |
| **State A: `READY`** | Profile exists, `status: locked`, zero `<TBD>` placeholders, all active UI surfaces mapped, tracked token files synced. | 1. Load `design-profile.md` + identify active surface (`app-mode` / `landing-mode` / `native-apple`).<br>2. Load **only** the 1–3 required `references/*.md` files from [Section 6](#6-deterministic-progressive-disclosure-reference-router).<br>3. Execute the task.<br>4. Run the [Section 7 Self-Audit Gate](#7-mandatory-pre-delivery-self-audit-gate) before reporting done. |
| **State B: `BOOTSTRAP_BROWNFIELD`** | No profile found AND repo has existing non-starter UI (`>= 4` UI components/views OR `>= 2` custom style/token files OR active Capacitor/Electron/Tauri/Xcode/Flutter UI). | 1. **Zero-Question-First Rule:** Tell the user you are scanning the repo first so you don't ask redundant questions.<br>2. Read [13-discovery-and-interview-playbook.md](./references/13-discovery-and-interview-playbook.md) + [design-profile.template.md](./templates/design-profile.template.md).<br>3. Launch a **read-only Visual Discovery Subagent** (`TypeName: "research"`) using the exact 12-category prompt in Ref 13.<br>4. Present a concise `<= 25`-line Codebase Visual Brief + immediate HIG Red-Flag Preview.<br>5. Run the **6-Round Adaptive Interview** (skip-confirm clean existing code, surface contradictions, push back constructively on Layer 1 violations, and explicitly ask: **"Where should we save your project's `design-profile.md`?"** with `.agents/design-profile.md (Recommended)` first).<br>6. Validate all Pre-Lock Guardrails (`V-01`–`V-18` in Ref 12 §6), get user confirmation, and write the locked `design-profile.md`.<br>7. Read [14-dual-layer-audit-rubric.md](./references/14-dual-layer-audit-rubric.md) and immediately run the **Full Dual-Layer Baseline Audit** (Static + Live Multi-Viewport when runnable), delivering Scorecard + `file:line` citations + 4-phase Remediation Roadmap. |
| **State C: `BOOTSTRAP_GREENFIELD`** | No profile found AND repo is empty or unmodified starter scaffold. | 1. Read root manifests (`package.json`, `README.md`, `AGENTS.md`) — skip heavy discovery subagent.<br>2. Read [13-discovery-and-interview-playbook.md](./references/13-discovery-and-interview-playbook.md) + [design-profile.template.md](./templates/design-profile.template.md).<br>3. Run the **6-Round Greenfield Interview** starting with the Archetype Presets and asking **"Where should we save your project's `design-profile.md`?"** (default `.agents/design-profile.md`).<br>4. Validate `V-01`–`V-18`, write locked `design-profile.md`, offer to scaffold starter tokens, then proceed to State A. |
| **State D: `DRIFT_DETECTED`** | Profile exists, but is `draft`, missing a new repo surface, or `tracked_token_files` diverged from declared palette/surface/fonts. | 1. Pause before editing UI and show a compact **Drift Diff Table** (Profile vs. Codebase vs. HIG Impact).<br>2. Ask user to pick: **(1)** update profile to match code (after Layer 1 guardrail check), **(2)** keep profile as source of truth and flag code drift as `P2`, or **(3)** re-interview only drifted sections. |

---

## 3. Layer 1 Golden Quantitative Invariants (Non-Negotiable)

| Domain | Rule / Metric | Exact Floor / Ceiling |
| :--- | :--- | :--- |
| **Contrast (WCAG AA)** | Normal text (`<= 17`) / Large (`>= 18`) or Bold | **`>= 4.5:1`** normal · **`>= 3.0:1`** large/bold (**`7.0:1`** custom small target; Light + Dark + Increase Contrast) |
| **Color Variants** | Custom accent & semantic colors | **All 4 variants required** (`Light`, `Dark`, `HC Light`, `HC Dark`) — even in dark-only apps |
| **Hit Targets** | Default / Absolute Minimum | **Touch (iOS/iPadOS/watchOS/Mobile Web):** `44×44` / `28×28` · **Pointer (macOS/Desktop):** `28×28` / `20×20` · **visionOS:** `60×60` (`>=60` centers) · **tvOS:** `66×66` / `56×56` |
| **Control Spacing** | Gap around interactive controls | **`~12`** around bezeled controls · **`~24`** around borderless controls |
| **Concentric Radii** | Nested rounded surfaces | $R_{\text{inner}} = \max(R_{\min},\; R_{\text{outer}} - d_{\text{inset}})$ with $R_{\text{sheet}} \ge R_{\text{card}} \ge R_{\text{control}} \ge R_{\min} \ge 4$ |
| **Typography Floors** | Default / Minimum sizes & weight floor | **iOS/iPadOS:** `17` / `11` · **macOS:** `13` / `10` (web desktop `13–14`, prose `15–17`) · **Mobile Web `<input>`:** **`>= 16px`** (prevents Safari auto-zoom) · **Weight floor:** **`>= 400` Regular** (no Ultralight/Thin/Light on small text) |
| **Zoom & Leading** | Reflow & line spacing | **`>= 200%`** enlargement without clipping (`140%` watchOS); **never tight leading on `>= 3` lines**; `tabular-nums` on numbers/tables/timers |
| **Surface Layers** | Material separation & Clear Glass scrim | **Zero chrome glass/heavy blur in repeating content cards**; **zero glass-on-glass**; **`>= 35%` dark scrim** behind `clear` glass over bright media; mandatory opaque **Reduce Transparency** fallback |
| **Dark Mode Depth** | Base vs. Elevated luminance | Modal sheets, popovers & elevated surfaces MUST step lighter than the Base canvas (`ΔL* >= 4`) |
| **Prominence Caps** | Focal action restraint | **Max `1`** `.prominent` CTA per toolbar · **`1–2` max** prominent buttons per view or landing section |
| **Navigation Caps** | Tabs, sidebars, toolbars, titles | **`<= 5`** mobile tabs (+ optional Search tab) · **`<= 2`** sidebar hierarchy levels · **`<= 3`** toolbar groups · Titles **`< 15` chars** |
| **Menus & Dialogs** | Submenus, alerts, sheets, pickers | Submenu depth **`<= 1`** (`~5` items) · Pull-down **`>= 3`** items · Radio **`2–5`** items · Alerts **`<= 3`** buttons (Cancel never default) · **Sheet buttons (Mar 2026):** never `Done` alone; never `Back + Cancel + Done` together |
| **Segmented / Dots** | Compact selectors & pagination | Segmented **`<= 5`** (mobile) / **`5–7`** (wide) · macOS Tab Views **`<= 6`** · Page Controls **`<= ~10`** dots, **`<= 2`** glyphs |
| **Tooltips & Copy** | Help tags & section headers | Tooltips sentence case, **`60–75` chars**, no ending period · Section headers **Title-style (never forced ALL CAPS)** |

---

## 4. Compact Decision Trees

### 4.1 Navigation Chrome Morphing (Same Brand DNA, Native Form Factor)

| Need | Mobile (`Compact`) → iOS Feel | Tablet (`Regular` Touch) → iPadOS Feel | Desktop (`Regular` Pointer) → macOS Feel |
| :--- | :--- | :--- | :--- |
| **Top-level sections (`<= 5`)** | Bottom floating Tab Bar (+ optional scroll-minimize & trailing Search pill) | Top floating Tab Bar (`sidebarAdaptable` toggle to Sidebar) | Collapsible Leading Sidebar (`220–280px`) |
| **Deep hierarchy (`> 2` levels)** | Drill-down push stack inside tabs | 2-col or 3-col `NavigationSplitView` | 3-col Split View + Optional Trailing Inspector |
| **View actions** | Top/Bottom Toolbar (`<= 3` groups, max 1 prominent CTA, `⋯` overflow) | Top Toolbar (inset leading items for window controls) | Window Top Toolbar + Menu Bar / Command Palette (`⌘K`/`Ctrl+K`) |
| **In-view sub-modes** | Segmented Control (`<= 5`) | Segmented Control (`<= 5–7`) | Segmented Control in toolbar/inspector or Tab View (`<= 6`) |
| **Marketing / Landing (`landing-mode`)** | `48px` frosted Global Nav + `48px` sticky Local Ribbon (accordion links) + Footer accordions | `44px` Global Nav + `52px` sticky Local Ribbon | `44px` frosted Global Nav (`1024px`) + `52px` sticky Local Ribbon (`980px`) + 5-col Footer |

### 4.2 Presentation & Modality

| User Need | Mobile → iOS Feel | Tablet → iPadOS Feel | Desktop → macOS Feel |
| :--- | :--- | :--- | :--- |
| **Focused creation / multi-field form** | Inset Bottom Detent Sheet (`medium`/`large` + VoiceOver grabber) | Form Sheet (`medium`/`large`) or Centered Modal | Window-attached Sheet or Centered Modal Dialog |
| **Quick picker / contextual control tied to trigger** | Compact Bottom Sheet (auto-adapts) | Anchored Popover (outside tap saves & dismisses) | Anchored Popover (or detachable Panel) |
| **Confirm destructive action from button** | Source-anchored Action Sheet (Destructive top red, Cancel bottom) | Anchored Popover Action Sheet | Inline/Popover confirmation or Alert (for severe loss) |
| **Critical decision interruption** | Alert (`<= 3` buttons; Cancel leading, Action trailing; specific verb) | Alert | Alert (`Esc`/`⌘.` cancels; `Return` triggers safe default) |
| **Live metadata / formatting properties** | Bottom Sheet or Secondary Push View | Collapsible Trailing Inspector | Collapsible Trailing Inspector or floating Inspector Panel |

### 4.3 Controls & Menus

| Need | Canonical Control | Key Invariant |
| :--- | :--- | :--- |
| **Immediate binary ON/OFF setting in a list row** | **Switch** (`Toggle`) | Takes effect immediately (never needs a "Save" button); macOS prefers Checkboxes unless emphasizing a major setting. |
| **Multi-select, hierarchy, or form consent** | **Checkbox** | Supports mixed/indeterminate state; sentence-case label without period. |
| **Standalone toolbar/canvas binary toggle** | **Toggle Button** | Icon-only (tinted/filled when active) outside lists. |
| **Flat single choice (`2–5` visible vs. `> 5` compact)** | **Radio Buttons** (`2–5`) / **Pop-up Button** (`> 5`) | Pop-up displays active choice; no submenus, no multi-select, no commands. |
| **Commands, multi-select, or 1-level submenus (`>= 3`)** | **Pull-down Button** | Executes command & closes; for `1–2` actions use plain buttons instead. |
| **Object-specific right-click / long-press shortcuts** | **Context Menu** | Hides unavailable items (except macOS Cut/Copy/Paste); never shows shortcuts; **never pair Edit Menu + Context Menu on the same item**. |
| **Continuous range vs. small discrete integer** | **Slider** vs. **Stepper** | Pair desktop Sliders with numeric field for precision; Steppers always display current adjacent value. |

---

## 5. Master Anti-Patterns (Strictly Forbidden)

1. **Chrome blur/glass inside repeating content cards** or **glass-on-glass nesting**.
2. **Hard opaque bar backplates** fighting scrolling content instead of a Scroll Edge Effect.
3. **Actions inside a Tab Bar**, disabling/hiding empty tabs (explain why empty instead), or hiding desktop sidebars by default.
4. **Persistent logos inside app Navigation Bars** or **branded/text Launch Screens** (Launch Screens are blank skeletons).
5. **More than 1 prominent CTA in a toolbar** or **> 2 per view/landing section**.
6. **Generic button/alert copy** (`"OK"` on confirmations, `"Yes"`, `"No"`, `"Click here"`), blaming errors, `"we"` voice, or **forced ALL-CAPS section headers**.
7. **Invalid Sheet buttons** (`Done` alone, or `Back + Cancel + Done` together) or **Cancel as default Alert button**.
8. **`Ultralight`/`Thin`/`Light` (`100–300`) weights** on body/small UI, tight leading on `>= 3` lines, or **`< 16px` mobile web inputs**.
9. **Placeholder-only inputs** without persistent visible labels.
10. **Branching UI layout on `navigator.userAgent`** instead of size classes + `(pointer)` / `(hover)` / `@container`, or dropping features in compact layouts.
11. **Desktop-cloned `28px` touch targets on mobile** OR **mobile bottom tab bars stretched across `1440px` desktop monitors**.
12. **Fixed pixel heights on text containers** (breaks 200% zoom) or **`100vh`** on mobile web (use `100dvh` + `viewport-fit=cover` + `env(safe-area-inset-*)`).
13. **Color-only status indicators** (always pair with distinct icon shape or label).
14. **Ignoring `prefers-reduced-motion`, `prefers-reduced-transparency`, `prefers-contrast: more`, or `:focus-visible`** (`outline: none` without replacement).
15. **Auto-playing carousels/video without visible Pause controls**, scroll-jacking on web, non-interruptible animations, or **deceptive/anthropomorphic AI UI**.

---

## 6. Deterministic Progressive-Disclosure Reference Router

**Loading Rule:** NEVER bulk-load all 14 references. Keep `SKILL.md` + project `design-profile.md` active, and read **only** the 1–3 files matched to the current task (use line ranges on large files like `02-typography-writing-rtl.md`):

| Task / Entry State | Load ONLY These Files |
| :--- | :--- |
| **Bootstrap (State B Brownfield / State C Greenfield)** | [13-discovery-and-interview-playbook.md](./references/13-discovery-and-interview-playbook.md) + [design-profile.template.md](./templates/design-profile.template.md) *(+ [12-design-profile-architecture.md](./references/12-design-profile-architecture.md) §6 for `V-01`–`V-18` validation & archetype presets)* |
| **Baseline Audit or On-Demand UI Audit (`AUDIT_UI`)** | [14-dual-layer-audit-rubric.md](./references/14-dual-layer-audit-rubric.md) + ([11-web-app-responsive-hig.md](./references/11-web-app-responsive-hig.md) for App Mode / [10-web-editorial-landing.md](./references/10-web-editorial-landing.md) for Landing Mode) |
| **Principles, 7 Platforms, macOS Touch, iPhone Duo** | [01-principles-and-platforms.md](./references/01-principles-and-platforms.md) |
| **Typography Tables (All 33), Writing, RTL, Inclusion** | [02-typography-writing-rtl.md](./references/02-typography-writing-rtl.md) *(read specific Part 1 / 2 / 3 / 4)* |
| **Layout, Safe Areas, Hit Targets, Concentricity, Windows** | [03-layout-spacing-geometry.md](./references/03-layout-spacing-geometry.md) |
| **Unified Colors (RGB/Hex), Dark Mode, Liquid Glass & Blurs** | [04-color-darkmode-materials.md](./references/04-color-darkmode-materials.md) |
| **SF Symbols 7, Interface/App Icons, P3 Images, Charts** | [05-icons-symbols-media.md](./references/05-icons-symbols-media.md) |
| **Tab Bars, Sidebars, Toolbars, Menus, Buttons, Ornaments** | [06-navigation-chrome-menus.md](./references/06-navigation-chrome-menus.md) |
| **Lists, Sheets, Popovers, Alerts, Loading, Onboarding** | [07-lists-sheets-modality.md](./references/07-lists-sheets-modality.md) |
| **Forms, Toggles, Pickers, Gestures, Shortcuts, Pointers** | [08-inputs-controls-gestures.md](./references/08-inputs-controls-gestures.md) |
| **Motion, Haptics, Accessibility/WCAG, GenAI UX, Widgets** | [09-motion-a11y-genai-system.md](./references/09-motion-a11y-genai-system.md) |
| **Marketing / Product Landing Pages (`landing-mode`)** | [10-web-editorial-landing.md](./references/10-web-editorial-landing.md) |
| **Responsive Web Apps & Hybrid Shells (`app-mode`)** | [11-web-app-responsive-hig.md](./references/11-web-app-responsive-hig.md) |

---

## 7. Mandatory Pre-Delivery Self-Audit Gate

Before reporting done on **any** UI creation, edit, or refactor, verify all 8 points on every touched file (fix any `P0`/`P1` failure immediately):

1. **Layer 2 Fidelity:** Zero rogue hex colors, ad-hoc radii, or off-profile font families—all styling binds to the tokens declared in `design-profile.md` (Section J) and matches the active surface mode (`app-mode` vs. `landing-mode`).
2. **Ergonomics & Targets:** Coarse touch targets `>= 44×44`, fine pointer targets `>= 28×28`, mobile web inputs `>= 16px`, proper `12`/`24` spacing, `100dvh`, and `env(safe-area-inset-*)`.
3. **Material & Elevation Hygiene:** Chrome translucency strictly on the functional layer, zero blur-on-cards or glass-on-glass, clear Dark Mode Base→Elevated step, opaque `prefers-reduced-transparency` fallback.
4. **Contrast & Color Safety:** `>= 4.5:1` normal / `>= 3.0:1` large or bold in both Light & Dark modes, Increased Contrast safe, zero color-only state cues.
5. **Typography & Concentricity:** Weight `>= 400`, no tight leading on `>= 3` lines, `tabular-nums` on numbers, concentric nested radii, clean reflow at `200%` text zoom.
6. **Chrome, Modality & Copy:** Prominence budget obeyed (`<= 1` prominent toolbar CTA), valid Sheet/Alert button combinations, persistent input labels, specific action verbs, Title-style section headers.
7. **Accessibility & Motion:** Visible `:focus-visible`, full keyboard navigation (`Esc`/`Return`/Tab), ARIA/VoiceOver labels, interruptible motion with `prefers-reduced-motion` cross-fade.
8. **Live Visual Check (when runnable):** Inspect the rendered screen at Mobile (`390×844`) and Desktop (`1440×900`) across Light and Dark modes (plus Tablet `820×1180` when layout morphs) — passing builds never prove a screen looks right.
