---
schema_version: "1.0"
status: draft # draft | locked (set to locked ONLY after passing Pre-Lock Validation V-01..V-18)
last_audited: "YYYY-MM-DD"
product_name: "<Product Name>"
archetype: "<calm-editorial-reading | warm-personal-lifestyle | crisp-productivity | dense-pro-tool | glanceable-telemetry | media-first-dark | marketing-editorial | hybrid:custom>"
surfaces:
  # Map every UI surface in this repository. Remove unused entries or add additional surfaces.
  app:
    paths: ["src/"] # e.g., ["apps/web", "apps/desktop", "apps/mobile", "packages/ui"]
    mode: app-mode # app-mode | landing-mode | native-apple | docs-mode
    targets: [web-responsive] # web-responsive | ios-native | ios-capacitor | android-capacitor | ipados | macos-native | macos-electron | macos-tauri | windows-electron | windows-tauri | visionos | watchos | tvos
    surface_strategy: frosted-blur # liquid-glass | frosted-blur | translucent-tinted | solid-elevated | paper-flat
    density: balanced-hig # airy-calm | balanced-hig | compact-pro
  # site:
  #   paths: ["apps/site"]
  #   mode: landing-mode
  #   targets: [web-responsive]
  #   surface_strategy: frosted-blur
  #   density: editorial-generous
tracked_token_files:
  - "<path/to/tokens.css>" # Real source-of-truth token file(s) in this repo (or [TO-CREATE] for greenfield)
---

# Design Profile — `<Product Name>`

> **Layer 2 Project Profile for the `concentric` Design System Skill.**
>
> This file configures **what makes `<Product Name>` visually and emotionally distinct** (materiality, neutral temperature, brand colors, typography pairing, shape temperament, density, iconography, motion, voice, and shell bindings) while **Layer 1 (`concentric` Core)** preserves Apple-HIG structural ergonomics, navigation/modality grammar, concentric geometry, and accessibility invariants.
>
> *Every placeholder `<...>` MUST be resolved before setting `status: locked`.*

---

## Section A: Product Archetype, Emotional Atmosphere & Platform Matrix

- **One-Line Purpose:** `<What human job does this product exist to do?>`
- **Surface Scope:** `<app | marketing-landing | both>`
- **Atmosphere Axes (3–5 concrete adjectives):** `<e.g., calm, warm, literary, tactile, unhurried>`
- **Explicit Anti-Archetypes (What this product must NEVER feel like):**
  - `<e.g., Not a SaaS analytics dashboard or metric-card grid>`
  - `<e.g., Not a noisy neon gaming overlay>`
- **Reference Benchmarks (2–3 real products + *specifically what to borrow*):**
  - `<e.g., Apple Books — centered prose measure and unobtrusive reading controls>`
  - `<e.g., Things 3 — disciplined single-sheet modality and crisp restraint>`
- **Non-Negotiable Product Rules:**
  - `<e.g., Local-first: zero login banners or cloud nag bars>`
  - `<e.g., Primary content occupies >= 75% of desktop viewport when inspector is collapsed>`

---

## Section B: Surface, Material & Depth Philosophy

> **Layer 1 Invariant:** Chrome-grade translucency (`liquid-glass`, `frosted-blur`, `translucent-tinted`) belongs **strictly to the Functional Layer** (navigation bars, tab bars, sidebars, toolbars, popovers, sheets). **Never** apply it to repeating content cards and **never** stack glass-on-glass.

- **Primary Chrome Material:** `<liquid-glass | frosted-blur | translucent-tinted | solid-elevated | paper-flat>`
- **Chrome Material Variant:** `<regular | clear-over-media>` *(if `clear-over-media`, a `>= 35%` dark dimming scrim over bright media is mandatory)*
- **Blur & Opacity Calibration** *(if translucent)*:
  - `blur_px`: `<e.g., 20px–24px>`
  - `saturate_pct`: `<e.g., 160%–180%>`
  - `small_chrome_opacity` (floating pills/controls): `<e.g., 0.72–0.80>`
  - `large_chrome_opacity` (sidebars/expanded sheets — MUST be more opaque than small chrome): `<e.g., 0.86–0.92>`
- **Content-Layer Surface Model:** `<matte-solid | tonal-grouped | standard-vibrancy-material | paper-warm-flat>` *(never `liquid-glass`)*
- **Separation Strategy (Pick 1 primary + optional subtle secondary):**
  - **Primary:** `<tonal-surface-shift | hairline-border | soft-ambient-shadow | whitespace-only>`
  - **Secondary:** `<none | hairline-border | whitespace-only>`
- **Light Mode Canvas Tint:** `<#FFFFFF pure-white | #FAF8F5 warm-linen | #F7F1E5 warm-sepia | #F9FAFC cool-alabaster | custom hex>`
- **Dark Mode Depth Strategy** *(Base and Elevated MUST differ perceptibly, `ΔL* >= 4`)*:
  - **Strategy:** `<oled-black-base | elevated-charcoal | cool-obsidian-lch | warm-espresso>`
  - **Base Canvas → Elevated Modal/Sheet → Raised Control:** `<e.g., #141312 -> #1E1C1A -> #292623>`
- **Appearance Mode Policy:** `<system-auto | system-auto-plus-canvas-paper-theme | dark-only-justified>`
  - *Justification (if not `system-auto`):* `<Why? Note: 4-variant colors remain mandatory even in dark-only apps.>`
- **Scroll Edge Effect:** `<automatic | soft | hard | hidden>`
- **Sidebar Background Extension (`backgroundExtensionEffect`):** `<enabled-for-hero-media | disabled>`
- **Mandatory Reduce Transparency & High-Contrast Opaque Fallbacks:**
  - Light opaque chrome surface + border: `<#F4F1EC>` / `<#D8D2C8>`
  - Dark opaque chrome surface + border: `<#1E1C1A>` / `<#3A3631>`

---

## Section C: Color Architecture & Neutral Temperature

> **Layer 1 Invariant:** Every custom accent/semantic color MUST supply **all 4 variants** (Light, Dark, Increased Contrast Light, Increased Contrast Dark) and clear **WCAG AA (`>= 4.5:1` normal text, `>= 3.0:1` large/bold; `7:1` target for custom small pairs)**. Never rely on color alone without shape/label cues.

- **Neutral Gray Temperature:** `<neutral-apple | cool-slate | warm-stone | warm-sepia>` *(keep structural neutral chroma low, `OKLCH C <= 0.025`)*
- **Color Placement Discipline:** `<content-layer-first | sparse-primary-cta-only | monochrome-chrome-status-only>`
  - *Invariant:* Max **1** prominent tinted CTA per toolbar (**1–2** per view); never reuse interactive accent color on static non-interactive text.
- **Wide Gamut Policy:** `<srgb-default | display-p3-with-srgb-fallback>`

### Brand Accent & Semantic Overrides (4-Variant Contract)

| Role | Name | Default Light (fg) | Default Dark (fg) | Increased Contrast Light (fg) | Increased Contrast Dark (fg) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Brand Accent** | `<Name>` | `<#HEX>` (`<#FG>`) | `<#HEX>` (`<#FG>`) | `<#HEX>` (`<#FG>`) | `<#HEX>` (`<#FG>`) |
| **Secondary / Category** | `<Name or inherit-apple-12>` | `<#HEX>` | `<#HEX>` | `<#HEX>` | `<#HEX>` |
| **Success** | `<inherit-apple or custom>` | `#34C759` | `#30D158` | `#008932` | `#4AD968` |
| **Warning** | `<inherit-apple or custom>` | `#FF8D28` | `#FF9230` | `#C55300` | `#FFA056` |
| **Destructive / Error** | `<inherit-apple or custom>` | `#FF383C` | `#FF4245` | `#E9152D` | `#FF6165` |

### Semantic Surface & Label Token Map

| Semantic Token | Light Mode | Dark Mode (Base) | Dark Mode (Elevated) |
| :--- | :--- | :--- | :--- |
| `--bg-primary` (`systemBackground`) | `<#HEX>` | `<#HEX>` | `<#HEX>` |
| `--bg-secondary` (`secondarySystemBackground`) | `<#HEX>` | `<#HEX>` | `<#HEX>` |
| `--bg-tertiary` (`tertiarySystemBackground`) | `<#HEX>` | `<#HEX>` | `<#HEX>` |
| `--bg-grouped-primary` | `<#HEX>` | `<#HEX>` | `<#HEX>` |
| `--bg-grouped-secondary` | `<#HEX>` | `<#HEX>` | `<#HEX>` |
| `--label-primary` (`label`) | `<#HEX>` | `<#HEX>` | *(inherit)* |
| `--label-secondary` (`secondaryLabel`) | `<#HEX>` | `<#HEX>` | *(inherit)* |
| `--label-tertiary` (`tertiaryLabel`) | `<#HEX>` | `<#HEX>` | *(inherit)* |
| `--label-quaternary` (`quaternaryLabel`) | `<#HEX>` | `<#HEX>` | *(inherit)* |
| `--fill-primary` → `--fill-quaternary` | `<rgba(...)>` | `<rgba(...)>` | *(inherit)* |
| `--separator` / `--separator-opaque` | `<rgba(...)>` / `<#HEX>` | `<rgba(...)>` / `<#HEX>` | `<rgba(...)>` / `<#HEX>` |

---

## Section D: Typography Personality & Reading Ergonomics

> **Layer 1 Invariant:** Weight floor **`>= 400` Regular** on body & small UI (never `Ultralight`/`Thin`/`Light`); platform size floors (`11` iOS, `10` macOS, **`>= 16px` mobile web inputs**); `>= 200%` Dynamic Type / zoom reflow; never tight leading on `>= 3` lines; `tabular-nums` on all counters, timers, dates, prices & tables.

- **4-Role Font Stacks** *(prefer `<= 2` non-monospace families total)*:
  - **UI Chrome:** `<e.g., -apple-system, BlinkMacSystemFont, "SF Pro Text", system-ui, sans-serif>`
  - **Content / Long-Form Prose:** `<e.g., "Newsreader", "New York", Georgia, serif | inherit-ui-chrome>`
  - **Display / Editorial Headings:** `<e.g., -apple-system, BlinkMacSystemFont, "SF Pro Display", sans-serif>`
  - **Monospace / Data / Code:** `<e.g., ui-monospace, "SF Mono", "JetBrains Mono", monospace>`
- **Weight Policy:**
  - Body: `<400>` · Headings: `<600 Semibold>` · Inline Emphasis: `<600>` · Hard Floor: `400`
- **Optical Tracking Strategy:** `<apple-sf-optical-table | custom-font-tracking-curve>`
  - *Custom curve (if non-SF):* `<e.g., Body 0em, Subhead -0.01em, Display >=48px -0.02em>`
- **Reading Measure (`readableContentGuide`):**
  - `prose_max_width`: `<e.g., 64ch (range 55ch–72ch)>`
  - Inline padding: `<e.g., 20px mobile / 40px desktop>`
- **Prose Rhythm:**
  - Line height: `<e.g., 1.65 literary | 1.47 editorial | 1.38 compact UI>`
  - Paragraph spacing: `<e.g., 0.9em>` · First-line indent: `<0 | 1.5em>`
- **Numeral Style:** UI & data = `tabular-nums` *(invariant)* · Running prose = `<proportional-nums | oldstyle-nums | tabular-nums>`
- **Custom Font Accessibility Parity** *(required if non-system)*:
  - Dynamic Type / Zoom scaling: `<e.g., rem-fluid-200pct | UIFontMetrics | @ScaledMetric>`
  - Bold Text adaptation: `<e.g., +100 weight bump under bold-text preference>`
- **Editorial Lead-In Pattern** *(muted paragraph with high-contrast bold lead-in phrases)*: `<enabled | disabled>`

---

## Section E: Shape Language, Concentric Geometry & Density Bias

> **Layer 1 Invariant:** Nested rounded shapes MUST obey **$R_{\text{inner}} = \max(R_{\min},\; R_{\text{outer}} - d_{\text{inset}})$**. Hit targets MUST clear **`>= 44×44` coarse touch** (`28` absolute secondary min) and **`>= 28×28` fine pointer** (`20` min), with **`~12` bezeled / `~24` borderless** control spacing.

- **Corner Temperament:** `<capsule-soft | apple-squircle | crisp-technical | editorial-subtle>`
- **Concentric Formula Parameters:**
  - `R_sheet`: `<e.g., 24px–32px>`
  - `R_popover`: `<e.g., 18px–24px>`
  - `R_card`: `<e.g., 16px–20px>`
  - `R_control`: `<e.g., 8px–12px>` *(or `999px` capsule pills)*
  - `R_min`: `<e.g., 6px–8px>` *(must be `>= 4px`)*
  - `default_container_inset`: `<e.g., 8px–12px>`
- **Density Bias:** `<airy-calm | balanced-hig | compact-pro>`
  - Mobile row height (`>= 44px`): `<e.g., 48px>` · Desktop row height (`>= 28px`): `<e.g., 32px–36px>`
- **Container Max-Widths:**
  - Sidebar: `<240px–280px>` · Inspector: `<260px–340px>` · App Content: `<920px–1200px>` · Landing Editorial: `<980px>` / Wide: `<1260px>`
- **Default List & Collection Style:**
  - Mobile: `<insetGrouped | plain | borderless-editorial>`
  - Desktop: `<sidebar + borderless-editorial | compact-table | plain>`

---

## Section F: Iconography, Imagery & Visual Craft

- **Icon Library:** `<sf-symbols | lucide | phosphor | heroicons | custom-svg-set>` *(never use SF Symbols in brand logos or app icons)*
- **Stroke & Geometry:** Stroke width `<1.5px | 1.75px | 2px>` · Linecap/join `<round | square>` · Optical scale `<small | medium | large>`
- **Selection Convention:** `<filled-selected-outlined-unselected | weight-bump-plus-accent | accent-tint-only>`
- **Rendering Mode:** `<monochrome | hierarchical | palette | multicolor-semantic-only>`
- **Imagery & Avatar Framing:**
  - Avatar shape: `<circle | squircle-concentric>` · Media aspect ratios: `<16:9, 4:3, 1:1>` · Media corners: `<concentric | 0px-editorial-bleed>`
- **Scrims & Dark Mode Imagery:**
  - Bright-media clear-glass dimming floor: `rgba(0, 0, 0, 0.35)` *(invariant)*
  - Dark Mode white-image softening: `<e.g., brightness(0.92) or dedicated dark assets>`
- **Empty State & Illustration Style:** `<minimal-sf-symbol-only | subtle-editorial-line-art | warm-duotone-spot | text-only-calm>` *(decorative art always hidden from screen readers)*

---

## Section G: Motion, Tactility & Sensory Feedback

> **Layer 1 Invariant:** All UI motion MUST be interruptible and gesture-faithful; strictly honor Apple's **5 Reduce Motion rules** (zero bounce, 1:1 gesture tracking, no z-depth animation, cross-fade replaces spatial travel, no blur animation, pause auto-playing media/carousels).

- **Motion Temperament:** `<calm-fluid | snappy-crisp | expressive-spring | minimal-instant>`
- **Primary Curve / Spring Preset:** `<e.g., SwiftUI .smooth(0.32) | CSS cubic-bezier(0.28, 0.11, 0.32, 1)>`
- **Duration Scale (ms):** `instant: <90>` · `fast: <160>` · `standard: <280>` · `deliberate: <420>`
- **Transition Styles:**
  - Page / Route: `<ios-push-slide | subtle-crossfade | zoom-hero>`
  - Sheet / Modal: `<spring-detent-rise | fast-fade-scale>`
  - Glass / Chrome Morph: `<matchedGeometry | materialize | opacity-fade>`
- **Haptics Policy:** `<none | restrained | rich>` *(map strictly to semantic system patterns; always user-mutable)*
- **Audio / SFX Policy:** `<none | subtle-ui-chimes | ambient-soundscape | explicit-event-tags>` *(always respect silent mode + global mute)*

---

## Section H: Voice, Microcopy & AI Presence

> **Layer 1 Invariant:** Titles `< 15` chars; Title-style section headers (**never forced ALL CAPS**); specific action verbs (never `"OK"`/`"Yes"`/`"Click here"`); blameless inline errors; avoid ambiguous `"we"`; inclusive, device-accurate verbs (`tap` vs. `click`).

- **Voice Attributes (3–4 traits):** `<e.g., quiet, respectful, direct, warm>`
- **Capitalization Policy:** `<hig-standard | sentence-case-relaxed-for-headlines>`
- **Possessive Pronoun Stance:** `<omit-by-default | consistent-your | consistent-my>`
- **Error & Empty-State Example Templates:**
  - Empty state: `"<Short calm state>"` + Primary verb CTA `"<Create ...>"`
  - Error state: `"<Specific blameless reason + next recovery action>"`
- **Canonical Domain Terminology Glossary:**

| Preferred Term | Avoid / Legacy Term |
| :--- | :--- |
| `<Preferred>` | `<Avoid>` |

- **Generative AI Presence** *(set `ai_role: none` if product has no AI)*:
  - `ai_role`: `<none | complementary-assist | core-collaborator>`
  - Disclosure treatment *(zero anthropomorphic deception)*: `<e.g., Clear AI indicator; never pretends to be human>`
  - Contextual streaming progress phrases *(never generic `"Processing..."`)*: `<["Drafting reply…", "Checking details…"]>`
  - Adjacent user controls: `<Stop, Edit, Retry/Regenerate, Undo/Revert>`
  - Privacy / Local vs. Server disclosure: `<Where data runs + confirmation before irreversible actions>`

---

## Section I: Platform-Specific Overrides & Shell Integration

- **Mobile Touch (`Compact` → iOS Feel — Web / iOS / Android):**
  - Primary bottom chrome: `<floating-tab-bar | floating-composer-dock | single-screen-canvas>` (`<= 5` tabs)
  - Minimize tab bar on scroll: `<true | false>` · Dedicated Search tab: `<true | false>`
  - Default sheet detents: `<medium + large | large>`
  - Android / Capacitor Back Stack Priority: `<e.g., alert -> sheet -> inspector -> drawer -> route-back -> exit>`
- **Tablet Hybrid (`Regular` Touch → iPadOS Feel):**
  - Navigation: `<sidebar-adaptable-top-tabs | 2-col-split-view | 3-col-split-view>`
  - Leading window-controls toolbar clearance: `enabled` · Apple Pencil / Scribble: `<supported | N/A>`
- **Desktop Pointer + Keyboard (`Regular` Fine → macOS Feel — Web / Electron / Tauri):**
  - Navigation: `<collapsible-leading-sidebar + top-toolbar>` · Inspector default: `<collapsed | open>`
  - Window titlebar: `<hiddenInset-78px-macos / 138px-win | standard-os-chrome>`
  - Sidebar vibrancy & inactive-window dimming: `<enabled | disabled>`
  - Command Palette / Shortcuts: `<⌘K / Ctrl+K>` · Native Menu Bar custom menus: `<none | list>`
- **Web / Safari 26 & PWA:**
  - Viewport: `viewport-fit=cover`, `100dvh`, `env(safe-area-inset-*)`, floating inset chrome clearance (`>= 8px` off viewport edge), `visualViewport` keyboard offset.
- **Editorial / Marketing Landing Page** *(if `surface_scope` includes landing, else `N/A`)*:
  - Story band alternation: `<light-first | pro-dark-first>` · Sticky local product ribbon: `<enabled | disabled>` · Footer columns: `<3–5 collapsing to mobile accordion>` · Max CTAs per section: `<= 2` (Primary Pill + Secondary Outline/Chevron).

---

## Section J: Technical Token Binding (Codebase Bridge)

- **Canonical Token Format:** `<css-custom-properties | tailwind-v4-theme | w3c-dtcg-json | swiftui-asset-catalog | style-dictionary>`
- **Token Aliasing Rule:** `strict-downward-only` *(Components → Semantic → Primitive; zero raw hex/radius literals in component files)*
- **Source-of-Truth Token Paths:**
  - Primitives: `<path/to/primitives.css>`
  - Semantics (Light / Dark / Elevated / High Contrast): `<path/to/semantic.css>`
  - Native Asset Catalog (if any): `<path/to/Assets.xcassets or N/A>`
- **Shared UI Primitives Paths:** `<e.g., packages/ui/src/components/>`
- **Runtime Accessibility & State Hooks:**
  - Dark Mode: `<@media (prefers-color-scheme: dark) / [data-theme="dark"]>`
  - Elevated Surface: `<[data-surface-level="elevated"]>`
  - Reduce Transparency: `<@media (prefers-reduced-transparency: reduce), [data-reduced-transparency="true"]>`
  - Increase Contrast: `<@media (prefers-contrast: more), [data-contrast="more"]>`
  - Inactive Desktop Window: `<[data-window-active="false"]>`
- **Verification Commands:** `<e.g., pnpm verify; pnpm dev (check 390x844, 820x1180, 1440x900 Light/Dark)>`

---

## Pre-Lock Validation Record (`V-01`–`V-18` Hard Blockers)

Check all applicable gates before flipping frontmatter `status: draft` → `status: locked` (full rule specs in `references/12-design-profile-architecture.md` §6):

- [ ] **V-01 / V-02 / V-03:** All Light, Dark, HC Light & HC Dark variants defined; WCAG AA `>= 4.5:1` / `>= 3.0:1` verified; Dark + Increase Contrast strictly increases contrast.
- [ ] **V-04 / V-05 / V-06:** Weight floor `>= 400`; platform font floors + `>= 16px` mobile inputs; hit target floors (`44×44` touch / `28×28` pointer).
- [ ] **V-07 / V-08 / V-09 / V-10:** Zero glass in content layer; `>= 35%` dark scrim on `clear` glass over bright media; opaque Reduce Transparency + Forced Colors + Reduce Motion fallbacks bound.
- [ ] **V-11 / V-12 / V-13 / V-14:** Prominence/chrome caps preserved; concentric radius chain valid (`R_sheet >= R_card >= R_control >= R_min >= 4`); Dark Base→Elevated luminance step verified; zero color-only status states.
- [ ] **V-15 / V-16 / V-17 / V-18:** Custom font Dynamic Type & Bold Text parity; GenAI transparency/control rules (if applicable); HIG copy/alert hygiene; Section J file paths verified against workspace.
