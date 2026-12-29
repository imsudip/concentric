# Concentric

**A unified, two-layer AI Design System & UI Audit skill inspired by Apple's Human Interface Guidelines (2025–2026 Liquid Glass generation) and Apple.com editorial web craft.**

Concentric gives AI coding agents an exhaustive, enforceable design grammar across **native Apple platforms** (iOS, iPadOS, macOS, visionOS, watchOS, tvOS, iPhone Duo), **responsive cross-platform web & hybrid apps** (Web, Capacitor iOS/Android, Electron/Tauri macOS/Windows), and **editorial marketing landing pages**—while keeping every product's own visual character cleanly configurable through a per-project `design-profile.md`.

---

## Why "Concentric"?

Apple's unified design language aligns software radii concentrically with hardware curves—and Concentric applies the exact same two-ring architecture to design systems:

```mermaid
flowchart LR
    CORE["Inner Ring (Layer 1 — Invariant Core)<br/>HIG ergonomics, placement, proportions,<br/>modality, accessibility & anti-patterns"] --> RENDER["Cohesive Platform-Native UI"]
    RING["Outer Ring (Layer 2 — Project Profile)<br/>Surface material, neutral temperature, colors,<br/>4-role typography, density, icons, motion & voice"] --> RENDER
    RENDER --> M["Mobile Touch → iOS Feel"]
    RENDER --> T["Tablet Hybrid → iPadOS Feel"]
    RENDER --> D["Desktop Pointer+Kbd → macOS Feel"]
    RENDER --> W["Editorial Web → Apple.com Feel"]
```

- **Inner Ring (Layer 1 — Invariant Core):** Placement, hierarchy, hit targets (`44×44` touch / `28×28` pointer), concentric radius math ($R_{\text{inner}} = \max(R_{\min}, R_{\text{outer}} - d)$), prominence limits (`<= 1` prominent toolbar CTA, `<= 5` mobile tabs, `<= 2` sidebar levels), sheet/popover/alert decision trees, WCAG contrast floors (`4.5:1` / `3:1`), `>= 200%` text scaling, RTL mirroring, and strict anti-patterns.
- **Outer Ring (Layer 2 — Project Design Profile):** A single per-project `design-profile.md` (10 structured sections `A`–`J`) that configures surface materiality (`liquid-glass`, `frosted-blur`, `translucent-tinted`, `solid-elevated`, or `paper-flat`), OKLCH neutral temperature, brand colors, 4-role font pairing, corner temperament, density bias, iconography, motion/haptics/SFX, voice/AI presence, shell hooks, and codebase token bindings—**validated against 24 automated HIG guardrails (`V-01`–`V-18`, `W-01`–`W-06`)**.

One core skill can therefore power a warm frosted-blur literary app, a Liquid Glass productivity suite, a dense dark pro-tool, and an Apple.com-style product landing page—each with unmistakable character, and all sharing Apple-grade craft.

---

## How It Works on First Run

When you invoke `concentric` in any repository, it follows a deterministic 4-state lifecycle:

1. **Profile Lookup:** Checks `<pkg>/.agents/design-profile.md` → `<repo>/.agents/design-profile.md` → `docs/design-profile.md` → `.design-profile.md` → `design-profile.md`.
2. **Existing Project Without a Profile (`State B — Brownfield Bootstrap`):**
   - **Zero-Question-First Codebase Discovery Subagent:** Launches a read-only discovery subagent to scan your repo across 12 categories (stack, shells, colors, blur/glass/shadows, fonts, radii, navigation, modals, inputs, icons/motion, accessibility hooks, and product docs).
   - **6-Round Adaptive Interview:** Summarizes what's already clean in your codebase (skipping redundant questions), surfaces token/style contradictions, asks where to save `design-profile.md` (defaulting to `.agents/design-profile.md`), and pushes back constructively on any Layer 1 HIG hazard.
   - **Guardrail Validation & Lock:** Verifies all 18 hard blockers before locking `design-profile.md`.
   - **Immediate Dual-Layer Baseline Audit:** Runs static + multi-viewport (`390×844`, `820×1180`, `1440×900`) 8-state inspection against **both** Layer 1 HIG and Layer 2 Profile, outputting a 12-category Scorecard (`0–100`), exact `file:line` citations, and a 4-phase Remediation Roadmap.
3. **New / Empty Project (`State C — Greenfield Bootstrap`):** Skips heavy scanning, offers 5 HIG-compliant Archetype Presets, runs the 6-Round Interview, locks `design-profile.md`, and optionally scaffolds starter design tokens.
4. **Profile Exists (`State A — Ready` / `State D — Drift Detected`):** Runs a fast drift spot-check; when synced, selectively loads **only the 1–3 reference manuals needed for your current task** and finishes with an 8-point Pre-Delivery Self-Audit Gate.

---

## Repository Structure (Progressive Disclosure)

`SKILL.md` stays compact (~170 lines) so day-to-day calls never bloat your context window, while **14 lossless reference manuals (~9,700 lines, 268 specification tables)** sit in `references/` for on-demand lookup:

```text
concentric/
├── SKILL.md                                    # Core orchestrator, 4-state router, invariants, decision trees & self-audit gate
├── templates/
│   └── design-profile.template.md              # 10-section (A–J) Layer 2 project profile template + V-01..V-18 validation checklist
└── references/
    ├── 01-principles-and-platforms.md          # 8 Design Principles (Jun 2026), 7 platforms, macOS Touch (Oct 2026), iPhone Duo
    ├── 02-typography-writing-rtl.md            # All 33 verbatim Apple typography & tracking tables (738 rows), Writing, RTL, Inclusion
    ├── 03-layout-spacing-geometry.md           # Size classes, safe areas, hit targets, concentricity math, device dims, 8 tvOS grids
    ├── 04-color-darkmode-materials.md          # All 12 unified RGB/Hex colors × 4, 6 grays, 35 macOS NSColors, Liquid Glass & blurs
    ├── 05-icons-symbols-media.md               # SF Symbols 7, 9 Standard Icons tables, App Icons, P3/Spatial Images, Charts
    ├── 06-navigation-chrome-menus.md           # Tab bars, sidebars, toolbars, search, menu bar, all 5 menu types, buttons, ornaments
    ├── 07-lists-sheets-modality.md             # Lists/tables, sheets (Mar 2026 rules), popovers, alerts, panels, loading, onboarding
    ├── 08-inputs-controls-gestures.md          # Toggles matrix, forms, sliders, pickers, shortcuts, gestures, 32 macOS pointers
    ├── 09-motion-a11y-genai-system.md          # Motion/springs, 9 haptic patterns, WCAG/VoiceOver, GenAI UX (Jun 2026), Widgets
    ├── 10-web-editorial-landing.md             # Live-verified Apple.com / SiteKit CSS editorial landing page specification
    ├── 11-web-app-responsive-hig.md            # Mobile→iOS / Tablet→iPadOS / Desktop→macOS web app + Safari 26 / Capacitor / Electron
    ├── 12-design-profile-architecture.md       # 8 case studies, 37-dim boundary matrix, 4 preset fills, 24 pre-lock validation rules
    ├── 13-discovery-and-interview-playbook.md  # Read-only Visual Discovery Subagent prompt + 6-round adaptive interview + pushback
    └── 14-dual-layer-audit-rubric.md           # 12-category Dual-Layer Audit rubric, 0–100 Scorecard, citations & remediation roadmap
```

---

## Installation

Concentric follows the open **Agent Skills** directory standard (`SKILL.md` + `references/` + `templates/`). Install globally or per-workspace depending on your agent harness:

### Antigravity (Global)
```bash
git clone https://github.com/imsudip/concentric.git ~/.gemini/config/skills/concentric
```

### Universal Agent Skills (`~/.agents/skills/`)
```bash
git clone https://github.com/imsudip/concentric.git ~/.agents/skills/concentric
```

### Project-Local (Shared With Your Team)
```bash
git clone https://github.com/imsudip/concentric.git .agents/skills/concentric
```

Or symlink a single local checkout into any skill directory:
```bash
ln -s /path/to/concentric ~/.gemini/config/skills/concentric
ln -s /path/to/concentric ~/.agents/skills/concentric
```

---

## Quick Start

Once installed, prompt your agent in any project:

- **First-time setup & baseline audit:** *"Use the `concentric` skill to set up our project design profile and audit our current UI."*
- **Build a new responsive flow:** *"Using `concentric`, design and build the settings screen so it feels like iOS on mobile, iPadOS on tablet, and macOS on desktop."*
- **Build a marketing/product page:** *"Using `concentric` in landing-mode, design our launch page."*
- **Audit a PR or screen:** *"Run a `concentric` dual-layer audit on `src/components/Navigation`."*

---

## Attribution & Disclaimer

This project is an independent open-source design system skill inspired by [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines) and public web design patterns. Reference research was cross-verified against Apple's public HIG documentation and the community Markdown mirror ([realmaitreal/Human-Interface-Guidelines](https://github.com/realmaitreal/Human-Interface-Guidelines)).

**Concentric is not affiliated with, endorsed by, or sponsored by Apple Inc.** Apple, iOS, iPadOS, macOS, visionOS, watchOS, tvOS, SF Pro, SF Symbols, and Liquid Glass are trademarks of Apple Inc.

---

## License

[MIT](./LICENSE)
