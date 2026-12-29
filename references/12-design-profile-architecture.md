# Report 12: Configurable Project Design Profile Architecture (`design-profile.template.md`)

> **Domain:** Layer 2 Project Design Profile Architecture — giving any product authentic, unmistakable character while maintaining 100% ergonomic, proportional, and behavioral cohesion with Apple’s Human Interface Guidelines (HIG 2025–2026 Liquid Glass generation).
>
> **Architecture Context:**
> - **Layer 1 (Universal Apple-HIG Core Skill):** Encodes structural invariants, platform ergonomics, accessibility floors, component anatomy, placement grammar, and anti-patterns synthesized from `01-principles-and-platforms.md` through `11-web-app-responsive-hig.md`.
> - **Layer 2 (Project Design Profile — `design-profile.md`):** A declarative, project-owned configuration instantiated from `design-profile.template.md` that binds brand character, material physics, neutral temperature, typographic voice, density bias, motion temperament, sensory feedback, microcopy, platform overrides, and real codebase token paths onto Layer 1 without ever violating HIG invariants.
>
> **Cross-Referenced Corpus:** `01-principles-and-platforms.md` (Principles & Platforms), `02-typography-writing-rtl.md` (Typography & Writing), `03-layout-spacing-geometry.md` (Layout, Spacing & Concentricity), `04-color-darkmode-materials.md` (Color, Dark Mode, Liquid Glass & Branding), `05-icons-symbols-media.md` (Icons, SF Symbols & Media), `06-navigation-chrome-menus.md` (Navigation & Chrome), `07-lists-sheets-modality.md` (Containers, Lists & Modality), `08-inputs-controls-gestures.md` (Inputs, Controls & Gestures), `09-motion-a11y-genai-system.md` (Motion, Haptics, A11y & GenAI), `10-web-editorial-landing.md` (Apple.com Web Landing), `11-web-app-responsive-hig.md` (Responsive Web & Hybrid Multi-Platform HIG).

---

## Table of Contents

1. [Theoretical Foundation: Why "Color + Font + Blur" Templates Fail](#1-theoretical-foundation-why-color--font--blur-templates-fail)
   - [1.1 W3C DTCG 3-Tier Token Architecture & Multi-Brand Invariants](#11-w3c-dtcg-3-tier-token-architecture--multi-brand-invariants)
   - [1.2 How Layer 1 (HIG Invariants) and Layer 2 (Character Profile) Compose](#12-how-layer-1-hig-invariants-and-layer-2-character-profile-compose)
2. [Case Study Analysis: How Iconic Apple-Ecosystem Apps Build Character Without Breaking HIG](#2-case-study-analysis-how-iconic-apple-ecosystem-apps-build-character-without-breaking-hig)
   - [2.1 Deep Archetype Comparison Matrix (8 Archetypes)](#21-deep-archetype-comparison-matrix-8-archetypes)
   - [2.2 Craft Lessons From Specific Reference Products](#22-craft-lessons-from-specific-reference-products)
3. [The Exact Invariant vs. Configurable Boundary Matrix (Layer 1 vs. Layer 2)](#3-the-exact-invariant-vs-configurable-boundary-matrix-layer-1-vs-layer-2)
4. [Complete Taxonomy of `design-profile.template.md` (Sections A–J)](#4-complete-taxonomy-of-design-profiletemplatemd-sections-aj)
   - [Section A: Product Archetype, Emotional Atmosphere & Platform Matrix](#section-a-product-archetype-emotional-atmosphere--platform-matrix)
   - [Section B: Surface, Material & Depth Philosophy](#section-b-surface-material--depth-philosophy)
   - [Section C: Color Architecture & Neutral Temperature](#section-c-color-architecture--neutral-temperature)
   - [Section D: Typography Personality & Reading Ergonomics](#section-d-typography-personality--reading-ergonomics)
   - [Section E: Shape Language, Geometry & Density Bias](#section-e-shape-language-geometry--density-bias)
   - [Section F: Iconography, Imagery & Visual Craft](#section-f-iconography-imagery--visual-craft)
   - [Section G: Motion, Tactility & Sensory Feedback](#section-g-motion-tactility--sensory-feedback)
   - [Section H: Voice, Microcopy & AI Presence](#section-h-voice-microcopy--ai-presence)
   - [Section I: Platform-Specific Overrides & Shell Integration](#section-i-platform-specific-overrides--shell-integration)
   - [Section J: Technical Token Binding (Codebase Bridge)](#section-j-technical-token-binding-codebase-bridge)
5. [Preset Archetype Profiles (4 Complete Reference Fills)](#5-preset-archetype-profiles-4-complete-reference-fills)
   - [Preset 1: Calm Frosted-Glass Literary / Roleplay App](#preset-1-calm-frosted-glass-literary--roleplay-app)
   - [Preset 2: Crisp Liquid-Glass Productivity Tool](#preset-2-crisp-liquid-glass-productivity-tool)
   - [Preset 3: Warm Editorial Marketing Landing Page](#preset-3-warm-editorial-marketing-landing-page)
   - [Preset 4: Dense Dark Pro-Tool / IDE](#preset-4-dense-dark-pro-tool--ide)
6. [Automated Profile Validation Rules (Pre-Lock Gate)](#6-automated-profile-validation-rules-pre-lock-gate)
   - [6.1 Hard Blockers (`FAIL` — Profile Cannot Lock)](#61-hard-blockers-fail--profile-cannot-lock)
   - [6.2 Craft Warnings (`WARN` — Requires Explicit Maintainer Rationale)](#62-craft-warnings-warn--requires-explicit-maintainer-rationale)
   - [6.3 Machine-Verifiable Validation Flow](#63-machine-verifiable-validation-flow)

---

## 1. Theoretical Foundation: Why "Color + Font + Blur" Templates Fail

Most naive design-system configuration templates expose only three or four knobs—primary hex color, display font, border radius, and "blur on/off." When an AI agent or engineering team builds from such a shallow config atop an Apple HIG skill, one of two failure modes occurs:

1. **The Generic Apple Clone Failure:** Every app looks like an indistinguishable default iOS Settings/Mail clone with a swapped accent color. It lacks emotional temperature, reading rhythm, tactile personality, or domain craft.
2. **The Broken-HIG Frankenstein Failure:** To force personality, the author overrides raw pixels everywhere—putting Liquid Glass inside static cards, lowering contrast to achieve a "warm aesthetic," dropping touch targets to `24px` for a "pro look," adding slow decorative bounces, or stuffing logos into navigation bars.

**Why iconic Apple-ecosystem apps feel radically different yet unmistakably native:**
Compare **Apple Books**, **Things 3**, **Linear**, **Flighty**, **Apple Journal**, and **Darkroom**. None of them break Apple HIG's structural laws (hit targets, Dynamic Type reflow, safe areas, contrast ratios, modality hygiene, accent restraint, functional-vs-content material separation). Instead, their personality emerges from **coordinated calibration across 10 orthogonal craft axes**: *atmosphere, surface/material physics, neutral gray temperature, typography & reading measure, corner & density temperament, iconography & media framing, motion/haptic/audio physics, voice & AI presence, platform shell tuning, and strict codebase token binding*.

### 1.1 W3C DTCG 3-Tier Token Architecture & Multi-Brand Invariants

Drawing directly from the **W3C Design Tokens Community Group (DTCG)** format (`$value`, `$type`) and **Nathan Curtis’s multi-brand design system taxonomy** (`{Namespace}.{Object}.{Base}.{Modifier}`), a resilient multi-product design system enforces four architectural invariants:

| Architectural Tier / Principle | Role in W3C DTCG & Multi-Brand Systems | How It Maps to Layer 1 + Layer 2 |
| :--- | :--- | :--- |
| **Tier 1: Primitive Tokens** *(Brand / Profile Territory)* | Raw, uncontextualized design values (`oklch(...)`, hex codes, font families, numeric radii, spring parameters, spacing units). Named by *what they are*, never *what they do*. | Authored and tuned inside **Layer 2 (`design-profile.md`)** (Sections B–G) and bound to real project files in Section J. |
| **Tier 2: Semantic Tokens** *(The Contract Boundary)* | Contextual intent aliases (`--bg-primary`, `--bg-grouped-secondary`, `--label-primary`, `--color-accent`, `--glass-functional-bg`). Mode switching (Light/Dark, Base/Elevated, High Contrast) occurs *strictly here*. | **Token names & semantic contracts are Invariant (Layer 1)** (`04-color-darkmode-materials.md` §1.7, `11-web-app-responsive-hig.md` §3.2); **which Primitive each Semantic token resolves to** is configured in **Layer 2** subject to contrast/legibility guardrails. |
| **Tier 3: Component Tokens** *(Scoped Overrides)* | Narrow overrides scoped to specific components (`--sheet-radius`, `--toolbar-prominent-bg`, `--prose-max-width`). | **Structural anatomy & placement are Invariant (Layer 1)** (`06-navigation-chrome-menus.md`, `07-lists-sheets-modality.md`, `08-inputs-controls-gestures.md`); **bounded stylistic modifiers** (e.g., list style default, corner temperament) are exposed in **Layer 2**. |
| **Downward-Only Aliasing Invariant** | Components reference Semantic tokens; Semantic tokens reference Primitives. Components **never** hardcode raw primitives. | Enforced by Section J + Validation Rule `V-19`: guarantees Dark Mode, Base/Elevated separation, Increase Contrast, and Reduce Transparency never silently break. |
| **Blast-Radius Isolation** | Changing brand character edits *only* Tier 1/2 bindings; shifting Light↔Dark edits *only* Semantic mode maps; updating platform ergonomics edits *only* Layer 1 or Section I shell hooks. | Lets a single Layer 1 Apple-HIG Core Skill power a warm literary app, a cold pro IDE, and a high-contrast marketing site without rewriting component contracts. |

### 1.2 How Layer 1 (HIG Invariants) and Layer 2 (Character Profile) Compose

```text
┌────────────────────────────────────────────────────────────────────────────┐
│  LAYER 1: UNIVERSAL APPLE-HIG CORE SKILL (Immutable Craft & Ergonomics)   │
│  • 8 Design Principles (Purpose, Agency, Responsibility, Familiarity...)  │
│  • Hit-target floors (44pt touch / 28pt pointer), 200% Dynamic Type       │
│  • WCAG AA (4.5:1 / 3:1) & 4-variant color rule, CVD non-color cues       │
│  • Functional-layer vs Content-layer separation (no glass in content)     │
│  • Navigation grammar, modality rules, concentric math, Safari/OS shells  │
└────────────────────────────────────┬───────────────────────────────────────┘
                                     │ enforces guardrails on
                                     ▼
┌────────────────────────────────────────────────────────────────────────────┐
│  LAYER 2: PROJECT DESIGN PROFILE (design-profile.md — 10 Sections A–J)    │
│  • Product archetype & emotional boundaries  • Neutral temperature (OKLCH)│
│  • Surface/material & depth model            • 4-role typography & measure│
│  • Corner temperament & density bias         • Icon, imagery & scrim craft│
│  • Motion springs, haptics & SFX policy      • Voice, copy & AI presence  │
│  • Platform/shell overrides                  • Codebase token bridge      │
└────────────────────────────────────┬───────────────────────────────────────┘
                                     │ validated by Pre-Lock Gate (§6)
                                     ▼
┌────────────────────────────────────────────────────────────────────────────┐
│  PROJECT CODEBASE (CSS / Tailwind / DTCG JSON / SwiftUI Asset Catalog)    │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Case Study Analysis: How Iconic Apple-Ecosystem Apps Build Character Without Breaking HIG

The proof that Apple HIG does *not* dictate a single monolithic aesthetic lies in Apple’s own first-party suite and Apple Design Award winners. Below is a structural dissection of **8 distinct archetypes** across every personality axis.

### 2.1 Deep Archetype Comparison Matrix (8 Archetypes)

| Archetype & Reference Apps | Neutral Gray Temperature | Surface & Material Strategy | Typography Pairing & Measure | Chrome Restraint & Navigation | Corner Temperament & Density | Motion & Sensory Feel | Accent Color Discipline | Key HIG Invariants Preserved |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Calm Editorial Writing & Reading**<br>*(Apple Books, Bear, iA Writer, Ulysses)* | **Warm stone / parchment / cool mist** (Light: `#FAF8F4` paper, `#F3F5F7` mist, or `#FBF7EF` sepia; Dark: muted charcoal `#1C1B1A` or optional OLED `#000` *Dieci*) | **`paper-flat`** or **`frosted-blur`** chrome that fades away while typing/reading. Content canvas is uninterrupted flat matte surface; zero card borders around prose. | **Editorial Serif** (*New York*, *Charter*, *Literata*) or **Duospace/Mono** (*iA Writer*) for prose + **System Sans** (`SF Pro`) for chrome. Strict **`55–68ch`** centered reading column (`1.55–1.7×` leading). | Auto-hiding toolbars; clean 2- or 3-col split view (`Sidebar → List → Editor`); zero persistent branding chrome. | **`editorial-subtle`** (`8–12px` inner controls, generous `20–24px` sheets) + **`airy-calm`** density. | **`calm-fluid`** (`smooth` zero-bounce springs, gentle cross-fades, book-page spatial continuity; minimal/no haptics). | Single signature warm crimson (`#DD4C4F` Bear) or restrained amber/ink; 95%+ achromatic canvas so text dominates. | `44pt` touch targets on hidden/revealed chrome; Dynamic Type 200%+ reflow; 4.5:1–7:1 prose contrast; readable measure; no tight leading on ≥3 lines. |
| **2. Warm Personal & Lifestyle Reflection**<br>*(Apple Journal, Apple Notes, Day One)* | **Warm linen / subtle paper grain** (Light: `#FAF9F6` / `#FFFFFF` with subtle warm secondary `#F4F1EA`; Dark: warm espresso/charcoal `#1C1B19` elevated to `#282623`) | **`liquid-glass`** or **`frosted-blur`** floating chrome over soft tonal-shift cards (`insetGrouped` with warm tinted surfaces). Notes uses warm paper-inspired canvas; Journal uses ambient mood washes. | **System Sans** (`SF Pro`) for UI & body + expressive **Serif** (*New York*) or **Rounded** (`SF Pro Rounded`) for entry titles & reflective prompts (`60–65ch` measure). | Floating bottom compose action (`+`), clean single-column timeline or 2-col sidebar on Mac/iPad; intimate, unhurried hierarchy. | **`capsule-soft`** (`24–28px` entry cards, capsule pills, generous internal card padding) + **`airy-calm`** density. | **`calm-fluid`** to gentle **`expressive-spring`** (`smooth` sheet rises, tactile page-flip & bookmark haptics in Day One). | Warm domain accents: Notes **Amber Yellow** (`#EAB308` / system yellow), Journal **soft indigo/plum**; content photos drive color. | System Light/Dark + Increase Contrast flips yellow Done checkmark white→black (`04-color-darkmode-materials.md` §1.1); voice warmth without gimmicky copy; reversible actions. |
| **3. Crisp Productivity & Modular Docs**<br>*(Things 3, Craft, Fantastical)* | **Crisp neutral Apple gray to faint cool slate** (Light: `#FFFFFF` + `#F5F6F8`; Dark: calibrated deep charcoal `#1C1E21` → `#26292E`, never harsh flat `#000`) | **`liquid-glass`** (OS 26) or **`solid-elevated`** layered sheets + subtle specular hairlines + soft micro-elevation on floating cards/popovers. | **Strict `SF Pro`** typographic hierarchy (size + weight + opacity do all structural work, eliminating boxes); Craft adds book-like editorial headings; `tabular-nums` for dates/times. | Classic native Split View (`Sidebar → List/Canvas → Inspector`), zero clutter, keyboard-first Quick Entry / Command popovers; Fantastical exposes calendar color semantics cleanly. | **`apple-squircle`** (`16–20px` cards, `10–12px` controls, concentric nested geometry) + **`balanced-hig`** density. | **`snappy-crisp`** (`snappy` spring `duration: 0.28s, bounce: 0.15` — iconic Things 3 Magic Plus button & checkbox satisfaction + light tactile haptics). | Ultra-disciplined single brand accent (*Things Blue/Red* `#E54C42`, Craft neutral/pastel blocks); status/calendar colors strictly semantic. | Exact macOS menu bar & keyboard shortcuts; iPad multi-modal touch+Pencil+pointer; max 1 prominent CTA; drag-and-drop & full Undo/Redo. |
| **4. Dense Pro-Tool / IDE & Command-Driven**<br>*(Linear, Raycast, Xcode, Final Cut Pro)* | **Cool blue-gray / engineered obsidian** (Dark: LCH-uniform surface ladder `#08090A` → `#0F1011` → `#161719` → `#1F2023`; Light: crisp `#FFFFFF` → `#F7F8F9` cool neutral) | **`solid-elevated`** + **hairline borders** (`rgba(255,255,255,0.06)` dark / `rgba(0,0,0,0.08)` light) in content; **`frosted-blur`** / `NSVisualEffectView` vibrancy strictly for sidebars, HUDs, and command palettes. | **Precision Sans** (`SF Pro` or `Inter Variable` w/ `cv01`/`ss03` & weight `510`) + **Crisp Monospace** (`SF Mono` / `Berkeley Mono` / `Geist Mono`) for IDs, shortcuts, metrics. `tabular-nums` everywhere. | Collapsible Sidebar + dense multi-column List/Table + trailing Inspector + `⌘K` Command Palette. Full macOS Menu Bar parity. Inactive-window vibrancy dimming. | **`crisp-technical`** (`6–8px` controls, `10–12px` panels, `14–16px` modals; concentric math still applies!) + **`compact-pro`** density (`28–32px` desktop rows). | **`minimal-instant`** to **`snappy-crisp`** (`120–180ms` fast deterministic deceleration; zero decorative bounce; speed treated as a design material). | Achromatic 95%+ canvas with surgical single accent (Linear `#5E6AD2`, Raycast `#FF6363`) reserved for focus rings & primary action; semantic priority/status icons always paired with shape. | Never drops below `28×28pt` default / `20×20pt` min on macOS pointer or `44×44pt` on mobile touch; `10pt` macOS / `11pt` iOS text floor; full keyboard navigation; no hover-only critical actions on touch. |
| **5. Glanceable High-Trust Utility / Telemetry**<br>*(Flighty, Apple Weather, Apple Stocks)* | **Deep space-grade slate / obsidian** (Dark-leaning or adaptive crisp high-contrast neutral `#0B0C0E` / `#14161A` dark; high-legibility crisp white `#FFFFFF` / `#F2F4F7` light) | **`liquid-glass`** (Clear over dynamic sky/map media with mandatory **35% dimming scrim** when bright; Regular over data cards) + translucent content cards (`thin`/`regular` material). | **High-legibility geometric/system sans** (`SF Pro`) with **heavy tabular numerals** (`font-variant-numeric: tabular-nums`, `SF Mono` / condensed display numerals for departure boards & live tickers). | Flat, shallow hierarchy optimized for 15-second stress glances; heavy reliance on system surfaces (Widgets, Live Activities, Dynamic Island, Complications). | **`apple-squircle`** (`20–24px` bento telemetry tiles, `999px` status pills) + **`balanced-hig`** (compact metric clusters with generous inter-tile breathing room). | **`snappy-crisp`** live-updating numeric rolls (`contentTransition(.numericText())`), discrete notification haptics (`success`/`warning`/`error`). | Strict **functional status color coding** (aviation green on-time, amber delay, red gate-change/cancel) ALWAYS paired with icon + text label for CVD safety. | `≤ 2s` widget/Live Activity transitions; never color-only status (red-green paired w/ shapes); `4.5:1` contrast verified in outdoor sunlight & dark cabins; cultural color localization (Stocks). |
| **6. Media-First Dark Canvas / Creative Studio**<br>*(Apple Photos, Darkroom)* | **Pure OLED black `#000000` or neutral photo-grade gray** (strictly neutral zero-chroma gray so color grading / photography isn't perceptually skewed by tinted UI!) | **`liquid-glass` Clear** (with auto/35% dimming scrim when over bright photos) + **`frosted-blur`** floating toolbars; canvas itself is completely flat `#000000` or `#141414`. | **Restrained `SF Pro`** (`11–13pt` crisp control labels, `tabular-nums` for exposure/histogram sliders); typography never competes with imagery. | Edge-to-edge full-bleed media; tap-to-hide all chrome; bottom scrubbers & floating editing drawers; background extension effect behind sidebars (`04-color-darkmode-materials.md` §3.6). | **`capsule-soft`** floating media pills + **`crisp-technical`** precision slider tracks; zero corner rounding on full-bleed inspection canvas (`0px` on actual photo frame during crop/grade). | **`snappy-crisp`** 1:1 gesture-tracked rubber-banding, zoom transitions, crisp selection-detent haptics on every slider tick. | Strictly single subtle accent for active editing tool/slider fill; 100% deference to user media. Even dark-only modes still define 4 color variants for Liquid Glass adaptivity (`04-color-darkmode-materials.md` §1.1). | Display P3 wide-color management (`04-color-darkmode-materials.md` §1.4); `UIWhitePointAdaptivityStylePhoto`; Clear glass dimming rule; direct gesture + onscreen button parity. |
| **7. Consumer Marketing & Editorial Landing Page**<br>*(Apple.com Pro Dark & Consumer Light, Craft.do)* | **Pure neutral-cool achromatic** (`#FFFFFF` ↔ `#F5F5F7` light bands; `#000000` ↔ `#161617` ↔ `#1D1D1F` dark bands) OR brand-calibrated warm alabaster ↔ charcoal | **`frosted-blur`** (`saturate(180%) blur(20px)`) strictly on `44px` global nav, `52px` sticky local ribbon, and floating carousel capsules; content bands separate purely by **tonal alternation** (zero heavy shadows). | **Monumental Display** (`48px–96px` Semibold w/ progressive negative tracking) + **`17px` Regular Body** (`25px` LH, `55–65ch` measure) + **Semibold high-contrast lead-in trick** (`10-web-editorial-landing.md` §3.4). | Ultra-minimal top bar (`44px` + `52px`), zero sidebars, structured 5-col footer collapsing to mobile accordions; **1–2 CTAs max per section** (Pill + Outline/Chevron). | **`capsule-soft`** (`980px` pill CTAs, `28px` desktop / `22px` mobile Bento tiles, `36px` circular `+` modal triggers) + **`airy-calm`** (`120–180px` section cadence). | **`calm-fluid`** Apple deceleration (`cubic-bezier(0.28, 0.11, 0.32, 1)`), passive scroll choreography (never scroll-jacking), mandatory Play/Pause buttons on all carousels/videos. | 90%+ color comes from product/editorial imagery; single interactive CTA/link color (`#0071E3` / `#0066CC` light; `#2997FF` dark); hero gradients strictly 1–3 words on dark bands. | WCAG 2.2.2 Play/Pause controls; `prefers-reduced-motion` collapses sticky scenes to static flow; `prefers-contrast: more` & `prefers-reduced-transparency` opaque fallbacks; `:focus-visible` outlines. |
| **8. Calm Local-First Literary / Roleplay Companion**<br>*(Hybrid of Apple Books + Apple Journal + Notes + Craft)* | **Warm paper/linen light** (`#FAF8F5` canvas, `#F2EFE9` grouped/sidebar) & **warm low-glare espresso-slate dark** (`#141312` base → `#1D1B1A` elevated → `#272422` raised; avoids clinical cold blue-black) | **`frosted-blur`** / **`translucent-tinted`** chrome (sidebars, floating bottom composer, top bar with soft Scroll Edge Effect); content canvas is **matte editorial** (`paper-flat` prose stream, subtle tonal speaker separation, zero SaaS cards or dashboard boxes). | **Dual-voice pairing:** **System Sans** (`SF Pro` / `Inter`) for all UI controls/navigation/metadata + **Warm Literary Serif** (*Newsreader*, *Literata*, *New York*) or clean humanist sans for story prose (`62–68ch` centered measure, `1.65×` leading, generous paragraph rhythm). | Calm 2-col or 3-col collapsible Split View (Stories Sidebar → Uncluttered Story Canvas → Optional Collapsible World/Branch Inspector); auto-receding controls during reading; **never a dashboard or chat-bot SaaS grid**. | **`editorial-subtle`** (`16–20px` sheets/composers, `10–12px` controls, `999px` floating composer/send pill) + **`airy-calm`** density. | **`calm-fluid`** (`smooth` springs, gentle opacity cross-fades for branch swipes, zero frantic bounces); restrained optional haptics; **intentional `<sfx: …>` audio tags** with global mute. | Warm editorial accent (e.g., muted terracotta, burnished amber, or deep forest ink) reserved for active story controls, branch indicators, and primary send/continue action; prose & scene artwork supply atmosphere. | Strict 4.5:1–7:1 prose contrast across warm light & dark; GenAI transparency & streaming/retry/swipe-rollback controls (`09-motion-a11y-genai-system.md` §5); reversible actions; full Dynamic Type & Reduce Transparency fallbacks; local-first privacy clarity. |

### 2.2 Craft Lessons From Specific Reference Products

1. **Neutral Temperature Is 50% of Emotional Character:** Moving a light canvas just 2% in OKLCH chroma from cool `#F5F5F7` (Apple.com / Linear) to warm `#F8F5F0` (Apple Books Paper / Day One) or shifting Dark Mode from `#08090A` (Linear obsidian) to `#181615` (warm charcoal) transforms the entire room feel before a single accent pixel is placed.
2. **Separation Strategy Defines "Modern vs. Dated":** Apple-ecosystem leaders almost never use heavy drop shadows or thick borders. Instead, they choose *one primary separation grammar* per context:
   - **Tonal surface shift** (Apple.com `#FFFFFF` vs. `#F5F5F7`; Apple Notes; iOS `insetGrouped`)
   - **LCH surface ladder + ultra-thin hairline** (Linear, Raycast — `rgba(255,255,255,0.06)` in dark mode)
   - **Floating Liquid Glass / Frosted Vibrancy over scrolling canvas** (OS 26 system chrome, Things 3, Darkroom)
   - **Pure whitespace + typographic hierarchy** (Bear, iA Writer, Apple Books)
3. **Brand Color Belongs in the Content Layer, Not Flooded Across Chrome (`04-color-darkmode-materials.md` §5.1):** Apple’s September 2026 Branding HIG explicitly teaches that the highest-craft way to express brand color in the Liquid Glass era is to keep toolbars/tab bars neutral and let brand-colored content, avatars, artwork, or accents scroll *beneath* neutral glass so the glass picks up brand color organically.
4. **Typography Split Between Chrome and Content:** Apple HIG (`04-color-darkmode-materials.md` §5.2) recommends pairing a characterful custom/brand font for **headlines or long-form content** with **system sans (`SF Pro`)** for compact UI controls, captions, and navigation—preserving instant OS familiarity while giving the product a bespoke voice.
5. **Motion Physics Signals Product Temperament Instantly:** `Linear` / `Raycast` feel *precise and fast* because transitions sit at `120–180ms` with critically damped curves (`bounce: 0`). `Things 3` feels *tactile and joyful* because micro-interactions use `.snappy` springs (`duration: ~0.28s, bounce: 0.15`). `Apple Books` / `Journal` feel *serene* because transitions use `.smooth` unhurried curves (`320–420ms`, zero bounce).

---

## 3. The Exact Invariant vs. Configurable Boundary Matrix (Layer 1 vs. Layer 2)

Every UI dimension falls into exactly one of three architectural zones:
- **`INVARIANT (Layer 1 Core)`** — Hard ergonomic, accessibility, or Apple-HIG structural law. **Layer 2 cannot override or weaken it.**
- **`BOUNDED-CONFIGURABLE (Layer 2 + Guardrail)`** — Product-configurable knob inside `design-profile.md`, constrained by an explicit mathematical or behavioral HIG floor/ceiling.
- **`FREELY EXPRESSIVE (Layer 2 Brand Territory)`** — Authentic brand personality territory that changes freely per product while respecting general Layer 1 principles.

| # | Domain | UI Dimension | Classification | What Layer 2 Configures | Exact HIG Guardrail (Non-Negotiable) | Primary Corpus Ref |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Color** | **Contrast Ratios (WCAG AA / AAA)** | `INVARIANT` | Cannot be lowered | **≥ 4.5:1** normal text (`≤ 17pt`), **≥ 3:1** large (`≥ 18pt`) or bold; **≥ 4.5:1** Dark Mode floor (**7:1** target for custom small pairs). Must verify Dark + Increase Contrast together. | `04-color-darkmode-materials.md` §1.3, §2.6; `09-motion-a11y-genai-system.md` §3.1 |
| 2 | **Color** | **4-Variant Color Completeness** | `INVARIANT` | Must supply values for all 4 slots | Every custom color MUST define **Light, Dark, Increased Contrast Light, Increased Contrast Dark**—even in dark-only apps (required for Liquid Glass adaptivity). | `04-color-darkmode-materials.md` §1.1 |
| 3 | **Color** | **Neutral Gray Temperature & Surface Ladder** | `BOUNDED-CONFIGURABLE` | Cool blue-gray / neutral Apple / warm stone / sepia; OLED `#000` vs. charcoal vs. warm espresso | Must preserve unmistakable visual separation across Standard 1–3, Grouped 1–3, and Dark Base vs. Elevated z-levels; chroma stays low enough (`OKLCH C ≤ 0.025`) to remain neutral. | `04-color-darkmode-materials.md` §1.6–1.7, §2.3 |
| 4 | **Color** | **Brand Accent Hue & Secondary Category Palette** | `FREELY EXPRESSIVE` *(w/ semantic rules)* | Primary accent, secondary/category hues, optional semantic status overrides | Never reuse interactive accent color on static text; never rely on color alone (pair w/ icon/label); avoid unassisted red–green & blue–orange pairs; max 1 prominent tinted CTA per toolbar. | `04-color-darkmode-materials.md` §1.1–1.2, §3.4, §5.1 |
| 5 | **Surfaces & Materials** | **Two-Layer Material Separation (Functional vs. Content)** | `INVARIANT` | Cannot put Liquid Glass in content | **Liquid Glass is strictly Functional Layer only** (chrome/controls/sheets/popovers). **Never** in content cards/backgrounds; **never glass-on-glass**. (Sole exception: active slider/toggle thumb.) | `01-principles-and-platforms.md` §2.1; `04-color-darkmode-materials.md` §3.1, §3.8 |
| 6 | **Surfaces & Materials** | **Chrome Material Style & Calibration** | `BOUNDED-CONFIGURABLE` | `liquid-glass` \| `frosted-blur` \| `translucent-tinted` \| `solid-elevated` \| `paper-flat`; blur radius & saturation | Larger chrome surfaces (sidebars, expanded sheets) must be more opaque than small pills; `clear` glass over bright media MUST add a **35% dark dimming scrim**; vibrant/high-contrast foregrounds mandatory. | `04-color-darkmode-materials.md` §3.2–3.3, §4.1; `11-web-app-responsive-hig.md` §3.5 |
| 7 | **Surfaces & Materials** | **Scroll Edge Effect & Background Extension** | `BOUNDED-CONFIGURABLE` | `automatic` \| `soft` \| `hard` \| `hidden` scroll edge; sidebar bg extension on/off | Never leave illegible scrolling text colliding behind transparent floating controls; never paint opaque legacy bar backgrounds that fight system Scroll Edge Effects. | `04-color-darkmode-materials.md` §3.5–3.6; `11-web-app-responsive-hig.md` §3.5 |
| 8 | **Surfaces & Materials** | **Reduce Transparency & Forced Colors Fallback** | `INVARIANT` | Layer 2 supplies exact opaque fallback tokens | Every translucent/blur surface MUST flatten cleanly to opaque high-contrast surfaces under `prefers-reduced-transparency`, `[data-reduced-transparency="true"]`, `prefers-contrast: more`, and `forced-colors: active`. | `04-color-darkmode-materials.md` §3.9; `11-web-app-responsive-hig.md` §3.5 |
| 9 | **Elevation & Borders** | **Depth & Separation Grammar** | `BOUNDED-CONFIGURABLE` | Tonal shift vs. hairline border vs. soft ambient shadow vs. material contrast | Avoid loud drop shadows (`blur > 32px` muddy opacity) or thick decorative borders (`> 1.5px` outside Increase Contrast/Focus); Dark Mode must elevate via **luminance progression** (Base → Elevated), never shadows alone. | `04-color-darkmode-materials.md` §2.3; `10-web-editorial-landing.md` §8 |
| 10 | **Elevation & Borders** | **Dark Mode Appearance Policy** | `INVARIANT` *(w/ rare media exception)* | Support Light + Dark Auto (or justified dark-only media/pro exception) | **Never add an arbitrary in-app toggle that ignores OS appearance** unless clearly justified (e.g., reading theme selector for paper/sepia inside a document canvas, while chrome still obeys system Light/Dark). | `04-color-darkmode-materials.md` §2.1 |
| 11 | **Typography** | **Platform Minimum Type Sizes & Weight Floor** | `INVARIANT` | Cannot lower floors | Floors: **11pt** iOS/iPadOS, **10pt** macOS, **12pt** watchOS/visionOS, **23pt** tvOS, **≥ 16px** mobile web inputs (prevents Safari auto-zoom). **Avoid `Ultralight`/`Thin`/`Light`** for body/small UI (`≥ 400` Regular floor). | `02-typography-writing-rtl.md` §1.1; `09-motion-a11y-genai-system.md` §3.1; `11-web-app-responsive-hig.md` §2.1 |
| 12 | **Typography** | **Dynamic Type & 200% Enlargement Reflow** | `INVARIANT` | Custom fonts must implement scaling + Bold Text parity | Support **≥ 200% text scaling** (`140%` watchOS) without clipping; stack inline metadata vertically and reduce columns at AX sizes; never use tight leading on **≥ 3 lines**. | `02-typography-writing-rtl.md` §1.3–1.5; `09-motion-a11y-genai-system.md` §3.1 |
| 13 | **Typography** | **4-Role Font Pairing & Optical Tracking** | `BOUNDED-CONFIGURABLE` | UI Chrome font, Content/Prose font, Display/Marketing font, Monospace font | Minimize total typeface count (typically **1–2 families** + optional monospace); system font recommended for dense small UI; custom fonts require verified legibility & optical tracking calibration. | `02-typography-writing-rtl.md` §1.2–1.4; `04-color-darkmode-materials.md` §5.2; `10-web-editorial-landing.md` §3.2 |
| 14 | **Typography** | **Reading Measure, Prose Leading & Numeral Style** | `BOUNDED-CONFIGURABLE` | `readableContentGuide` (`55–72ch`), prose leading (`1.45–1.75`), paragraph gap, `tabular-nums` default | Long-form prose MUST stay bounded (never wall-to-wall `120ch` on ultrawide); live counters, timestamps, tables, and sliders MUST use **`tabular-nums`** to eliminate horizontal jitter. | `02-typography-writing-rtl.md` §1.3; `10-web-editorial-landing.md` §5.2, §8 |
| 15 | **Spacing & Density** | **Hit Target & Control Spacing Floors** | `INVARIANT` | Cannot shrink below modality floor | **Touch (iOS/iPadOS/watchOS/Mobile Web):** `44×44pt` default (`28×28pt` absolute secondary min). **Pointer (macOS/Desktop):** `28×28pt` default (`20×20pt` min). **visionOS:** `60×60pt` (`≥ 60pt` centers). **tvOS:** `66×66pt`. Padding: **~12pt** bezeled, **~24pt** borderless. | `03-layout-spacing-geometry.md` §5.1–5.2; `09-motion-a11y-genai-system.md` §3.3; `11-web-app-responsive-hig.md` §2.2 |
| 16 | **Spacing & Density** | **Density Bias & Whitespace Cadence** | `BOUNDED-CONFIGURABLE` | `airy-calm` \| `balanced-hig` \| `compact-pro`; section padding & container max-widths | Density shifts **padding, row height, and content grouping** ONLY above the hit-target floor; never sacrifice touch reachability or create cluttered walls of chrome. | `03-layout-spacing-geometry.md` §1.1, §5; `10-web-editorial-landing.md` §5.3 |
| 17 | **Spacing & Density** | **Default List & Collection Style** | `BOUNDED-CONFIGURABLE` | `insetGrouped` \| `plain` \| `sidebar` \| `borderless-editorial` \| `compact-table` | Must adapt gracefully by form factor (e.g., `insetGrouped` / swipe actions on mobile touch ↔ sortable multi-column tables or outline views on desktop pointer). | `07-lists-sheets-modality.md` §1; `11-web-app-responsive-hig.md` §2.6 |
| 18 | **Shape & Radii** | **Concentric Geometry Formula** | `INVARIANT` | Base outer radii & `R_min` are configurable; formula is fixed | Nested rounded shapes MUST obey $R_{\text{inner}} = \max(R_{\text{min}}, R_{\text{outer}} - d_{\text{inset}})$ so nested corners never poke or create optical tension. | `01-principles-and-platforms.md` §2.3; `03-layout-spacing-geometry.md` §6.2; `11-web-app-responsive-hig.md` §3.4 |
| 19 | **Shape & Radii** | **Corner Temperament** | `BOUNDED-CONFIGURABLE` | `capsule-soft` \| `apple-squircle` \| `crisp-technical` \| `editorial-subtle` | Keep one coherent corner family across the product; never mix jagged `0px` sharp controls inside `32px` plush pill sheets without intentional media framing justification. | `03-layout-spacing-geometry.md` §6; `10-web-editorial-landing.md` §5.3 |
| 20 | **Iconography** | **Standard Action Semantics & RTL Flipping** | `INVARIANT` | Cannot invert universal meanings | Standard icons (`trash`, `magnifyingglass`, `square.and.arrow.up`, `checkmark`, `xmark`) must preserve recognized semantics; obey HIG RTL flip/no-flip matrix; always supply VoiceOver alt labels. Never use SF Symbols in logos/app icons. | `05-icons-symbols-media.md` §1.1, §2.2–2.3 |
| 21 | **Iconography** | **Icon Library, Stroke Weight & Rendering Mode** | `BOUNDED-CONFIGURABLE` | SF Symbols / Lucide / Phosphor / Custom; stroke weight (`1.5px–2px`); `monochrome` \| `hierarchical` \| `palette` \| `multicolor`; filled-selected vs. outlined-unselected | Uniform stroke thickness, corner roundness, and optical centering across the entire app; match weight to adjacent text; scale meaningful icons with Dynamic Type. | `05-icons-symbols-media.md` §1.2–1.6, §2.2 |
| 22 | **Imagery & Media** | **Artwork Framing, Scrims & Empty-State Illustrations** | `FREELY EXPRESSIVE` *(w/ legibility rules)* | Aspect ratios, avatar shapes, gradient scrims, Dark Mode white-image softening, empty-state art tone | Text/controls over photography MUST maintain WCAG contrast via scrims (35% dark dimming behind `clear` glass over bright media); soften glaring white imagery in Dark Mode; hide decorative art from VoiceOver (`accessibilityHidden`). | `04-color-darkmode-materials.md` §2.2, §3.3; `05-icons-symbols-media.md` §4; `09-motion-a11y-genai-system.md` §4 |
| 23 | **Imagery & Media** | **Data Visualization / Chart Ethics** | `BOUNDED-CONFIGURABLE` | Chart palette & series styling | Only use charts when data warrants it; never color-only series; include VoiceOver summaries / Audio Graphs; respect cultural color semantics. | `05-icons-symbols-media.md` §5 |
| 24 | **Motion** | **Interruptibility, Gesture Physics & Reduce Motion** | `INVARIANT` | Cannot block input or ignore Reduce Motion | Animations MUST be interruptible/cancellable; match gesture vector; never block high-frequency taps; obey **Apple's 5 Reduce Motion rules** (tighten springs, 1:1 gesture tracking, no z-depth anim, cross-fade replaces x/y/z travel, no blur anim); no ~0.2Hz oscillation on visionOS; WCAG Play/Pause on looping media. | `09-motion-a11y-genai-system.md` §1, §3.5; `10-web-editorial-landing.md` §7.3 |
| 25 | **Motion** | **Motion Temperament & Spring / Curve Presets** | `BOUNDED-CONFIGURABLE` | `calm-fluid` \| `snappy-crisp` \| `expressive-spring` \| `minimal-instant`; spring `duration`/`bounce` & CSS curves; duration scale | Keep UI micro-interactions brief (`120–350ms`); attenuate motion intensity on pointer vs. direct touch (`09-motion-a11y-genai-system.md` §1); never use slow gratuitous motion on repetitive tasks; never scroll-jack on web. | `09-motion-a11y-genai-system.md` §1; `10-web-editorial-landing.md` §7.1–7.2 |
| 26 | **Haptics & Audio** | **Sensory Restraint, Semantic Integrity & User Control** | `INVARIANT` | Policy level configurable; etiquette fixed | Never repurpose system haptic meanings (`success`≠`error`); keep app haptics short & discrete; never disrupt camera/mic/gyro; never autoplay audio/video without controls; always user-mutable and non-essential (redundant cues). | `09-motion-a11y-genai-system.md` §2, §10 |
| 27 | **Haptics & Audio** | **Haptics & SFX Personality Policy** | `FREELY EXPRESSIVE` *(within restraint)* | Haptics: `none` \| `restrained` \| `rich`; Audio/SFX: `none` \| `subtle-ui` \| `ambient-or-tagged` (e.g., `<sfx: …>`) | Match haptic sharpness/intensity to animation temperament; map seamlessly to iOS `UIFeedbackGenerator` / macOS Force Touch / Android `HapticFeedbackConstants`. | `09-motion-a11y-genai-system.md` §2, §10; `11-web-app-responsive-hig.md` §4.5 |
| 28 | **Voice & Microcopy** | **HIG Component Copy Grammar & Action Clarity** | `INVARIANT` | Cannot violate action/alert/inclusion clarity | Concise titles (`<15 chars`); Title-case section headers (no forced ALL CAPS); strip articles in menus; trailing `…` when more input needed; **no "Yes"/"No"/"OK"** on confirmation alerts (use explicit verbs); blameless actionable errors; no `"Click here"` links; device-accurate verbs (`tap` vs `click`); inclusive language. | `02-typography-writing-rtl.md` §2.2–2.3, §4; `06-navigation-chrome-menus.md` §9.1; `07-lists-sheets-modality.md` §12 |
| 29 | **Voice & Microcopy** | **Brand Voice, Tone Modulation & Domain Glossary** | `FREELY EXPRESSIVE` | Voice adjectives, domain terms, forbidden words, sentence vs. title case choice where HIG permits, possessive pronoun stance | Voice stays consistent while tone adapts to context (urgent vs. calm vs. celebratory); avoid ambiguous `"we"` in error messages; avoid cute/insincere `"Oops!"` on real failures. | `02-typography-writing-rtl.md` §2.1–2.2 |
| 30 | **Chrome & Navigation** | **Prominence Budget, Chrome Caps & Logo Restraint** | `INVARIANT` | Cannot inflate caps | **≤ 5** mobile tabs (+ optional trailing Search pill); **≤ 3** toolbar groups; **max 1** `.prominent` CTA per toolbar (**1–2** per view); **≤ 2** sidebar hierarchy levels; **≤ 1** submenu depth (`~5` items); **no persistent logos in nav bars**; **no branded launch screens**; full feature parity across size classes. | `04-color-darkmode-materials.md` §5.2; `06-navigation-chrome-menus.md` §1.2; `03-layout-spacing-geometry.md` §2.2 |
| 31 | **Chrome & Navigation** | **Form-Factor Chrome Mapping & Auto-Hide Policy** | `BOUNDED-CONFIGURABLE` | Tab bar scroll-minimize on/off, default Split View column count (2 vs. 3), Inspector default open/closed, reader chrome auto-hide | Must still morph cleanly by size class & input modality (Compact Touch → Bottom Tab Bar; Regular Tablet → Adaptive Top/Sidebar; Desktop Pointer → Collapsible Sidebar + Menu Bar + Inspector). | `06-navigation-chrome-menus.md` §3; `11-web-app-responsive-hig.md` §2.3 |
| 32 | **Modality** | **Modality Hygiene & Dismissal Integrity** | `INVARIANT` | Cannot stack sheets or auto-dismiss alerts | **One modal/sheet at a time** (only Alerts sit atop modals); intercept unsaved changes on swipe/Escape dismiss; action sheets anchor inline to source control; never auto-dismiss important UI on timers. | `07-lists-sheets-modality.md` §9–13; `09-motion-a11y-genai-system.md` §3.5 |
| 33 | **Modality** | **Default Presentation Preferences** | `BOUNDED-CONFIGURABLE` | Preferred detent (`medium` vs. `large`), Inspector vs. Sheet for editing, Modal `+` feature drawers on landing | Respect platform idioms: no floating popovers on compact mobile phones; no bottom-edge critical controls on desktop windows. | `07-lists-sheets-modality.md` §9–14; `11-web-app-responsive-hig.md` §2.5 |
| 34 | **Accessibility** | **Full Assistive Tech Parity (VoiceOver, Keyboard, Switch)** | `INVARIANT` | Cannot be opted out | Complete keyboard navigation (`:focus-visible` `≥3:1`, no traps); VoiceOver semantic grouping, rotor headings, state announcements; onscreen alternative to every gesture; Assistive Access double-confirmation on destructive actions. | `09-motion-a11y-genai-system.md` §3–4; `11-web-app-responsive-hig.md` §5.3 |
| 35 | **Platform & Shell** | **OS Hardware & Shell Integration Rules** | `BOUNDED-CONFIGURABLE` | Target platforms, Electron/Tauri vibrancy, Capacitor edge-to-edge bridge, Safari 26 pill chrome, Android Back stack mapping | Respect `viewport-fit=cover` + `env(safe-area-inset-*)`; `100dvh` (never `100vh`); macOS `78px` traffic-light clearance & `no-drag` on interactive controls; inactive-window vibrancy dimming; `⌘` macOS vs. `Ctrl` Windows; Android 15+ inset bridge. | `01-principles-and-platforms.md` §4; `11-web-app-responsive-hig.md` §4 |
| 36 | **AI / Generative UX** | **Transparency, Non-Deception & User Control** | `INVARIANT` *(if AI present)* | Cannot deceive or automate destructive actions | Always disclose AI clearly; **zero anthropomorphic deception**; disclose off-device server transmission & training; explicit confirmation before irreversible actions; place Edit/Undo/Retry/Revert controls adjacent to output; preserve non-AI fallback where AI is complementary. | `09-motion-a11y-genai-system.md` §5.1–5.6 |
| 37 | **AI / Generative UX** | **AI Persona, Streaming Copy & Feedback Affordances** | `FREELY EXPRESSIVE` *(within transparency rules)* | Contextual streaming status phrases, candidate/branch presentation, voluntary feedback UI, local vs. cloud badge style | Replace generic `"Processing..."` with specific reassuring progress; factual non-judgmental attribution; voluntary non-intrusive feedback controls. | `09-motion-a11y-genai-system.md` §5.6–5.8 |

---

## 4. Complete Taxonomy of `design-profile.template.md` (Sections A–J)

A production-grade `design-profile.template.md` must be structured so both **humans** (designers/maintainers making deliberate craft choices) and **AI agents** (reading the profile to emit tokens, CSS, SwiftUI, and copy) get unambiguous, zero-guesswork direction.

Below is the complete specification of all **10 sections (A–J)** that belong in `design-profile.template.md`.

---

### Section A: Product Archetype, Emotional Atmosphere & Platform Matrix

**Why it belongs:** Every downstream micro-decision (should this card have a border? should this toast bounce? should this panel default open?) depends on the product's *emotional job* and *explicit anti-archetypes*. Without Section A, agents default to generic SaaS dashboards.

| Field | Allowed Values / Format | Craft Purpose |
| :--- | :--- | :--- |
| `product_name` & `one_line_purpose` | String | Anchors HIG Principle #1 (*Purpose*). |
| `surface_scope` | `app` \| `marketing-landing` \| `both` | Selects Native/Web App HIG (`01-principles-and-platforms.md–09, 11`) vs. Apple.com Editorial Web (`10-web-editorial-landing.md`) vs. dual token sets. |
| `target_platforms` | Multi-select: `web-responsive`, `ios-native`, `ios-capacitor`, `android-capacitor`, `ipados`, `macos-native`, `macos-electron`, `macos-tauri`, `windows-electron`, `windows-tauri`, `visionos`, `watchos`, `tvos` | Activates exact platform rules in Section I & Layer 1. |
| `archetype` | `calm-editorial-reading` \| `warm-personal-lifestyle` \| `crisp-productivity` \| `dense-pro-tool` \| `glanceable-telemetry` \| `media-first-dark` \| `marketing-editorial` \| `hybrid:<custom>` | Establishes coherent baseline defaults across Sections B–H. |
| `atmosphere_axes` | 3–5 concrete adjectives (e.g., `calm, literary, tactile, unhurried`) | Guides judgment calls where multiple HIG-valid choices exist. |
| `explicit_anti_archetypes` | Bullet list of what the product must **NEVER** feel like (e.g., *"Not a SaaS analytics dashboard"*, *"Not a neon gaming overlay"*, *"Not a generic chat-bot bubble feed"*) | Highest-leverage guardrail against generic AI UI slop. |
| `reference_benchmarks` | 2–3 real apps/sites + *specifically what to borrow from each* (e.g., *"Apple Books for reading column; Things 3 for modal restraint; Craft for warm dark surfaces"*) | Gives concrete craft anchors without copying layouts blindly. |
| `non_negotiable_product_rules` | Bullet list of domain invariants (e.g., *"Local-first: zero login banners or cloud nags"*, *"Content occupies ≥ 75% of desktop viewport"*) | Enforces product-level truths alongside HIG invariants. |

---

### Section B: Surface, Material & Depth Philosophy

**Why it belongs:** Materiality is how an app feels *physically*—paper vs. glass vs. anodized aluminum vs. obsidian matte. Specifying only "blur on/off" leaves Dark Mode elevation, Scroll Edge Effects, separation grammar, and accessibility fallbacks completely undefined.

| Field | Allowed Values / Format | HIG Guardrail & Notes |
| :--- | :--- | :--- |
| `chrome_material_primary` | `liquid-glass` \| `frosted-blur` \| `translucent-tinted` \| `solid-elevated` \| `paper-flat` | Strictly applies to the **Functional Layer** (bars, sidebars, floating pills, sheets, popovers). |
| `chrome_material_variant` | `regular` *(default)* \| `clear-over-media` | `clear-over-media` triggers mandatory **35% dark dimming scrim** over bright backgrounds (`04-color-darkmode-materials.md` §3.3). |
| `blur_calibration` | `blur_px` (`12–32px`), `saturate_pct` (`120–190%`), `small_chrome_opacity` (`0.68–0.82`), `large_chrome_opacity` (`0.84–0.94`) | Large surfaces (sidebars, expanded sheets) MUST stay more opaque than small floating pills (`04-color-darkmode-materials.md` §3.2). |
| `content_layer_surface_model` | `matte-solid` \| `tonal-grouped` \| `standard-vibrancy-material` \| `paper-warm-flat` | **Never `liquid-glass`** in the content layer (`04-color-darkmode-materials.md` §3.1). |
| `separation_strategy` | Primary + optional secondary from: `tonal-surface-shift` \| `hairline-border` \| `soft-ambient-shadow` \| `whitespace-only` | Pick **1 primary** separation grammar to avoid visual noise (e.g., `hairline-border` + `tonal-surface-shift` for pro tools; `tonal-surface-shift` + `whitespace-only` for calm editorial). |
| `light_mode_canvas_tint` | `pure-white (#FFFFFF)` \| `warm-linen (#FAF8F5–#FBF9F4)` \| `warm-sepia (#F7F1E5)` \| `cool-alabaster (#F9FAFC)` \| custom hex + OKLCH | Sets ambient paper/studio temperature. |
| `dark_mode_depth_strategy` | `oled-black-base (#000000 → #1C1C1E)` \| `elevated-charcoal (#121214 → #1C1C1E → #2C2C2E)` \| `cool-obsidian-lch (#08090A → #111215 → #191B1F)` \| `warm-espresso (#141312 → #1E1C1A → #2A2724)` | Must guarantee clear luminance progression between **Base** and **Elevated** z-levels (`04-color-darkmode-materials.md` §2.3). |
| `appearance_mode_policy` | `system-auto` *(default HIG)* \| `system-auto-plus-canvas-paper-theme` \| `dark-only-justified` | Never add an app chrome Light/Dark toggle unless explicitly documented; reading-canvas themes (e.g., Paper/Sepia inside a book/story pane) are allowed while window chrome follows OS. Dark-only still requires 4-variant color definitions (`04-color-darkmode-materials.md` §1.1). |
| `scroll_edge_effect` | `automatic` \| `soft` \| `hard` \| `hidden` | Prevents scrolling text collisions beneath floating top/bottom chrome (`04-color-darkmode-materials.md` §3.5). |
| `sidebar_background_extension` | `enabled-for-hero-media` \| `disabled` | Mirrors & blurs adjacent hero imagery under floating sidebars (`04-color-darkmode-materials.md` §3.6). |
| `reduce_transparency_fallback` | Explicit Light opaque surface hex + Dark opaque surface hex + fallback border color | **Mandatory.** Applied under `@media (prefers-reduced-transparency: reduce)`, `[data-reduced-transparency="true"]`, and `@media (prefers-contrast: more)` (`11-web-app-responsive-hig.md` §3.5). |

---

### Section C: Color Architecture & Neutral Temperature

**Why it belongs:** Color craft in Apple HIG is not a random hex swatch—it is a **4-variant semantic system** (Light / Dark / Increased Contrast Light / Increased Contrast Dark) anchored by neutral temperature and strict Color-in-Chrome vs. Color-in-Content discipline.

| Field | Allowed Values / Format | HIG Guardrail & Notes |
| :--- | :--- | :--- |
| `neutral_temperature` | `neutral-apple` (`C ≈ 0.004`, H ≈ 265°) \| `cool-slate` (`C: 0.008–0.018`, H: 245–265°) \| `warm-stone` (`C: 0.008–0.018`, H: 60–85°) \| `warm-sepia` (`C: 0.018–0.025`, H: 70–85°) | Specify in OKLCH so gray ramps stay perceptually uniform without muddy dark steps. Keep chroma `≤ 0.025` for structural neutrals. |
| `brand_accent` *(4-variant table)* | `light`, `dark`, `hc_light`, `hc_dark`, plus `on_accent_fg` for each of the 4 states | **Mandatory 4 variants** (`04-color-darkmode-materials.md` §1.1). Check `on_accent_fg` flips (e.g., white→black on amber/yellow in High Contrast, like Apple Notes Done button!). |
| `secondary_and_category_palette` | Up to 6–8 named semantic/category accents (each 4-variant) OR `inherit-apple-12-system-colors` | Verify CVD distinguishability; never rely on red–green or blue–orange alone (`04-color-darkmode-materials.md` §1.2). |
| `semantic_status_policy` | `inherit-apple-system-status` *(recommended)* \| `custom-4-variant-overrides` (Success, Warning, Destructive/Error, Info) | Custom status colors MUST still meet `4.5:1` / `3:1` and pair with distinct icon shapes (`checkmark.circle`, `exclamationmark.triangle`, `xmark.octagon`). |
| `color_placement_discipline` | `content-layer-first` *(HIG 2026 signature)* \| `sparse-primary-cta-only` \| `monochrome-chrome-status-only` | **Invariant rule:** Accent color NEVER tints multiple toolbar buttons or non-interactive decorative copy (`04-color-darkmode-materials.md` §3.4, §5.1). |
| `surface_token_map` | Explicit Light & Dark (Base + Elevated) mapping for:<br>• **Standard Backgrounds 1–3** (`--bg-primary`, `--bg-secondary`, `--bg-tertiary`)<br>• **Grouped Backgrounds 1–3** (`--bg-grouped-primary`, `--bg-grouped-secondary`, `--bg-grouped-tertiary`)<br>• **Labels 1–4** (`--label-primary`, `--label-secondary`, `--label-tertiary`, `--label-quaternary`)<br>• **Fills 1–4** (`--fill-primary`, `--fill-secondary`, `--fill-tertiary`, `--fill-quaternary`)<br>• **Separators** (`--separator`, `--separator-opaque`) | Preserves exact Apple semantic token contract (`04-color-darkmode-materials.md` §1.7, `11-web-app-responsive-hig.md` §3.2) while letting neutral temperature and dark depth vary freely per product! |
| `wide_gamut_policy` | `srgb-default` \| `display-p3-with-srgb-fallback` | Required when shipping vivid P3 accents or photography (`04-color-darkmode-materials.md` §1.4). |

---

### Section D: Typography Personality & Reading Ergonomics

**Why it belongs:** Typography carries 40%+ of a product's voice, yet single-font configs collapse UI chrome, narrative prose, monumental hero display, and tabular/code metrics into one compromised setting.

| Field | Allowed Values / Format | HIG Guardrail & Notes |
| :--- | :--- | :--- |
| `font_ui_chrome` | Font stack (default: `-apple-system, BlinkMacSystemFont, "SF Pro Text", system-ui, sans-serif`) | System font strongly preferred for small dense controls & OS familiarity (`04-color-darkmode-materials.md` §5.2). |
| `font_content_prose` | Font stack (e.g., `New York` / `Newsreader` / `Literata` / `Charter` / `iA Writer Duo` / `inherit-ui-chrome`) | Separates literary/editorial reading voice from functional UI chrome. |
| `font_display_marketing` | Font stack (e.g., `SF Pro Display` / brand display serif / geometric grotesque) + optical cutoff (`>= 19px–20px`) | Used for hero headlines, section titles, and landing pages (`10-web-editorial-landing.md` §3.1). |
| `font_monospace_data` | Font stack (`ui-monospace, "SF Mono", "JetBrains Mono", monospace`) | Code, IDs, shortcuts, technical telemetry. |
| `weight_policy` | `body_weight` (`400` or `450`), `heading_weight` (`600` Semibold default; `500–700`), `emphasized_inline_weight` (`600`), `weight_floor: 400` | **Invariant floor:** Never use `Ultralight (100)`, `Thin (200)`, or `Light (300)` for body or small UI (`02-typography-writing-rtl.md` §1.1). |
| `optical_tracking_strategy` | `apple-sf-optical-table` (`02-typography-writing-rtl.md` §1.7.8 & `10-web-editorial-landing.md` §3.2) \| `custom-font-tracking-curve` (explicit `em` values for body, subhead, title, hero) | Prevents generic web-font slop where 64px headings sit uncomfortably loose or 13px UI sits painfully tight. |
| `reading_measure` (`readableContentGuide`) | `prose_max_width` (`58ch–68ch` / `640px–720px`), `prose_min_inline_padding` (`16px` mobile / `32–48px` desktop) | Critical for long-form reading, roleplay, notes, docs, and landing editorial copy (`10-web-editorial-landing.md` §5.2, §8). |
| `prose_rhythm` | `prose_line_height` (`1.45–1.75`, e.g., `1.65` literary vs. `1.47` Apple.com vs. `1.35` compact UI), `paragraph_spacing` (`0.75em–1.1em`), `first_line_indent` (`0` vs. `1.5em` book-style) | **Guardrail:** Never tight leading on `≥ 3` lines (`02-typography-writing-rtl.md` §1.3). |
| `numeral_style` | `tabular-nums` for counters/timers/tables/prices/dates *(invariant)*; `proportional-nums` \| `oldstyle-nums` for running literary prose | Prevents numeric layout jitter while allowing classic oldstyle figures in book prose if desired. |
| `custom_font_a11y_parity` | Dynamic Type scaling binding (`rem`/fluid scale / `UIFontMetrics` / SwiftUI `@ScaledMetric`) + Bold Text weight step (`+100` / `+200` under `isBoldTextEnabled`) | Required whenever any non-system font is used (`02-typography-writing-rtl.md` §1.4). |
| `editorial_lead_in_style` | `enabled` (muted paragraph w/ primary-ink `<strong>` lead-in — `10-web-editorial-landing.md` §3.4) \| `disabled` | Signature scannability pattern for product pages and onboarding. |

---

### Section E: Shape Language, Geometry & Density Bias

**Why it belongs:** Corner curvature and whitespace density are subtle, subconscious signals of product character—soft/inviting vs. precision/instrument—that must still obey Apple's Concentricity math and hit-target floors.

| Field | Allowed Values / Format | HIG Guardrail & Notes |
| :--- | :--- | :--- |
| `corner_temperament` | • `capsule-soft` (pill buttons `999px`, `28–32px` sheets/bento, `20–24px` cards)<br>• `apple-squircle` (OS 26 balanced: `28–32px` sheets, `18–20px` cards/grouped, `12px` controls, `999px` glass pills)<br>• `crisp-technical` (`14–16px` modals, `10–12px` panels, `6–8px` inputs/buttons)<br>• `editorial-subtle` (`20–24px` sheets, `12–16px` cards, `8–10px` controls, `0px` raw book/photo frames) | Determines geometric personality across every container. |
| `concentric_formula_params` | `R_sheet`, `R_popover`, `R_card`, `R_control`, `R_min` (`4px` technical / `8px` standard / `10px` soft), `default_container_inset` (`8px` / `12px` / `16px`) | **Formula invariant:** $R_{\text{inner}} = \max(R_{\text{min}}, R_{\text{outer}} - d_{\text{inset}})$ (`03-layout-spacing-geometry.md` §6.2, `11-web-app-responsive-hig.md` §3.4). |
| `density_bias` | • `airy-calm` (generous padding, `52–56px` mobile rows, `36–40px` desktop rows, wide section breathing room)<br>• `balanced-hig` (standard HIG: `44–48px` mobile rows, `32–36px` desktop rows)<br>• `compact-pro` (`44px` mobile floor preserved; `28–32px` desktop rows, tight `8–12px` panel padding) | **Hard floors:** Touch hit target never `< 44×44px` default (`28px` secondary min); Desktop pointer never `< 28×28px` default (`20px` min); `12px` bezeled / `24px` borderless control gaps (`03-layout-spacing-geometry.md` §5). |
| `container_max_widths` | `sidebar_width` (`220–280px`), `inspector_width` (`260–340px`), `reading_canvas_max` (`640–760px`), `app_content_max` (`1080–1280px`), `landing_editorial_max` (`980px`), `landing_wide_max` (`1260px`) | Ensures ultrawide monitors (`1920px+`) stay balanced and readable. |
| `default_list_style` | `insetGrouped` \| `plain` \| `sidebar` \| `borderless-editorial` \| `compact-table` | Plus explicit responsive morph rule (e.g., `insetGrouped` on mobile → `compact-table` or `borderless-editorial` on desktop). |

---

### Section F: Iconography, Imagery & Visual Craft

**Why it belongs:** Mixing sharp `2px` geometric icons with soft editorial serifs—or leaving un-scrimmed bright photos under white text—instantly breaks craft.

| Field | Allowed Values / Format | HIG Guardrail & Notes |
| :--- | :--- | :--- |
| `icon_library` | `sf-symbols` *(native Apple)* \| `lucide` \| `phosphor` \| `heroicons` \| `custom-svg-set` | Never use SF Symbols inside app icons or brand logos (`05-icons-symbols-media.md` §1.1). |
| `icon_stroke_and_geometry` | `stroke_width` (`1.5px` refined / `1.75px` balanced / `2px` crisp), `linecap`/`linejoin` (`round` vs. `square`), `optical_size_scale` (`small` \| `medium` \| `large`) | Must match adjacent typography weight and corner temperament (`05-icons-symbols-media.md` §1.5, §2.2). |
| `icon_selection_convention` | `filled-selected-outlined-unselected` *(HIG iOS tab bar idiom)* \| `weight-bump-plus-accent` \| `accent-tint-only` | Standardize across tabs, toggles, and bookmark/favorite controls (`05-icons-symbols-media.md` §1.6, §2.2). |
| `icon_color_rendering_mode` | `monochrome` \| `hierarchical` \| `palette` \| `multicolor-semantic-only` | Hierarchical adds subtle Apple-native depth without rainbow clutter (`05-icons-symbols-media.md` §1.2). |
| `imagery_and_avatar_framing` | `avatar_shape` (`circle` \| `squircle-concentric`), `media_aspect_ratios` (`16:9`, `4:3`, `3:2`, `1:1`), `media_corner_radius` (`concentric` \| `0px-editorial-bleed`) | Keep imagery crisp and proportional across responsive breakpoints. |
| `image_scrim_and_dark_mode_policy` | `bright_media_dimming_scrim: rgba(0,0,0,0.35)` *(HIG floor)*, `text_overlay_gradient_scrim`, `dark_mode_white_image_softening` (`brightness(0.92)` or dedicated dark asset) | Prevents glaring white images in Dark Mode (`04-color-darkmode-materials.md` §2.2) and guarantees text legibility over user photos (`04-color-darkmode-materials.md` §3.3). |
| `empty_state_and_illustration_style` | `minimal-sf-symbol-only` \| `subtle-editorial-line-art` \| `warm-duotone-spot` \| `text-only-calm` | Never put persistent critical info in empty states; always pair with clear next-step CTA (`02-typography-writing-rtl.md` §2.2); mark decorative art `aria-hidden` / `accessibilityHidden` (`09-motion-a11y-genai-system.md` §4). |

---

### Section G: Motion, Tactility & Sensory Feedback

**Why it belongs:** Motion, haptics, and audio determine whether an app feels *serene*, *instrument-grade*, or *playful*. Leaving motion unspecified causes agents to spray random `duration-300 ease-in-out` or bouncy gimmicks everywhere.

| Field | Allowed Values / Format | HIG Guardrail & Notes |
| :--- | :--- | :--- |
| `motion_temperament` | • `calm-fluid` (SwiftUI `.smooth(duration: 0.35)` / CSS `cubic-bezier(0.28, 0.11, 0.32, 1)`, zero overshoot)<br>• `snappy-crisp` (SwiftUI `.snappy(duration: 0.25)` / `response: 0.28, damping: 0.85` / CSS `cubic-bezier(0.2, 0.9, 0.3, 1)`)<br>• `expressive-spring` (SwiftUI `.bouncy(duration: 0.38)` / `response: 0.4, damping: 0.72` — reserved for celebratory moments, never repetitive controls!)<br>• `minimal-instant` (`100–160ms` critically damped `cubic-bezier(0.25, 0.1, 0.25, 1)`, near-zero travel) | All animations MUST remain interruptible, velocity-preserving, and gesture-faithful (`09-motion-a11y-genai-system.md` §1). |
| `duration_scale_ms` | `instant` (`80–120ms` press/hover), `fast` (`150–200ms` menus/toggles), `standard` (`240–320ms` sheets/panels), `deliberate` (`400–600ms` landing reveals only) | High-frequency interactions MUST stay in `instant`/`fast` so users never wait (`09-motion-a11y-genai-system.md` §1). |
| `transition_style` | `page_transition` (`ios-push-slide` \| `subtle-crossfade` \| `zoom-hero`), `sheet_transition` (`spring-detent-rise`), `glass_morph` (`matchedGeometry` \| `materialize`) | Pointer input automatically uses more subdued motion than direct touch (`09-motion-a11y-genai-system.md` §1). |
| `reduce_motion_override` | Explicit binding to **Apple's 5 Rules**: tighten springs (`bounce: 0`), 1:1 gesture tracking, remove z-depth animations, replace x/y/z travel with `150ms` opacity cross-fade, disable blur animations & auto-playing video/carousels. | **Invariant** (`09-motion-a11y-genai-system.md` §1, `10-web-editorial-landing.md` §7.3, `11-web-app-responsive-hig.md` §3.5). |
| `haptics_policy` | `none` \| `restrained` *(recommended: confirmation, selection ticks, error only)* \| `rich` *(tactile creative/journaling/game moments)* | Map strictly to semantic system patterns (`success`, `warning`, `error`, `impact`, `selection`); short & discrete; user-mutable; never disrupt mic/camera (`09-motion-a11y-genai-system.md` §2). |
| `audio_sfx_policy` | `none` \| `subtle-ui-chimes` \| `ambient-soundscape` \| `explicit-event-tags` (e.g., `<sfx: …>` playback that mutates zero state) | Always respect device silent switch, audio session etiquette, and provide an immediate mute control (`09-motion-a11y-genai-system.md` §10). |

---

### Section H: Voice, Microcopy & AI Presence

**Why it belongs:** Apple HIG states *"The words you choose within your app are an essential part of its user experience"* (`02-typography-writing-rtl.md` Part 2). And for modern AI-assisted products, Apple’s June 2026 `generative-ai` HIG adds explicit rules for disclosure, streaming latency, and user control (`09-motion-a11y-genai-system.md` §5).

| Field | Allowed Values / Format | HIG Guardrail & Notes |
| :--- | :--- | :--- |
| `voice_attributes` | 3–4 voice traits (e.g., `quiet, respectful, literary, direct` vs. `crisp, capable, dry, concise`) | Voice stays constant; **tone** shifts appropriately for normal vs. celebratory vs. error states (`02-typography-writing-rtl.md` §2.1). |
| `capitalization_policy` | `hig-standard` *(Title Case for buttons/menus/section headers/tabs/columns; Sentence Case for body/tooltips/alerts-as-sentences)* \| `sentence-case-relaxed-for-headlines` | Must remain 100% consistent per component class; **never forced ALL CAPS section headers** (`01-principles-and-platforms.md` §2.3, `02-typography-writing-rtl.md` §2.3). |
| `button_and_alert_verb_style` | Concrete verb examples + strict trailing `…` rule when additional input is required | **Invariant:** Explicit 1–2 word action verbs on alerts; **never "Yes"/"No"**; **"OK" only on purely informational alerts** (`02-typography-writing-rtl.md` §2.3, `07-lists-sheets-modality.md` §12). |
| `error_and_empty_state_tone` | Example templates for empty state + inline validation + recovery error | Blameless, specific, actionable, adjacent to problem; zero `"Oops!"`, `"Uh-oh"`, `"Invalid input"`, or raw error codes; avoid ambiguous `"we"` (`02-typography-writing-rtl.md` §2.2). |
| `possessive_pronoun_stance` | `omit-by-default` *(HIG recommended: "Stories", not "Your Stories")* \| `consistent-your` \| `consistent-my` | Never mix *My* and *Your* for the same person (`02-typography-writing-rtl.md` §2.2). |
| `terminology_glossary` | Canonical domain noun table (`Preferred Term` vs. `Forbidden / Legacy Term`, e.g., *Story* not *Chat*, *Scene* not *Thread*, *Branch* not *Fork*) | Prevents vocabulary drift across screens, docs, and AI-generated PRs (`02-typography-writing-rtl.md` §2.1). |
| `generative_ai_profile` *(if applicable)* | • `ai_role`: `none` \| `complementary-assist` \| `core-collaborator`<br>• `disclosure_treatment`: badge/label spec (non-deceptive)<br>• `streaming_progress_phrases`: concrete, domain-specific progress copy (never `"Processing..."`)<br>• `control_affordances`: placement of `Stop`, `Retry / Swipe`, `Edit`, `Undo / Revert`<br>• `privacy_and_model_disclosure`: local/on-device vs. server-transmitted indicator<br>• `attribution_and_feedback_tone`: factual, voluntary, non-intrusive | Enforces June 2026 `generative-ai` HIG (`09-motion-a11y-genai-system.md` §5): zero anthropomorphic deception, explicit confirmation before destructive/irreversible actions, non-AI fallback when complementary. |

---

### Section I: Platform-Specific Overrides & Shell Integration

**Why it belongs:** A cohesive product does *not* clone a mobile tab bar onto macOS or shrink a 3-column desktop IDE onto a 375px phone (`11-web-app-responsive-hig.md` §1). Section I records intentional form-factor and hybrid-shell decisions so multi-platform engineering stays clean.

| Sub-Block | Concrete Fields to Configure | HIG / Engineering Guardrail |
| :--- | :--- | :--- |
| **I.1 Mobile Touch (`compact` / iOS / Android)** | Bottom chrome (`floating-liquid-glass-tab-bar` \| `floating-composer-dock` \| `single-screen-canvas`), `tab_bar_minimize_on_scroll` (`true`/`false`), trailing semantic Search pill (`true`/`false`), default sheet detents (`medium` + `large`), Android 15+ inset bridge & hardware Back stack priority order. | `≤ 5` tabs; `44×44px` hit targets; `≥ 16px` inputs; `100dvh`; `viewport-fit=cover` + `env(safe-area-inset-*)`; swipe-back + row-swipe actions (`11-web-app-responsive-hig.md` §2, §4.5). |
| **I.2 Tablet Hybrid (`regular` touch / iPadOS)** | Top Tabs ↔ Sidebar-Adaptable threshold (`sidebarAdaptable`), Split View column budget (`2-col` \| `3-col`), Pointer hover lift effect, Apple Pencil support, leading window-controls clearance. | Keep `44×44px` touch ergonomics even with trackpad attached; never block leading toolbar buttons under windowed controls (`01-principles-and-platforms.md` §4.2, `11-web-app-responsive-hig.md` §1.3). |
| **I.3 Desktop Pointer+Keyboard (macOS / Windows / Desktop Web)** | Window titlebar style (`hiddenInset` + `78px` macOS traffic-light clearance vs. Windows `titleBarOverlay` `138px` trailing), sidebar vibrancy (`NSVisualEffectView` / Windows Mica), inactive-window dimming class (`[data-window-active="false"]`), Command Palette shortcut (`⌘K` / `Ctrl+K`), native Menu Bar custom menus (inserted between `View` and `Window`), Inspector default state. | Expose all commands in Menu Bar; dim unavailable items (never hide); `-webkit-app-region: no-drag` on all interactive titlebar children; never place critical actions at bottom window edge; normalize `⌘` vs. `Ctrl` (`06-navigation-chrome-menus.md` §8, `11-web-app-responsive-hig.md` §4.4). |
| **I.4 Web / Safari 26 & PWA** | Root `<html>`/`<body>` surface sync, floating inset chrome offset (avoids Safari 26 double-bar stack & `backdrop-filter` edge-sampling bug), `display-mode: standalone` header adjustment, `visualViewport` keyboard offset hook. | Never `user-scalable=no`; never fake JS branded splash screens (`11-web-app-responsive-hig.md` §4.1–4.3). |
| **I.5 Editorial Landing Page *(if `surface_scope` includes landing)*** | Story band alternation sequence (`light-first` vs. `pro-dark-first`), sticky local product ribbon (`enabled`/`disabled`), Bento grid cadence + `+` modal drawers, hero gradient headline policy (`none` \| `dark-hero-1-to-3-words-only`), footer column count (`3–5` collapsing to mobile accordion). | Max 2 CTAs per section; `120–180px` desktop section rhythm; mandatory Play/Pause controls; zero scroll-jacking (`10-web-editorial-landing.md`). |

---

### Section J: Technical Token Binding (Codebase Bridge)

**Why it belongs:** The #1 failure mode of design specs in real repositories is **spec-code drift**—the design profile describes beautiful tokens, and then an agent invents fresh CSS variables or Tailwind arbitrary hex values instead of wiring into the repo's real token architecture. Section J binds Layer 2 directly to the repository.

| Field | Format / Example | Purpose |
| :--- | :--- | :--- |
| `token_format_and_source_of_truth` | `w3c-dtcg-json` \| `css-custom-properties` \| `tailwind-v4-theme` \| `swiftui-asset-catalog` \| `style-dictionary` | Tells the agent which format is canonical so it never duplicates sources of truth. |
| `token_file_paths` | Exact repo-relative paths:<br>• Primitives: `packages/ui/src/tokens/primitives.css`<br>• Semantics (Light/Dark/HC): `packages/ui/src/tokens/semantic.css`<br>• Tailwind mapping: `packages/ui/src/styles/theme.css`<br>• Native/Asset Catalog (if any): `ios/App/Assets.xcassets` | Agent reads these files before writing a single class or style rule. |
| `component_primitives_paths` | Exact paths to existing Button, Sheet, Modal, Popover, Sidebar, List, Input, Icon primitives | Prevents reinventing one-off components when tokenized primitives already exist. |
| `theme_and_a11y_hooks` | Exact DOM/platform selectors:<br>• Dark Mode: `@media (prefers-color-scheme: dark)` + `[data-theme="dark"]` (if canvas theme)<br>• Reduce Transparency: `@media (prefers-reduced-transparency: reduce), [data-reduced-transparency="true"]`<br>• Increase Contrast: `@media (prefers-contrast: more), [data-contrast="more"]`<br>• Inactive Desktop Window: `[data-window-active="false"]` | Guarantees every new component hooks into the project's exact runtime accessibility and window-state attributes. |
| `token_aliasing_rule` | `strict-downward-only` (Components → Semantic → Primitive; zero raw hex/px literals in component CSS/TSX except 1px hairlines or documented layout geometry) | Enforces W3C DTCG multi-brand invariant in PR reviews and linters. |
| `verification_commands` | Exact build/lint/test/storybook/visual-QA commands for the repo (e.g., `pnpm verify`, `pnpm dev` mobile 375px + desktop 1440px inspection) | Closes the feedback loop so changes are verified in the real app. |

---

## 5. Preset Archetype Profiles (4 Complete Reference Fills)

To demonstrate how the **exact same 10-section template** yields four radically different, deeply authentic products—all 100% cohesive with Apple HIG—here are four concrete reference fills.

---

### Preset 1: Calm Frosted-Glass Literary / Roleplay App
*(Inspiration: Apple Books + Apple Journal + Apple Notes + Craft — calm local-first narrative companion)*

```yaml
# Section A — Archetype & Atmosphere
product_name: "Hearthside Stories" # illustrative
surface_scope: app
target_platforms: [web-responsive, ios-capacitor, android-capacitor, macos-electron]
archetype: calm-editorial-reading
atmosphere_axes: [calm, warm, literary, intimate, unhurried]
explicit_anti_archetypes:
  - "Not a SaaS analytics dashboard or metric-card grid"
  - "Not a generic chat-bot app with neon bubbles or 'Assistant' branding"
  - "Not an aggressive dark-mode gamer HUD"
reference_benchmarks:
  - "Apple Books: centered prose measure, paper warmth, unobtrusive reading controls"
  - "Apple Journal: calm emotional whitespace, soft tonal separation"
  - "Things 3: disciplined single-sheet modality and crisp micro-restraint"
non_negotiable_product_rules:
  - "Local-first: zero login banners, zero cloud-sync nag bars"
  - "Story prose occupies >= 75% of desktop canvas when inspector is collapsed"

# Section B — Surfaces, Materials & Depth
chrome_material_primary: frosted-blur
chrome_material_variant: regular
blur_calibration: { blur_px: 22, saturate_pct: 165, small_chrome_opacity: 0.78, large_chrome_opacity: 0.88 }
content_layer_surface_model: paper-warm-flat
separation_strategy: { primary: tonal-surface-shift, secondary: whitespace-only }
light_mode_canvas_tint: "#FAF8F5" # warm linen paper
dark_mode_depth_strategy: warm-espresso # Base #141312 -> Elevated #1E1C1A -> Raised #292623
appearance_mode_policy: system-auto-plus-canvas-paper-theme
scroll_edge_effect: soft
sidebar_background_extension: enabled-for-hero-media
reduce_transparency_fallback: { light: "#F4F1EC", dark: "#1E1C1A", border_light: "#D8D2C8", border_dark: "#3A3631" }

# Section C — Color Architecture & Neutral Temperature
neutral_temperature: warm-stone # OKLCH C: 0.012, H: 75°
brand_accent:
  name: "Burnished Terracotta"
  light: "#B84A27"      # >= 5.1:1 on #FAF8F5, white fg >= 4.9:1
  dark: "#E27652"       # >= 5.6:1 on #141312, dark fg #141312 >= 5.6:1
  hc_light: "#8F3214"   # >= 7.8:1
  hc_dark: "#F49A7A"    # >= 8.2:1
secondary_palette: inherit-apple-12-system-colors # muted for character tags only
semantic_status_policy: inherit-apple-system-status
color_placement_discipline: content-layer-first # character portraits & scene art bring color; chrome stays neutral warm stone
surface_token_map:
  light: { bg_1: "#FAF8F5", bg_2: "#F2EFE9", bg_3: "#FFFFFF", label_1: "#1E1B18", label_2: "#5E5850", sep: "rgba(30,27,24,0.10)" }
  dark_base: { bg_1: "#141312", bg_2: "#1D1B1A", bg_3: "#272422", label_1: "#F3EFEA", label_2: "#A8A097", sep: "rgba(243,239,234,0.11)" }
  dark_elevated: { bg_1: "#1E1C1A", bg_2: "#282522", bg_3: "#332F2B" }

# Section D — Typography & Reading Ergonomics
font_ui_chrome: '-apple-system, BlinkMacSystemFont, "SF Pro Text", "Inter", system-ui, sans-serif'
font_content_prose: '"Newsreader", "New York", Georgia, serif'
font_display_marketing: '"Newsreader", "New York", Georgia, serif'
font_monospace_data: 'ui-monospace, "SF Mono", monospace'
weight_policy: { body: 400, heading: 600, emphasized_inline: 600, weight_floor: 400 }
optical_tracking_strategy: apple-sf-optical-table # prose serif stays at 0em
reading_measure: { prose_max_width: "64ch", desktop_inline_padding: "40px", mobile_inline_padding: "20px" }
prose_rhythm: { line_height: 1.68, paragraph_spacing: "0.95em", first_line_indent: "0" }
numeral_style: { ui_and_counters: tabular-nums, prose: oldstyle-nums }
custom_font_a11y_parity: { dynamic_type: rem-fluid-200pct, bold_text_step: "+100" }

# Section E — Shape & Density
corner_temperament: editorial-subtle
concentric_formula_params: { R_sheet: 24, R_popover: 18, R_card: 16, R_control: 10, R_min: 6, inset: 10 }
density_bias: airy-calm # 48–52px mobile rows, 36px desktop sidebar rows, >= 44px touch targets
container_max_widths: { sidebar: 260, inspector: 300, reading_canvas: 680 }
default_list_style: borderless-editorial # insetGrouped for Settings sheets

# Section F — Iconography & Media
icon_library: lucide # SF Symbols on native iOS/macOS views
icon_stroke_and_geometry: { stroke_width: "1.5px", linecap: round, scale: medium }
icon_selection_convention: filled-selected-outlined-unselected
icon_color_rendering_mode: monochrome
imagery_and_avatar_framing: { avatar_shape: squircle-concentric, scene_aspect: "16:9", dark_white_softening: "brightness(0.9)" }
empty_state_style: text-only-calm

# Section G — Motion, Haptics & Audio
motion_temperament: calm-fluid # SwiftUI .smooth(0.34) / CSS cubic-bezier(0.28, 0.11, 0.32, 1)
duration_scale_ms: { instant: 110, fast: 190, standard: 320, deliberate: 450 }
transition_style: { page: subtle-crossfade, sheet: spring-detent-rise, branch_swipe: 1:1-gesture-tracked }
haptics_policy: restrained # branch swipe selection tick, save confirmation only
audio_sfx_policy: explicit-event-tags # <sfx: …> non-mutating sound cues + instant global mute toggle

# Section H — Voice, Microcopy & AI Presence
voice_attributes: [quiet, literary, respectful, unhurried]
capitalization_policy: hig-standard
possessive_pronoun_stance: omit-by-default # "Library", "Characters", "World Notes"
terminology_glossary:
  preferred_vs_forbidden: { Story: Chat, Scene: Thread, Branch: Fork, Character: Bot, Continue: Prompt }
generative_ai_profile:
  ai_role: core-collaborator
  disclosure_treatment: "Subtle 'AI-assisted story' indicator in story info; never pretends a human wrote replies"
  streaming_progress_phrases: ["Writing the next beat…", "Weaving scene details…"]
  control_affordances: "Inline unobtrusive Stop, Regenerate (swipe branch), Edit, Rewind to here"
  privacy_and_model_disclosure: "Explicit Local Model vs. Provider API badge in composer settings; key encrypted on device"

# Section I & J — Platform Overrides & Codebase Bridge
platform_overrides:
  mobile: { chrome: floating-composer-dock, tab_bar_minimize_on_scroll: true, android_back_order: [alert, sheet, inspector, story-list, exit] }
  desktop: { titlebar: hiddenInset-78px, sidebar_vibrancy: true, inspector_default: collapsed, shortcut_palette: "⌘K / Ctrl+K" }
codebase_bridge:
  token_format: css-custom-properties
  files: { primitives: "packages/ui/src/tokens/primitives.css", semantic: "packages/ui/src/tokens/semantic.css" }
  a11y_hooks: { dark: "prefers-color-scheme: dark", reduce_transparency: "[data-reduced-transparency='true']" }
```

---

### Preset 2: Crisp Liquid-Glass Productivity Tool
*(Inspiration: Things 3 + Craft + Apple Reminders OS 26)*

```yaml
# Section A — Archetype & Atmosphere
product_name: "Clearline Tasks"
surface_scope: app
target_platforms: [ios-native, ipados, macos-native, web-responsive]
archetype: crisp-productivity
atmosphere_axes: [crisp, meticulous, calm, responsive, effortless]
explicit_anti_archetypes: ["Not a Jira enterprise form maze", "Not a gamified confetti-popping habit tracker"]
reference_benchmarks: ["Things 3: surgical typography hierarchy & Quick Entry", "OS 26 Reminders: Liquid Glass chrome restraint"]

# Section B — Surfaces, Materials & Depth
chrome_material_primary: liquid-glass
chrome_material_variant: regular
blur_calibration: { blur_px: 24, saturate_pct: 180, small_chrome_opacity: 0.72, large_chrome_opacity: 0.86 }
content_layer_surface_model: tonal-grouped
separation_strategy: { primary: tonal-surface-shift, secondary: hairline-border }
light_mode_canvas_tint: "#FFFFFF"
dark_mode_depth_strategy: elevated-charcoal # Base #000000 / #121214 -> Elevated #1C1C1E -> Raised #2C2C2E
appearance_mode_policy: system-auto
scroll_edge_effect: automatic
sidebar_background_extension: disabled
reduce_transparency_fallback: { light: "#F7F7FA", dark: "#242428", border_light: "#C6C6C8", border_dark: "#48484A" }

# Section C — Color Architecture
neutral_temperature: neutral-apple # Apple systemGray 1–6 ramp
brand_accent:
  name: "Signal Blue"
  light: "#007AFF"      # / OS 26 #0088FF
  dark: "#0A84FF"       # / OS 26 #0091FF
  hc_light: "#0040DD"   # / #1E6EF4
  hc_dark: "#5CB8FF"
secondary_palette: inherit-apple-12-system-colors # project/tag semantic icons
semantic_status_policy: inherit-apple-system-status
color_placement_discipline: sparse-primary-cta-only # max 1 prominent tinted Done/New Task pill; neutral glass elsewhere

# Section D — Typography
font_ui_chrome: '-apple-system, BlinkMacSystemFont, "SF Pro Text", sans-serif'
font_content_prose: '-apple-system, BlinkMacSystemFont, "SF Pro Text", sans-serif'
font_display_marketing: '-apple-system, BlinkMacSystemFont, "SF Pro Display", sans-serif'
font_monospace_data: 'ui-monospace, "SF Mono", monospace'
weight_policy: { body: 400, heading: 600, emphasized_inline: 600, weight_floor: 400 }
optical_tracking_strategy: apple-sf-optical-table
reading_measure: { prose_max_width: "65ch" }
prose_rhythm: { line_height: 1.45, paragraph_spacing: "0.75em" }
numeral_style: { ui_and_counters: tabular-nums, prose: tabular-nums } # dates, counts, deadlines always align

# Section E — Shape & Density
corner_temperament: apple-squircle
concentric_formula_params: { R_sheet: 32, R_popover: 24, R_card: 20, R_control: 12, R_min: 8, inset: 12 }
density_bias: balanced-hig # 44–48px mobile, 32–34px desktop
container_max_widths: { sidebar: 240, inspector: 280, app_content: 920 }
default_list_style: insetGrouped # mobile; plain w/ subtle hover highlight on macOS

# Section F — Iconography & Media
icon_library: sf-symbols
icon_stroke_and_geometry: { stroke_width: "matches-sf-text", scale: medium }
icon_selection_convention: filled-selected-outlined-unselected
icon_color_rendering_mode: hierarchical # fixed-color sidebar project icons obey macOS Graphite rule
empty_state_style: minimal-sf-symbol-only

# Section G — Motion, Haptics & Audio
motion_temperament: snappy-crisp # SwiftUI .snappy(duration: 0.25) / CSS cubic-bezier(0.2, 0.9, 0.3, 1)
duration_scale_ms: { instant: 90, fast: 160, standard: 260, deliberate: 360 }
transition_style: { page: ios-push-slide, sheet: spring-detent-rise, glass_morph: matchedGeometry }
haptics_policy: restrained # task checkoff impact(light) + deadline warning + picker selection
audio_sfx_policy: none

# Section H — Voice, Microcopy & AI Presence
voice_attributes: [clear, direct, calm, economical]
capitalization_policy: hig-standard
possessive_pronoun_stance: omit-by-default # "Today", "Upcoming", "Inbox"
terminology_glossary: { preferred_vs_forbidden: { Task: Ticket, Project: Workspace, Logbook: History } }
generative_ai_profile: { ai_role: none }

# Section I & J — Platform Overrides & Bridge
platform_overrides:
  mobile: { chrome: floating-liquid-glass-tab-bar, tab_bar_minimize_on_scroll: true, trailing_search_pill: true }
  tablet: { sidebar_adaptable: true, apple_pencil_scribble: true }
  desktop: { titlebar: hiddenInset-78px, native_menu_bar_parity: true, quick_entry_shortcut: "⌃⌥Space" }
codebase_bridge: { token_format: swiftui-asset-catalog, files: { assets: "Shared/Assets.xcassets", web_css: "web/src/tokens.css" } }
```

---

### Preset 3: Warm Editorial Marketing Landing Page
*(Inspiration: Apple.com SiteKit rhythm + warm humanist brand personality)*

```yaml
# Section A — Archetype & Atmosphere
product_name: "Solstice Studio (Product Launch Site)"
surface_scope: marketing-landing
target_platforms: [web-responsive]
archetype: marketing-editorial
atmosphere_axes: [cinematic, warm, confident, spacious, editorial]
explicit_anti_archetypes:
  - "Not a noisy SaaS template with floating badge clouds, 4-CTA heroes, or pulsing chat widgets"
  - "Not heavy drop-shadow card walls"
reference_benchmarks: ["Apple.com SiteKit: 980px/1260px cadence, Bento + '+' Modal Drawer, 1–2 CTAs/section"]

# Section B — Surfaces, Materials & Depth
chrome_material_primary: frosted-blur # globalnav 44px + sticky localnav 52px + floating carousel capsule
chrome_material_variant: regular
blur_calibration: { blur_px: 20, saturate_pct: 180, small_chrome_opacity: 0.82, large_chrome_opacity: 0.92 }
content_layer_surface_model: matte-solid
separation_strategy: { primary: tonal-surface-shift, secondary: hairline-border } # alternating story bands
light_mode_canvas_tint: "#FCFBF9" # warm white alternating with #F4F1EC
dark_mode_depth_strategy: warm-espresso # hero dark story band #0E0D0C alternating with #1A1816 Bento tiles
appearance_mode_policy: system-auto # per-band .theme-light / .theme-dark choreography
scroll_edge_effect: hard # 1px hairline appears when localnav pins to top: 0
reduce_transparency_fallback: { light: "#FCFBF9", dark: "#161514", border_light: "#D8D3CA", border_dark: "#423E39" }

# Section C — Color Architecture
neutral_temperature: warm-stone # OKLCH C: 0.008, H: 70°
brand_accent:
  name: "Editorial Cobalt"
  light: "#0A5AD4"      # Primary pill CTA w/ #FFFFFF text (>= 5.9:1)
  dark: "#4A9EFF"       # Dark inline link (>= 6.7:1 on #0E0D0C)
  hc_light: "#063D94"
  hc_dark: "#85C0FF"
color_placement_discipline: content-layer-first # 90% color comes from studio photography; max 1 primary pill + 1 chevron link

# Section D — Typography
font_ui_chrome: '-apple-system, BlinkMacSystemFont, "SF Pro Text", "Inter", sans-serif'
font_content_prose: '-apple-system, BlinkMacSystemFont, "SF Pro Text", "Inter", sans-serif'
font_display_marketing: '"Instrument Serif", "New York", Georgia, serif' # paired w/ SF Pro Display for numeric specs
font_monospace_data: 'ui-monospace, "SF Mono", monospace'
weight_policy: { body: 400, heading: 600, emphasized_inline: 600, weight_floor: 400 }
optical_tracking_strategy: custom-font-tracking-curve # Display >= 48px: -0.02em; Body 17px: -0.015em
reading_measure: { prose_max_width: "60ch" }
prose_rhythm: { line_height: 1.48, paragraph_spacing: "0.8em" }
editorial_lead_in_style: enabled # muted #6B665F paragraph w/ #1B1917 <strong> lead-in phrases

# Section E — Shape & Density
corner_temperament: capsule-soft
concentric_formula_params: { R_sheet: 28, R_card: 28, R_card_mobile: 22, R_control: 980, R_min: 10, inset: 16 }
density_bias: airy-calm # 140px desktop / 96px tablet / 68px mobile section vertical padding
container_max_widths: { landing_editorial: 980, globalnav: 1024, landing_wide: 1260 }
default_list_style: plain

# Section F — Iconography & Media
icon_library: lucide
icon_stroke_and_geometry: { stroke_width: "1.5px", linecap: round, scale: medium }
imagery_and_avatar_framing: { bento_bleed: true, bright_media_scrim: "linear-gradient(to bottom, rgba(0,0,0,0.42), transparent 45%)" }

# Section G — Motion, Haptics & Audio
motion_temperament: calm-fluid # cubic-bezier(0.28, 0.11, 0.32, 1), 600–750ms scroll fade-ups (24px translateY)
duration_scale_ms: { instant: 160, fast: 240, standard: 360, deliberate: 700 }
transition_style: { carousel_dotnav: timed-pill-morph, modal_drawer: fade-scale-0.96-to-1 }
reduce_motion_override: "Collapse sticky scroll scenes to static vertical flow; pause looping ambient video on crisp poster"
haptics_policy: none
audio_sfx_policy: none

# Section H — Voice & Copy
voice_attributes: [poetic-yet-concrete, restrained, confident, zero-hype]
capitalization_policy: sentence-case-relaxed-for-headlines
button_and_alert_verb_style: "Short CTAs: 'Download for Mac', 'Learn more >', 'Watch the film >'"
generative_ai_profile: { ai_role: none }

# Section I & J — Platform & Bridge
platform_overrides:
  landing: { band_rhythm: [dark-hero, light-alt-bento, light-white-story, dark-craft, light-alt-compare, light-alt-footer], sticky_localnav: true, bento_plus_modals: true, footer_columns: 4 }
codebase_bridge: { token_format: tailwind-v4-theme, files: { tokens: "apps/site/src/styles/tokens.css" } }
```

---

### Preset 4: Dense Dark Pro-Tool / IDE
*(Inspiration: Linear + Raycast + Xcode + Final Cut Pro)*

```yaml
# Section A — Archetype & Atmosphere
product_name: "Forge Trace"
surface_scope: app
target_platforms: [macos-tauri, windows-tauri, web-responsive]
archetype: dense-pro-tool
atmosphere_axes: [engineered, surgical, instantaneous, quiet-power, high-signal]
explicit_anti_archetypes: ["Not airy marketing cards wasting vertical rows", "Not bouncy toy springs"]
reference_benchmarks: ["Linear: LCH dark surface ladder & 0.06 hairlines", "Raycast: speed as material", "Xcode: 3-col + Inspector precision"]

# Section B — Surfaces, Materials & Depth
chrome_material_primary: solid-elevated # translucent vibrancy strictly on macOS sidebar & ⌘K Command Palette HUD
chrome_material_variant: regular
blur_calibration: { blur_px: 20, saturate_pct: 140, small_chrome_opacity: 0.84, large_chrome_opacity: 0.90 }
content_layer_surface_model: matte-solid
separation_strategy: { primary: hairline-border, secondary: tonal-surface-shift }
light_mode_canvas_tint: "#FFFFFF" # full Light Mode still supported cleanly (#FFFFFF / #F6F7F9)
dark_mode_depth_strategy: cool-obsidian-lch # Canvas #08090A -> Panel #0F1012 -> Raised #16181C -> Popover #1E2026
appearance_mode_policy: system-auto # defaults dark in dark-first environments, respects OS Auto
scroll_edge_effect: hard # crisp 1px separator beneath pinned table headers
reduce_transparency_fallback: { light: "#F5F6F8", dark: "#16181C", border_light: "#C5C9D1", border_dark: "#3A3E48" }

# Section C — Color Architecture
neutral_temperature: cool-slate # OKLCH C: 0.010, H: 255°
brand_accent:
  name: "Indigo Precision"
  light: "#4F58C9"      # >= 5.5:1 on #FFFFFF
  dark: "#7580F5"       # >= 5.6:1 on #0F1012
  hc_light: "#363FA8"   # >= 8.1:1
  hc_dark: "#A2AAFF"    # >= 9.0:1
secondary_palette: inherit-apple-12-system-colors # priority/build-status icons ALWAYS paired w/ geometric shape
color_placement_discipline: monochrome-chrome-status-only # 95% achromatic chrome; accent strictly on focus rings & primary button

# Section D — Typography
font_ui_chrome: '-apple-system, BlinkMacSystemFont, "Inter Variable", "SF Pro Text", sans-serif' # font-feature-settings: "cv01", "ss03"
font_content_prose: '"Inter Variable", -apple-system, sans-serif'
font_display_marketing: '"Inter Variable", "SF Pro Display", sans-serif'
font_monospace_data: '"Berkeley Mono", "SF Mono", ui-monospace, monospace'
weight_policy: { body: 400, ui_label: 500, heading: 600, weight_floor: 400 }
optical_tracking_strategy: custom-font-tracking-curve # 13px UI: -0.006em; 24px Title: -0.02em
reading_measure: { prose_max_width: "70ch" }
prose_rhythm: { line_height: 1.45, paragraph_spacing: "0.7em" }
numeral_style: { ui_and_counters: tabular-nums, prose: tabular-nums }

# Section E — Shape & Density
corner_temperament: crisp-technical
concentric_formula_params: { R_sheet: 16, R_popover: 12, R_card: 10, R_control: 6, R_min: 4, inset: 6 }
density_bias: compact-pro # 28–32px desktop rows (28px default pointer hit target); auto-expands to 44px on coarse touch!
container_max_widths: { sidebar: 228, inspector: 300, app_content: 1600 }
default_list_style: compact-table

# Section F — Iconography & Media
icon_library: phosphor # Regular 1.5px stroke, Fill for active nav
icon_stroke_and_geometry: { stroke_width: "1.5px", linecap: round, scale: small }
icon_selection_convention: filled-selected-outlined-unselected
icon_color_rendering_mode: monochrome
empty_state_style: minimal-sf-symbol-only # paired w/ keyboard shortcut hint ("Press N to create…")

# Section G — Motion, Haptics & Audio
motion_temperament: minimal-instant # 120–160ms cubic-bezier(0.25, 0.1, 0.25, 1); zero bounce
duration_scale_ms: { instant: 80, fast: 120, standard: 180, deliberate: 240 }
transition_style: { page: instant-swap, sheet: fast-fade-scale, popover: 120ms-opacity-y4 }
haptics_policy: none # Force Touch Alignment snap on macOS timeline scrubbing only
audio_sfx_policy: none

# Section H — Voice, Microcopy & AI Presence
voice_attributes: [terse, technical, factual, blameless]
capitalization_policy: hig-standard
possessive_pronoun_stance: omit-by-default
terminology_glossary: { preferred_vs_forbidden: { Trace: Log-dump, Span: Block, Filter: Query-box } }
generative_ai_profile:
  ai_role: complementary-assist # optional root-cause explanation; full non-AI tool parity
  disclosure_treatment: "Explicit 'AI Analysis' section header + model name"
  streaming_progress_phrases: ["Scanning 14 error spans…", "Comparing stack frames…"]
  control_affordances: "Inline Stop, Copy, Dismiss, Regenerate; never auto-applies code/config edits without explicit Confirm"

# Section I & J — Platform & Bridge
platform_overrides:
  desktop: { titlebar: overlay-78px-macos-138px-win, sidebar_vibrancy: true, inactive_window_dimming: true, keyboard_first: true, command_palette: "⌘K / Ctrl+K" }
  mobile: { auto_hit_target_floor_px: 44, table_to_stacked_list_below_px: 768 }
codebase_bridge: { token_format: w3c-dtcg-json, files: { dtcg: "design/tokens.json", generated_css: "src/styles/tokens.gen.css" } }
```

---

## 6. Automated Profile Validation Rules (Pre-Lock Gate)

Before the Layer 1 Apple-HIG Core Skill locks or generates code from any project's `design-profile.md`, it executes this **22-rule automated audit**. Any **`FAIL`** rule blocks profile lock until corrected; any **`WARN`** rule requires an explicit written justification in the profile.

### 6.1 Hard Blockers (`FAIL` — Profile Cannot Lock)

| Rule ID | Category | Machine-Checkable Assertion | HIG Source |
| :--- | :--- | :--- | :--- |
| **`V-01`** | **Contrast Math (Body/UI)** | Every primary & secondary label color against every assigned canvas/grouped/elevated background achieves **WCAG AA ≥ 4.5:1** (`≤ 17pt`) and **≥ 3.0:1** (`≥ 18pt` or Bold) in **both Light and Dark** modes. | `04-color-darkmode-materials.md` §1.3; `09-motion-a11y-genai-system.md` §3.1 |
| **`V-02`** | **4-Variant Color Completeness** | Every custom brand accent & custom semantic color defines all 4 variants: `light`, `dark`, `hc_light`, `hc_dark` (plus verified `on_accent_fg` contrast `≥ 4.5:1` for each)—even when `appearance_mode_policy` is dark-only. | `04-color-darkmode-materials.md` §1.1 |
| **`V-03`** | **Dark + Increase Contrast Paradox Check** | `hc_dark` foreground/background pairs MUST yield strictly *higher* contrast than default Dark Mode (blocks the HIG-documented trap where naive Dark + Increase Contrast lowers text contrast). | `04-color-darkmode-materials.md` §2.6 |
| **`V-04`** | **Typography Weight Floor** | `body_weight ≥ 400` and `ui_label_weight ≥ 400`. Reject `100` (Ultralight), `200` (Thin), or `300` (Light) on any body or small UI role. | `02-typography-writing-rtl.md` §1.1 |
| **`V-05`** | **Typography Size Floors** | Minimum text tokens obey: `≥ 11pt` (iOS/iPadOS), `≥ 10pt` (macOS), `≥ 12pt` (visionOS/watchOS), `≥ 23pt` (tvOS), and **`≥ 16px`** for mobile web `<input>`/`<textarea>`/`<select>`. | `02-typography-writing-rtl.md` §1.1; `11-web-app-responsive-hig.md` §2.1 |
| **`V-06`** | **Hit-Target & Spacing Floors** | Touch targets `≥ 44×44px` default (`28px` secondary absolute min); Desktop pointer `≥ 28×28px` default (`20px` min); visionOS `≥ 60×60pt` (`60pt` centers); tvOS `≥ 66×66pt`. Spacing `≥ 12pt` bezeled / `≥ 24pt` borderless. | `03-layout-spacing-geometry.md` §5.1–5.2; `09-motion-a11y-genai-system.md` §3.3 |
| **`V-07`** | **No Glass in Content / No Glass-on-Glass** | `content_layer_surface_model` MUST NOT be `liquid-glass`. No profile rule may permit stacking Liquid Glass atop Liquid Glass. | `04-color-darkmode-materials.md` §3.1, §3.8 |
| **`V-08`** | **Clear Glass 35% Dimming Rule** | If `chrome_material_variant == clear-over-media`, a dark dimming scrim of **`≥ 0.35` opacity** over bright media MUST be declared. | `04-color-darkmode-materials.md` §3.3 |
| **`V-09`** | **Mandatory Reduce Transparency & Forced Colors Fallback** | If `chrome_material_primary` uses blur or translucency (`liquid-glass`, `frosted-blur`, `translucent-tinted`), Section B MUST declare explicit opaque Light & Dark fallback surfaces AND Section J MUST bind both `@media (prefers-reduced-transparency: reduce)` and a DOM bridge (`[data-reduced-transparency="true"]`) for Safari/WebKit. | `04-color-darkmode-materials.md` §3.9; `11-web-app-responsive-hig.md` §3.5 |
| **`V-10`** | **Mandatory Reduce Motion Fallback** | Section G MUST preserve Apple's 5 Reduce Motion rules (zero bounce, 1:1 gesture tracking, no z-depth anim, cross-fade replaces spatial travel, no blur anim, pause auto-playing video/carousels). | `09-motion-a11y-genai-system.md` §1; `10-web-editorial-landing.md` §7.3 |
| **`V-11`** | **Prominence & Chrome Budget Caps** | Profile cannot authorize `> 1` `.prominent` CTA per toolbar, `> 2` prominent buttons per view/landing block, `> 3` toolbar groups, `> 5` mobile tabs, `> 2` sidebar levels, persistent nav-bar logos, or branded launch screens. | `04-color-darkmode-materials.md` §5.2; `06-navigation-chrome-menus.md` §1.2; `10-web-editorial-landing.md` §6.1 |
| **`V-12`** | **Concentricity Formula Validity** | `R_sheet ≥ R_card ≥ R_control ≥ R_min ≥ 4px`, and nested surfaces use `max(R_min, R_outer - inset)` (no negative radii or reversed inner > outer nesting). | `03-layout-spacing-geometry.md` §6.2; `11-web-app-responsive-hig.md` §3.4 |
| **`V-13`** | **Dark Mode Base vs. Elevated Luminance Separation** | `dark_elevated.bg_1` MUST be perceptibly lighter than `dark_base.bg_1` (`ΔL* ≥ 4` in OKLCH/Lab) so modal sheets and popovers advance visually in Dark Mode. | `04-color-darkmode-materials.md` §2.3 |
| **`V-14`** | **Color-Only State Prohibition** | Status & selection specs MUST pair color with non-color cues (icon shape, weight, fill variant, or label). | `04-color-darkmode-materials.md` §1.2; `09-motion-a11y-genai-system.md` §3.1 |
| **`V-15`** | **Custom Font Accessibility Parity** | If `font_ui_chrome` or `font_content_prose` is non-system, Section D MUST declare both Dynamic Type (`≥ 200%` reflow) and Bold Text adaptation strategy. | `02-typography-writing-rtl.md` §1.4–1.5 |
| **`V-16`** | **Generative AI Transparency & Safety** | If `ai_role != none`, Section H MUST specify explicit AI disclosure (zero anthropomorphic deception), user Edit/Undo/Retry/Stop controls, server-vs-local data disclosure, and explicit confirmation before destructive actions. | `09-motion-a11y-genai-system.md` §5.1–5.6 |
| **`V-17`** | **Copy & Alert Hygiene** | Profile cannot mandate ALL CAPS section headers, `"Yes"/"No"` confirmation alerts, or `"Click here"` links. | `02-typography-writing-rtl.md` §2.2–2.3; `07-lists-sheets-modality.md` §12 |
| **`V-18`** | **Codebase Token Binding Integrity** | Every file path declared in Section J (`token_file_paths`, `component_primitives_paths`) MUST exist (or be marked `[TO-CREATE]` during greenfield bootstrap) and follow downward-only aliasing (`Component → Semantic → Primitive`). | W3C DTCG §1.1 |

### 6.2 Craft Warnings (`WARN` — Requires Explicit Maintainer Rationale)

| Rule ID | Category | Trigger Condition | Craft Guidance |
| :--- | :--- | :--- | :--- |
| **`W-01`** | **Custom Small-Text 7:1 Target** | Custom foreground/background pair passes 4.5:1 AA but falls below **7:1 AAA** for small (`≤ 14pt`) or long-form reading prose. | Apple `dark-mode` HIG explicitly recommends striving for **7:1** on custom small-text combinations (`04-color-darkmode-materials.md` §1.3). |
| **`W-02`** | **Neutral Chroma Creep** | Structural neutral background/surface tokens exceed `OKLCH C > 0.025`. | Overly tinted neutrals muddy semantic accents and cause eye fatigue during long sessions. |
| **`W-03`** | **Typeface Proliferation** | More than **2 non-monospace typeface families** declared across Sections D. | Apple `typography` HIG warns that excessive typefaces obscure hierarchy (`02-typography-writing-rtl.md` §1.2). |
| **`W-04`** | **Unbounded Reading Measure** | `prose_max_width` exceeds `75ch` (or `760px`) or is omitted on a text-heavy app/landing page. | Lines `> 75ch` cause line-tracking fatigue; keep prose within `55–70ch` (`10-web-editorial-landing.md` §8). |
| **`W-05`** | **Bounce on High-Frequency UI** | `motion_temperament == expressive-spring` applied globally rather than scoped to rare celebratory moments. | Bouncy springs on repetitive taps/navigation violate `09-motion-a11y-genai-system.md` §1 (*Avoid motion on high-frequency interactions*). |
| **`W-06`** | **Custom In-App Light/Dark Chrome Toggle** | `appearance_mode_policy` overrides OS Light/Dark appearance for app chrome rather than scoping theme choice to the reading/document canvas. | Apple `dark-mode` HIG (`04-color-darkmode-materials.md` §2.1) advises respecting systemwide appearance automatically. |

### 6.3 Machine-Verifiable Validation Flow

When the Skill initializes or updates a project's `design-profile.md`, it executes a deterministic 4-step gate before generating any UI:

1. **Schema Completeness Check:** Confirm all 10 sections (`A`–`J`) are populated (or explicitly marked `N/A` with reason, e.g., `ai_role: none` or `landing: N/A`).
2. **Mathematical Audit (`V-01`–`V-06`, `V-12`–`V-13`, `W-01`–`W-02`):** Compute exact relative luminance contrast ratios across all 4 variants, verify Dark Base → Elevated `ΔL*`, verify font/hit-target numeric floors, and evaluate the concentric radius chain $R_{\text{sheet}} \to R_{\text{card}} \to R_{\text{control}} \ge R_{\text{min}}$.
3. **Behavioral & Guardrail Audit (`V-07`–`V-11`, `V-14`–`V-17`, `W-03`–`W-06`):** Check material-layer boundaries, 35% dimming scrim, accessibility fallbacks (Reduce Transparency, Reduce Motion, Forced Colors, Dynamic Type), prominence caps, copy rules, and GenAI safety disclosures.
4. **Repository Grounding Check (`V-18`):** Verify Section J file paths and DOM/framework hooks against the real workspace so subsequent implementation turns read and extend the project's actual design tokens instead of inventing parallel styling systems.
