# Concentric — Reference 13: First-Run Discovery Subagent & 6-Round Adaptive Interview Playbook

> **When to Load:** Load this file ONLY during **State B (Brownfield Bootstrap)**, **State C (Greenfield Bootstrap)**, or **State D (Targeted Drift Re-Interview)**. Never load during normal State A UI tasks.
>
> **Storage Path Prompt Rule:** During Round 1 of the interview, always ask the user: **"Where should we save your project's `design-profile.md`?"** recommending `.agents/design-profile.md` first, with `docs/design-profile.md` or a custom path as alternatives.

---

## 2. Codebase Visual Discovery Subagent Specification

### 2.1 Why Discovery Runs in an Isolated Read-Only Subagent

A thorough brownfield visual scan touches `package.json`, build configs, CSS/Tailwind themes, 15–60 UI components, native shell manifests, and product docs—easily **35,000–85,000 tokens** of raw file reads. Running that scan directly in the primary conversation pollutes the coordinator's context before the interview even begins.

* **Subagent Type:** Invoke built-in read-only `research` subagent (`TypeName: "research"`, `Role: "Visual Discovery Scanner"`, `Workspace: "inherit"`). If `research` is unavailable in an external runtime, invoke `self` with an explicit strict read-only instruction.
* **Output Budget:** The subagent returns **one compact, structured Discovery Inventory** (~1,500–3,000 tokens) containing concrete extracted facts, exact file:line evidence, confidence tags, detected contradictions, and an immediate HIG red-flag preview.
* **Hard Rules for Subagent:** Read-only only; never modify files; never guess missing tokens; cite exact file paths and line numbers for every claim; cap exhaustive lists to top representative files + total occurrence counts.

---

### 2.2 Universal Multi-Stack Detection & Extraction Heuristics

The Discovery Subagent must recognize and extract design signals across **all three major UI ecosystems**:

| Ecosystem | Stack / Framework Fingerprints | Where Design Tokens & Surfaces Live | Where Chrome, Modality & Shell Rules Live |
| :--- | :--- | :--- | :--- |
| **Web Frameworks** | `package.json` deps: `react`, `next`, `vite`, `astro`, `vue`, `nuxt`, `svelte`, `solid-js`, `@angular/core` | `*.css`, `*.scss`, `tokens.css`, `globals.css`, `variables.css`, `theme.ts`, `tokens.json` | Layout shells (`Layout.*`, `AppShell.*`, `Sidebar.*`, `TabBar.*`, `Header.*`, `Nav.*`), router layouts |
| **Tailwind v3 & v4** | `tailwindcss` in `package.json`; `tailwind.config.{js,ts,cjs,mjs}` (v3); `@import "tailwindcss"` + `@theme { ... }` / `@custom-variant dark` (v4) | `theme.extend` (v3) or `@theme` / `:root` / `.dark` blocks (v4); arbitrary values (`bg-[#...]`, `rounded-[...]`, `backdrop-blur-*`) | Utility composition in shared UI primitives (`components/ui/*`) |
| **CSS-in-JS & UI Kits** | `styled-components`, `@emotion/*`, `@vanilla-extract/css`, `@pandacss/dev`, `@stylexjs/*`; `@radix-ui/*`, `shadcn` (`components.json`), `@base-ui-components/*`, `react-aria`, `@headlessui/*`, `@mui/*`, `@chakra-ui/*`, `antd`, `@mantine/*` | `ThemeProvider`, `createTheme()`, `panda.config.*`, `components.json` (`baseColor`, `cssVariables`), `*.css.ts` | Dialog/Sheet/Drawer/Popover/DropdownMenu/Tooltip wrappers (`components/ui/dialog.*`, `sheet.*`, `popover.*`) |
| **Native Apple** | `*.xcodeproj`, `*.xcworkspace`, `Package.swift`, `*.swift`, `*.m`, `*.storyboard`, `*.xib` | `Assets.xcassets/**/*.colorset/Contents.json` (Light/Dark/HighContrast RGB/P3), `Color.*`, `UIColor.*`, `NSColor.*`, `.glassEffect`, `.ultraThinMaterial`, `UIVisualEffectView`, `NSVisualEffectView`, `Info.plist` (`UIAppFonts`, `UIUserInterfaceStyle`) | `TabView`, `NavigationSplitView`, `NavigationStack`, `.toolbar`, `.sheet`, `.popover`, `.alert`, `.confirmationDialog`, `.inspector`, `WindowGroup`, `Settings` |
| **Capacitor / Mobile WebView** | `capacitor.config.{ts,json}`, `@capacitor/core`, `@capacitor/status-bar`, `@capacitor/haptics`, `@capacitor/keyboard`, `ios/App/App/Info.plist`, `android/app/src/.../MainActivity.*` | Web CSS + `viewport-fit=cover` in `index.html`, `env(safe-area-inset-*)`, Android `enableEdgeToEdge()`, status bar style config | Hardware back button listeners (`App.addListener('backButton')`), keyboard resize mode (`KeyboardResize`), safe-area padding wrappers |
| **Electron / Tauri Desktop** | `electron`, `electron-builder`, `electron-forge`, `@tauri-apps/*`, `src-tauri/tauri.conf.json` | Web CSS + `BrowserWindow({ titleBarStyle, trafficLightPosition, vibrancy, backgroundMaterial })` or Tauri `titleBarStyle` / `window-vibrancy` | `-webkit-app-region: drag/no-drag`, native `Menu.buildFromTemplate`, custom macOS traffic-light safe insets, window-controls-overlay (Windows) |
| **React Native / Expo / Flutter** | `react-native`, `expo`, `app.json`, `nativewind`, `tamagui`, `pubspec.yaml`, `*.dart` | `ThemeData` / `CupertinoThemeData`, `StyleSheet.create`, `tamagui.config.ts`, `expo-blur` (`BlurView`), `BackdropFilter`, `SafeAreaProvider` | `@react-navigation/*`, `expo-router`, `CupertinoTabScaffold`, `NavigationBar`, `showCupertinoModalPopup`, `BottomSheet` |

---

### 2.3 Complete 12-Category Visual & Ergonomic Extraction Checklist

Every Discovery Subagent run **must** inspect and report on all 12 categories below (explicitly marking `missing-in-code` rather than omitting a category):

| # | Category | Concrete Artifacts & Code Signals to Extract | Contradiction / Red-Flag Detectors |
| :---: | :--- | :--- | :--- |
| **1** | **Platform & Shell Targets** | Web/PWA (`manifest.webmanifest`), iOS/iPadOS/macOS native, Capacitor (iOS/Android), Electron/Tauri (macOS/Windows), RN/Expo, Flutter; minimum OS targets & viewport meta tags. | `navigator.userAgent` / `isMobile()` layout branching; missing `viewport-fit=cover` on mobile web/Capacitor; `user-scalable=no` or `maximum-scale=1` (a11y violation). |
| **2** | **App vs. Landing Surfaces** | Monorepo packages (`apps/*`, `packages/*`), distinct route groups (`/marketing`, `/app`, `/docs`), separate builds (e.g., Vite app + Astro landing site). | Shared CSS leaking landing-page huge spacing/fonts into app chrome, or app-dense `13px` controls leaking onto marketing hero. |
| **3** | **Color Tokens & Light/Dark Support** | Custom properties (`--color-*`, `--bg-*`, `--surface-*`, `--accent-*`), `.colorset` JSONs, Tailwind palette, Light/Dark switching mechanism (`prefers-color-scheme`, `.dark`, `[data-theme]`), Increased Contrast variants, semantic status colors (red/orange/green/blue). | Hardcoded raw hex colors scattered outside token files; multiple competing brand accents; missing Dark Mode; flat dark mode (no Base vs. Elevated step between canvas and modals/sheets); low-contrast gray-on-gray text. |
| **4** | **Surface, Blur, Glass, Shadow & Border Patterns** | `backdrop-filter: blur(...)`, `saturate(...)`, `.glassEffect()`, `UIVisualEffectView`, `NSVisualEffectView`, `box-shadow` elevation scale, hairline borders (`0.5px` / `1px` rgba), scroll edge fades (`mask-image` / `ScrollEdgeEffect`). | Heavy `backdrop-filter` / glass applied to repeating content cards/rows; nested blur-on-blur (popover over blurred toolbar over blurred card); heavy dark drop-shadows in Dark Mode; opaque solid bars fighting scroll content. |
| **5** | **Typography, Font Imports, Scales & Prose Rules** | `@font-face`, Google/Fontsource imports, `UIAppFonts`, CSS font stacks (`-apple-system`, `SF Pro`, custom sans/serif/mono), type scale sizes & line-heights, letter-spacing/tracking, `font-variant-numeric: tabular-nums`, reading/prose max-width (`ch` / `px`). | `font-weight: 100/200/300` on body/small text; `<input>` font-size `< 16px` on mobile web (triggers iOS Safari auto-zoom); fixed pixel heights on text containers; `text-transform: uppercase` on section headers; tight line-height on multi-line paragraphs. |
| **6** | **Radii, Spacing, Grid & Density System** | Border-radius tokens (`--radius-*`, `rounded-*`, `cornerRadius`), spacing scale (4px/8px grid), container widths, list row heights, desktop vs. mobile density differences, concentric nesting patterns. | 5+ uncoordinated ad-hoc radii (`5px`, `7px`, `10px`, `14px`, `18px`); inner cards/buttons using the *same* or *larger* radius than their outer padded container (breaks concentricity). |
| **7** | **Navigation & Chrome Components** | Tab bars, sidebars, toolbars, top headers, local sticky ribbons, menu bars, command palettes (`⌘K`), breadcrumbs, segmented controls; count of top-level tabs, sidebar nesting depth, toolbar button grouping & prominent CTA count. | `> 5` tabs in bottom tab bar; actions placed inside tab bars; bottom tab bar stretched across `1440px` desktop; desktop sidebar forced permanently open on `390px` mobile; logos crammed inside app nav bars; `> 1` prominent CTA in a toolbar. |
| **8** | **Presentation & Modality Components** | Sheets/bottom drawers, popovers, dialogs/modals, confirmation alerts, action sheets, trailing inspectors, toast/banner notifications; button ordering (`Cancel` / `Done` / `Destructive`), dismissal behaviors (`Esc`, backdrop click, drag grabber). | Desktop centered modal used on mobile instead of bottom sheet (or mobile sheet used for tiny desktop picker); Alert with `> 3` buttons or `Cancel` highlighted as default; Sheet with `Done` alone or `Back + Cancel + Done` simultaneously; blocking full-screen modal for non-critical settings. |
| **9** | **Form & Input Primitives** | Buttons (variants, sizes, hit target px), toggles/switches vs. checkboxes vs. radio groups, text inputs/textareas, selects/pop-up vs. pull-down menus, sliders, steppers, segmented controls, validation error display. | Touch buttons `< 44×44px` on coarse/mobile viewports; placeholder-only inputs (no persistent label); Switch requiring a "Save" button; generic button text (`OK`, `Yes`, `Submit`, `Click here`); missing disabled/focus/loading states. |
| **10** | **Iconography & Motion/Animation Libraries** | Icon packages (`lucide-react`, `phosphor`, `heroicons`, SF Symbols, custom SVGs), stroke width, filled vs. outlined states; motion libraries (`framer-motion` / `motion`, `react-spring`, CSS transitions/keyframes, SwiftUI springs), easing curves, durations, haptics. | Mixing 2–3 inconsistent icon sets (e.g., thin Lucide + thick Material + custom SVGs); linear/sluggish `> 500ms` UI transitions; non-interruptible animations; auto-playing video/carousels with no visible Pause button. |
| **11** | **Accessibility, Safe-Area & Ergonomic Hooks** | `@media (prefers-reduced-motion)`, `@media (prefers-contrast)`, `@media (prefers-reduced-transparency)`, `@media (pointer: coarse/fine)`, `@media (hover: hover)`, `:focus-visible`, `aria-*`, `role=`, `env(safe-area-inset-*)`, `100dvh`, RTL (`dir`, CSS logical properties `inline-start/end`). | `outline: none` without `:focus-visible` replacement; `100vh` (breaks mobile dynamic toolbars) instead of `100dvh`; zero `prefers-reduced-motion` or `prefers-reduced-transparency` rules; clickable `<div>` elements without keyboard handlers; status conveyed by color alone. |
| **12** | **Product Positioning, Domain & Brand Voice** | `README.md`, `AGENTS.md`, `docs/architecture.md`, `docs/decisions.md`, landing hero copy, empty states, error copy, onboarding flows, AI/streaming UX copy (if any). | Blaming error messages or `"we"` voice in UI copy; branded splash/launch screens with logos/marketing; aggressive upfront sign-in/permission walls before value is shown; generic `"Processing..."` AI spinners. |

---

### 2.4 Copy-Ready Discovery Subagent Prompt Template

> Store this verbatim in `references/13-discovery-and-interview-playbook.md` and pass it when invoking `invoke_subagent(TypeName="research", Role="Visual Discovery Scanner", Prompt=...)`.

```markdown
You are a Read-Only Visual & Design-System Discovery Subagent.
Your mission is to inspect the repository at `{{WORKSPACE_ROOT}}` and extract a factual,
evidence-backed inventory of everything visually, structurally, and ergonomically present
in the codebase so the coordinator can run a fast, zero-redundancy Design Profile interview.

STRICT RULES:
1. READ-ONLY. Never modify, create, or delete any files.
2. NEVER guess or invent values. Every extracted token, component, or pattern MUST include
   an exact `file:line` citation (or glob + count for widespread patterns).
3. Cover ALL 12 categories below. If a category has nothing in code, explicitly mark it
   `missing-in-code` rather than omitting it.
4. Keep your final report compact (target 1,500–2,800 tokens): summarize repetitive files
   with counts and top 2–3 representative citations.
5. Tag every finding with one of three confidence statuses:
   - `confirmed-in-code`: consistent, unambiguous implementation found.
   - `inconsistent-in-code`: competing values/patterns found (list each variant + file count).
   - `missing-in-code`: absent or unimplemented.

INSPECTION ORDER:
1. Read workspace manifests & docs first: root `package.json`, workspace configs
   (`pnpm-workspace.yaml`, `turbo.json`, `*.xcodeproj`, `pubspec.yaml`, `Cargo.toml`,
   `capacitor.config.*`, `tauri.conf.json`), `README.md`, `AGENTS.md`, `docs/architecture.md`.
2. Locate all UI surfaces (apps, packages, landing sites, native targets) and classify each
   as `app-mode`, `landing-mode`, `native-apple`, or `docs-mode`.
3. Locate all styling, theme, and token files (CSS/SCSS, Tailwind v3/v4 `@theme`,
   CSS-in-JS themes, `.xcassets` Color Sets, `Info.plist`, `components.json`).
4. Sample core layout/navigation shells, presentation/modality wrappers (sheets, modals,
   popovers, alerts, drawers), and form/button/input primitives.
5. Grep across UI code for ergonomic & accessibility signals:
   - `backdrop-filter`, `glassEffect`, `VisualEffect`, `box-shadow`
   - `prefers-color-scheme`, `prefers-reduced-motion`, `prefers-reduced-transparency`,
     `prefers-contrast`, `pointer: coarse`, `hover: hover`, `@container`
   - `viewport-fit`, `safe-area-inset`, `100vh`, `100dvh`, `navigator.userAgent`
   - `focus-visible`, `outline: none`, `tabular-nums`, `text-transform: uppercase`
   - Hardcoded hex colors (`#[0-9a-fA-F]{3,8}`) outside token files
   - Icon & motion library imports

RETURN FORMAT:
Send back a single structured message matching the exact "Discovery Inventory Schema":
- Header YAML block (`repo_type`, `tech_stack`, `surfaces`, `tracked_token_files`,
  `overall_maturity`)
- 12 numbered category sections (each with: `status`, `extracted_facts` with `file:line`,
  `contradictions` if any, and `interview_hint`: `SKIP_CONFIRM` | `RESOLVE_CONFLICT` | `ASK_FRESH`)
- Section 13: `Immediate HIG Red-Flag Preview` (top 5–10 concrete P0/P1 hazards spotted
  with exact `file:line` citations)
- Section 14: `Recommended Pre-Filled Defaults` (concise bullet list mapping discovered
  facts onto Design Profile fields: surface strategy, palette, fonts, radii, density, voice).
```

---

### 2.5 Structured Discovery Inventory Output Schema

The Discovery Subagent returns the following deterministic Markdown + YAML payload so the coordinator can parse it unambiguously without re-reading raw source files:

````markdown
## Codebase Visual Discovery Inventory

```yaml
schema: discovery-inventory/v1
repo_type: brownfield-monorepo # brownfield-single | brownfield-monorepo | native-apple | hybrid-multiplatform
tech_stack:
  frameworks: [react-19, vite-6, astro-5]
  styling: [tailwindcss-v4, css-custom-properties]
  ui_primitives: [radix-ui]
  shells: [web-pwa, electron-macos-windows, capacitor-ios-android]
  icons: [lucide-react]
  motion: [css-transitions]
surfaces:
  - id: main-app
    path: apps/web
    mode: app-mode # app-mode | landing-mode | native-apple | docs-mode
    targets: [web, ios-capacitor, android-capacitor, macos-electron, windows-electron]
  - id: marketing-site
    path: apps/site
    mode: landing-mode
    targets: [web]
tracked_token_files:
  - packages/ui/src/tokens.css
  - apps/site/src/styles/global.css
overall_maturity: partial-system # ad-hoc | partial-system | mature-tokens
```

### Category Findings (1–12)

| # | Category | Confidence | Interview Hint | Key Facts (`file:line`) & Contradictions |
| :- | :--- | :--- | :--- | :--- |
| 1 | Platform & Shell Targets | `confirmed-in-code` | `SKIP_CONFIRM` | Web + Electron (`apps/desktop/src/main.ts:42`) + Capacitor (`apps/mobile/capacitor.config.ts:8`). Missing `viewport-fit=cover` in `apps/web/index.html:6`. |
| 2 | App vs. Landing Surfaces | `confirmed-in-code` | `SKIP_CONFIRM` | 2 surfaces: `apps/web` (`app-mode`) and `apps/site` (`landing-mode`). Currently duplicate separate color definitions. |
| 3 | Color Tokens & Light/Dark | `inconsistent-in-code` | `RESOLVE_CONFLICT` | Warm dark canvas `#141210` in `packages/ui/src/tokens.css:12`, but 27 raw `#3B82F6` / `#F59E0B` hex values hardcoded across `apps/web/src/components/*`. No Light Mode tokens defined. |
| 4 | Surface / Blur / Glass | `inconsistent-in-code` | `RESOLVE_CONFLICT` | `backdrop-filter: blur(16px)` on top bar (`Header.tsx:19`) AND on repeating story cards (`StoryCard.tsx:31`). No `prefers-reduced-transparency` fallback. |
| 5 | Typography & Prose | `confirmed-in-code` | `SKIP_CONFIRM` | UI sans: Inter (`tokens.css:4`); Story prose: Newsreader serif (`17px/1.65`, `65ch`). Inputs use `14px` on mobile (`Input.tsx:22`). |
| 6 | Radii, Spacing & Density | `inconsistent-in-code` | `RESOLVE_CONFLICT` | 5 ad-hoc radii (`6px`, `8px`, `10px`, `12px`, `16px`); inner buttons inside `12px` cards also use `12px` (non-concentric). |
| 7 | Navigation & Chrome | `confirmed-in-code` | `RESOLVE_CONFLICT` | Desktop sidebar (`240px`) + mobile bottom drawer. Mobile lacks bottom tab bar; logo placed inside top nav bar (`Header.tsx:28`). |
| 8 | Presentation & Modality | `inconsistent-in-code` | `RESOLVE_CONFLICT` | Radix Dialog centered modal used on both desktop and `390px` mobile (`SettingsModal.tsx:15`); no mobile bottom detent sheet. |
| 9 | Form & Input Primitives | `inconsistent-in-code` | `RESOLVE_CONFLICT` | Icon buttons `32×32px` on all viewports (`IconButton.tsx:11`); switches save immediately (`SettingsRow.tsx:44`). |
| 10 | Iconography & Motion | `confirmed-in-code` | `SKIP_CONFIRM` | `lucide-react` (`strokeWidth=1.75`) everywhere; CSS `150ms ease-out` transitions. |
| 11 | Accessibility & Safe Areas | `missing-in-code` | `ASK_FRESH` | Zero matches for `prefers-reduced-motion`, `prefers-contrast`, `prefers-reduced-transparency`, or `env(safe-area-inset-*)`. Uses `100vh` in `AppShell.tsx:9`. |
| 12 | Product Positioning & Voice | `confirmed-in-code` | `SKIP_CONFIRM` | `AGENTS.md:45`: "A calm roleplay app, not a dashboard or a general assistant." Local-first, quiet, warm tone. |

### Immediate HIG Red-Flag Preview
1. **[P0 A11y/Ergonomics]** `apps/web/src/components/IconButton.tsx:11` — `32×32px` hit targets on mobile touch (HIG floor: `44×44px`).
2. **[P0 Mobile Web]** `apps/web/src/components/Input.tsx:22` — `14px` text input font-size triggers Safari iOS auto-zoom (floor: `≥ 16px`).
3. **[P0 Safe Area / Viewport]** `apps/web/index.html:6` & `AppShell.tsx:9` — missing `viewport-fit=cover`, zero `env(safe-area-inset-*)`, uses `100vh` instead of `100dvh`.
4. **[P1 Material Layer]** `apps/web/src/components/StoryCard.tsx:31` — chrome-grade `backdrop-filter: blur(16px)` applied inside repeating content cards (violates functional vs. content layer separation).
5. **[P1 Modality]** `apps/web/src/components/SettingsModal.tsx:15` — desktop centered dialog cloned onto `390px` mobile instead of bottom detent sheet.

### Recommended Pre-Filled Defaults for Interview
- **Archetype:** Calm Reading / Craft Sanctuary (`app-mode`) + Editorial Narrative (`landing-mode`)
- **Surface Strategy:** `frosted-blur` for floating chrome, solid warm surfaces for content cards
- **Typography:** Keep `Inter` (or System SF) for UI chrome + `Newsreader` serif for long-form prose
- **Color Direction:** Formalize warm charcoal dark canvas + confirm Light Mode pair + pick 1 canonical brand accent
````

---

## 3. Exhaustive Adaptive Interview Protocol (6-Round Architecture)

### 3.1 Interaction Rules, Tooling Fallback & Adaptive Mechanics

The interview must cover **100% of `design-profile.template.md` dimensions** without ever dumping a 40-question wall of text.

#### Turn Discipline & Tool Selection
1. **Strictly 6 Focused Rounds** (3–5 decisions per round; max 6 rounds total).
2. **Primary Interaction Mechanism:**
   * If the host agent exposes a structured questioning tool (`ask_question`), use it for all discrete single-select and multi-select choices (surface strategy, platform targets, neutral temperature, density, icon set, motion personality), with 1 concise open follow-up when brand nuance or custom hex/font names are needed.
   * **CLI / ACP Graceful Fallback:** When `ask_question` is not available in the toolset, present each round as a **crisp numbered decision card** (`1.`, `2.`, `3.`) with lettered choices (`a/b/c`), a **bold `[Recommended Default]`** tag on every item, and a single-line shortcut at the bottom: *"Reply with numbers/letters to override, or say **'accept defaults'** to lock Round N and move on."*
3. **Three Adaptive Mechanics (Mandatory in Every Round):**
   * **Mechanic A — Smart Confirmation Fast-Path (`SKIP_CONFIRM`):** When the Discovery Subagent found an unambiguous, HIG-compliant implementation, **do not ask the user to re-specify it**. List it in a compact `Confirmed from codebase (keeping unless you want to change)` header at the top of the round.
   * **Mechanic B — Explicit Contradiction Resolution (`RESOLVE_CONFLICT`):** Whenever the codebase has competing values, show the exact variants and occurrence counts so the user decides which one wins (e.g., *"Found 3 blues across 28 files (`#2563EB` ×14, `#007AFF` ×5, `#3B82F6` ×9). Which is your true brand accent?"*).
   * **Mechanic C — Constructive Layer 1 Pushback:** Whenever a user preference (or existing code pattern) violates a Layer 1 Apple HIG invariant, **never silently comply** and **never simply say "no"**. Use the 3-step pushback script:
     1. *Validate aesthetic intent* ("You want an ultra-clean, light, airy editorial look.")
     2. *State the concrete HIG/ergonomic failure* ("`font-weight: 200` Thin at `13–15px` fails legibility on non-Retina displays and under bright light.")
     3. *Offer the exact HIG-compliant technique that achieves the same feel* ("Keep `Regular (400)` for body text, lighten contrast subtly within the `4.5:1` floor using `secondaryLabel`, and open line-height to `1.55`—you get the exact same airy feel with crisp legibility.")

---

### 3.2 The 6-Round Exhaustive Curriculum (100% Template Coverage)

Every round maps cleanly to dedicated sections of `design-profile.template.md`:

| Round | Focus Area | Template Dimensions Locked | Adaptive Behavior (Brownfield vs. Greenfield) |
| :---: | :--- | :--- | :--- |
| **Round 1** | **Product Identity, Archetype & Surface Topology** | Brand positioning, 3–4 emotional/tone adjectives, target platforms/shells (iOS, iPadOS, macOS, Android, Web, Windows, visionOS, etc.), monorepo `surfaces:` map (`app-mode` / `landing-mode` / `native-apple` / `docs-mode`), profile file path (`.agents/design-profile.md` vs. `docs/design-profile.md`). | **Brownfield:** Pre-fill stack, platforms, surfaces & positioning from Discovery #1, #2, #12; confirm missing surfaces or planned platforms.<br>**Greenfield:** Present the 5 Archetype Presets ([§3.3](#33-greenfield-archetype-presets-fast-start-catalog)) + platform & surface picker. |
| **Round 2** | **Surface Material Strategy & Elevation Architecture** | Primary chrome material (`liquid-glass` \| `frosted-blur` \| `solid-elevated`), content-layer surface treatment (solid flat vs. subtle grouped cards), Base vs. Elevated dark-mode depth strategy, scroll edge effect (`soft-fade` \| `hard-hairline` \| `none`), border style (hairline translucent vs. subtle solid), `prefers-reduced-transparency` fallback style. | **Brownfield:** Surface any blur-on-cards or glass-on-glass conflicts from Discovery #4; lock strict functional-chrome vs. content separation.<br>**Greenfield:** Pre-fill from chosen Archetype Preset. |
| **Round 3** | **Color System, Neutral Temperature & Brand Restraint** | Appearance support (`system-auto` Light+Dark, Light-first, Dark-first — note HIG strongly recommends supporting both), neutral canvas temperature (`apple-pure`, `warm-paper-charcoal`, `cool-slate`, `oled-true-black`), primary brand accent (Light + Dark + Increased Contrast variants), optional secondary accent (strictly bounded), semantic status colors (Apple unified defaults vs. harmonized custom), accent restraint budget (1 prominent CTA per toolbar, monochromatic chrome). | **Brownfield:** Reconcile hardcoded hex drift & competing accents from Discovery #3; flag missing Light or Dark mode.<br>**Greenfield:** Suggest harmonized Light/Dark/Elevated/High-Contrast token table for user's brand hue. |
| **Round 4** | **Typography Pairing, Optical Scale & Prose Rules** | UI chrome typeface (System SF / Inter / custom), Display/Editorial typeface (for headings or Landing Mode), Long-form reading / prose typeface (if applicable, e.g., serif + `60–72ch` measure), Monospace typeface (code/data), type scale baseline (`apple-default` `17px` mobile / `13–14px` desktop vs. `relaxed-reading` `15–17px` desktop prose), tabular numerals rule, weight floor (`400–700`), Dynamic Type / 200% zoom reflow commitment. | **Brownfield:** Confirm detected `@font-face` / `UIAppFonts` from Discovery #5; flag `<16px` mobile inputs or thin-weight usage.<br>**Greenfield:** Propose 3 crisp pairings matching Archetype. |
| **Round 5** | **Geometry, Density, Iconography & Motion Personality** | Base outer container radius (`8px` sharp-pro / `12–16px` balanced / `20–26px` OS 26 soft) + concentric formula lock, layout density (`airy-calm`, `balanced-apple`, `compact-pro`), icon library (SF Symbols / Lucide / Phosphor / custom) + stroke weight + filled/outlined tab convention, motion personality (`apple-spring`, `calm-restrained`, `crisp-instant`), haptics policy (native/Capacitor), `prefers-reduced-motion` cross-fade rule. | **Brownfield:** Collapse ad-hoc radii & mixed icon libraries from Discovery #6 & #10 into one canonical system.<br>**Greenfield:** Pre-fill concentric scale + matching icon & motion profile. |
| **Round 6** | **Platform Morphing, Navigation, Copy Voice & Multi-Surface Overrides** | Responsive form-factor contract (`Mobile→iOS`, `Tablet→iPadOS`, `Desktop→macOS`), primary navigation chrome (Bottom Tab Bar ≤5 / Collapsible Sidebar ≤2 levels / Top Ribbon), modality defaults (Bottom Detent Sheets on compact ↔ Popovers/Inspectors on desktop), UX copy voice & tone (calm/warm, crisp/utilitarian, editorial) + HIG writing rules, GenAI UX rules (if product uses AI), RTL / localization scope, and **Multi-Surface Override Block** (App Mode vs. Landing Mode differences). | **Brownfield:** Resolve desktop-clone-on-mobile, nav-bar logo, or modal mismatches from Discovery #7, #8, #9, #11, #12.<br>**Greenfield:** Lock navigation & multi-surface overrides cleanly before writing. |

> **Fast-Track Rule:** If a brownfield codebase has `SKIP_CONFIRM` on every item in a round (e.g., Round 4 Typography is already 100% clean and HIG-compliant), merge that round's 1-line confirmation banner into the neighboring round so the user completes setup in **3–4 brisk exchanges** without losing coverage of a single field!

---

### 3.3 Greenfield Archetype Presets (Fast-Start Catalog)

Presented in Round 1 for State C (Greenfield) projects—each preset is **100% Layer 1 HIG-compliant out of the box** while establishing a distinct visual identity:

| # | Archetype Preset | Surface Strategy | Neutral Temperature | Typography Pairing | Base Radius & Density | Best For |
| :- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A** | **Apple OS 26 Native** *(Canonical Default)* | `liquid-glass` (floating chrome) + solid content | Apple Pure Neutral (`#FFFFFF`/`#F2F2F7` ↔ `#000000`/`#1C1C1E`) | System SF Pro (`-apple-system`) + SF Mono | Soft Concentric (`20–26px` chrome, `16px` containers) · Balanced | Native Apple apps, flagship cross-platform consumer/productivity apps |
| **B** | **Calm Craft Sanctuary** | `frosted-blur` (quiet translucent chrome) + warm solid reading surfaces | Warm Paper & Soft Charcoal (`#FAF8F5`/`#F2EFE9` ↔ `#141210`/`#1F1C19`) | System SF / Inter (UI) + New York / Newsreader Serif (prose) | Gentle Concentric (`16px` outer, `10px` inner) · Airy-Calm | Reading, writing, journaling, storytelling, calm focus & roleplay apps |
| **C** | **Precision Pro Studio** | `solid-elevated` (crisp hairline chrome, optional subtle blur on popovers) | Cool Neutral Slate (`#FFFFFF`/`#F4F5F7` ↔ `#0F1115`/`#181B22`) | System SF / Geist / Inter + JetBrains/SF Mono (`tabular-nums`) | Crisp Concentric (`12px` outer, `8px` inner) · Compact-Pro Desktop (`44px` preserved on mobile!) | Developer tools, audio/video/data workstations, financial & CAD tools |
| **D** | **Vibrant Consumer Utility** | `liquid-glass` or `frosted-blur` monochrome chrome + vivid content photography | Pure Crisp Light/Dark (`#FFFFFF` ↔ `#0A0A0C`) + 1 high-energy brand accent | System SF Rounded (display accents) + SF Pro (UI) | Pill + Soft Concentric (`24px` cards, `999px` pill CTAs) · Balanced | Social, media, fitness, habit, consumer mobile-first apps |
| **E** | **Apple.com Editorial Flagship** *(Landing / Marketing)* | Frosted `44px` global nav + `52px` sticky local ribbon + full-bleed Light/Dark story bands | `#FFFFFF` ↔ `#F5F5F7` + `#000000` ↔ `#161617` alternating bands | Monumental Display (`96→48px`, `600`, tight optical tracking) + `17px` body | `28px` bento cards (`22px` mobile), `980px` pill CTAs · Generous (`100–180px` bands) | Product marketing sites, launch pages, developer portals |

---

### 3.4 Constructive Layer 1 Pushback Playbook ("Yes, And — HIG-Compliant")

When a user requests (or a brownfield repo defends) an aesthetic choice that violates a **Layer 1 Invariant**, use these exact evidence-backed alternatives:

| User Request / Legacy Pattern | Layer 1 Invariant Violated | Constructive HIG-Compliant Alternative (Same Feel, Zero Violation) |
| :--- | :--- | :--- |
| *"Use Ultralight / Thin (200) fonts for an elegant minimal look."* | Weight floor (`Regular 400–Bold 700` required at small sizes; thin strokes shimmer and fail legibility). | Keep `Regular (400)` for body/UI, use `secondaryLabel` (still `≥ 4.5:1`), open line-height (`1.5–1.6`), and reserve `Light (300)` strictly for monumental `≥ 48px` editorial hero numerals if desired. |
| *"Put glassmorphism / blur on every card in the feed."* | Strict functional-chrome vs. content-layer separation; never stack glass-on-glass or put chrome blur on repeating content cards. | Apply `liquid-glass` or `frosted-blur` to floating navigation bars, toolbars, popovers, and sheets; give content cards clean translucent fill tiers (`secondarySystemBackground` / `tertiarySystemFill`) with crisp hairline borders so the chrome shines *above* the content. |
| *"Make mobile buttons 32px so it looks sleek and compact like desktop."* | Coarse touch hit target floor (`44×44 pt/px` default, `28pt` absolute edge floor with `24pt` clearance). | Keep the **visual icon/glyph** sleek at `18–20px` (or visual pill `32px` tall), while expanding the **invisible hit target** via padding/pseudo-element to `≥ 44×44px` with `≥ 8–12px` spacing between neighbors. |
| *"Use super subtle low-contrast gray text on dark gray (`#555` on `#222`) for a moody vibe."* | WCAG AA contrast floor (`≥ 4.5:1` normal text, `≥ 3.0:1` large/bold) + 4-tier label hierarchy. | Preserve the moody atmosphere by lowering **canvas luminance** (`#111113` base, `#1C1C1F` elevated) so muted secondary text at `#98989F` still feels quiet and atmospheric while clearing `≥ 5.5:1` contrast effortlessly. |
| *"Just shrink the desktop sidebar layout down to mobile so both look identical."* | Adaptive Form Factor invariant (Mobile→iOS, Tablet→iPadOS, Desktop→macOS; no desktop clones on mobile). | Keep **100% identical Brand DNA** (colors, typography, surface material, icons, tone) while morphing layout ergonomics: collapsible leading sidebar on Desktop → bottom floating tab bar (`≤ 5` tabs) or clean slide-over/push navigation on Mobile. |
| *"Hide input labels and just use placeholder text to keep forms clean."* | Persistent label requirement (placeholders vanish on focus, breaking memory, error recovery & screen readers). | Use iOS-style grouped inset rows with subtle leading/top persistent labels (`13px` `secondaryLabel`), or floating persistent labels that remain visible while typing, keeping forms clean without losing context. |
| *"Put our brand logo in the top navigation bar on every screen + a branded splash screen."* | Branding restraint (never crowd nav bars with logos; Launch Screens must be blank structural skeletons matching first screen). | Express brand identity through your signature color accent, typography, neutral warmth, icon craft, and welcome/empty states—never by stealing navigation title space or adding slow splash ads. |
| *"Use pure `#000000` everywhere in Dark Mode including modals and popovers."* | Dark Mode Base vs. Elevated depth separation (stacked `#000` layers lose spatial hierarchy). | Keep the **Base** full-screen canvas at `#000000` (true OLED black), and shift **Elevated** surfaces (sheets, popovers, split-view modals) one subtle luminance step up (`#1C1C1E` + crisp `rgba(255,255,255,0.12)` hairline border). |

---

### 3.5 Multi-Surface Monorepo Pattern (Shared DNA + Surface Overrides)

When a repository contains **both** an interactive application and a marketing/landing site (or native targets), `design-profile.md` stores one canonical Brand DNA block plus explicit per-surface overrides so neither surface corrupts the other:

```yaml
---
schema_version: "1.0"
status: locked # draft | locked
last_audited: "2026-12-29"
brand_archetype: calm-craft-sanctuary
surfaces:
  app:
    paths: ["apps/web", "apps/desktop", "apps/mobile", "packages/ui"]
    mode: app-mode # Layer 1 Web Mode B (Mobile->iOS, Tablet->iPadOS, Desktop->macOS)
    targets: [web, macos-electron, windows-electron, ios-capacitor, android-capacitor]
    surface_strategy: frosted-blur # liquid-glass | frosted-blur | solid-elevated
    density: airy-calm
    body_type_desktop: "14px chrome / 17px reading prose"
    body_type_mobile: "17px"
  site:
    paths: ["apps/site"]
    mode: landing-mode # Layer 1 Web Mode A (Apple.com Editorial)
    targets: [web]
    surface_strategy: frosted-blur # 44px global nav + 52px sticky local ribbon
    density: editorial-generous
    display_scale: "72px -> 48px -> 32px -> 21px lead-in -> 17px body"
    bento_card_radius: "28px desktop / 22px mobile"
tracked_token_files:
  - packages/ui/src/styles/tokens.css
  - apps/site/src/styles/tokens.css
---
```

**Enforcement Rule:** When the agent edits files under `apps/site/`, it loads `references/10-web-editorial-landing.md` and applies the `surfaces.site` block while inheriting shared Brand DNA colors, fonts, and copy voice. When editing `apps/web/` or `packages/ui/`, it loads `references/11-web-app-responsive-hig.md` and applies `surfaces.app`. Cross-contamination (e.g., `28px` marketing bento cards inside an app inspector, or `13px` dense desktop table text inside a landing hero) is flagged automatically as a `P1` audit failure.

---

### 3.6 Pre-Write Guardrail Validation Gate

Before writing `design-profile.md` (in State B, State C, or State D), the agent **must** verify every gate below. If any gate fails, resolve it with the user before writing:

| # | Guardrail Gate | Exact Pass Criterion |
| :- | :--- | :--- |
| **G1** | **Contrast Math** | Declared Primary/Secondary text colors achieve **≥ 4.5:1** on declared Base & Elevated backgrounds in **both** Light and Dark modes (or explicitly scoped single-mode if justified), Large/Bold text **≥ 3.0:1**, and Increased Contrast overrides are specified. |
| **G2** | **Layer Separation** | `surface_strategy` (`liquid-glass` \| `frosted-blur` \| `solid-elevated`) applies translucency **strictly to functional chrome** (nav bars, toolbars, sidebars, popovers, sheets), never to repeating content cards, with zero glass-on-glass nesting. |
| **G3** | **Accessibility Fallbacks** | Explicit fallback tokens declared for `prefers-reduced-transparency: reduce` (opaque surface + crisp border), `prefers-contrast: more`, and `prefers-reduced-motion: reduce` (cross-fade/instant). |
| **G4** | **Dark Mode Depth** | Dark Mode Base canvas and Dark Mode Elevated surface (sheets/popovers/modals) differ by at least one perceptible luminance step (not identical hex values). |
| **G5** | **Typography Floors** | No `100–300` weights assigned to body, caption, or control text; mobile body `≥ 15–17px`; mobile web `<input>` `≥ 16px`; desktop minimum `≥ 10–11px`; `tabular-nums` enabled for numeric data. |
| **G6** | **Concentric Geometry** | Outer radius, container padding, and inner control radius obey $R_{\text{inner}} = \max(R_{\min},\; R_{\text{outer}} - d_{\text{inset}})$. |
| **G7** | **Hit Target Floor** | Touch/coarse targets `≥ 44×44 pt/px`; fine desktop pointer targets `≥ 28×28 pt/px` (with invisible touch expansion if touch-display hybrid). |
| **G8** | **Completeness & Lock** | Zero `<TBD>` / `TODO` placeholders; every workspace UI surface mapped in `surfaces:`; `tracked_token_files` populated; user explicitly approved the final summary before setting `status: locked`. |

---
