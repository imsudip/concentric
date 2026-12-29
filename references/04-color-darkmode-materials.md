# Apple Human Interface Guidelines — Reference Report 04: Color, Dark Mode, Materials (Liquid Glass & Vibrancy) & Branding

> **Sources verified live against Apple Developer DocC JSON & HIG (2025–2026 Liquid Glass generation):**
> - HIG: `color` (updated Dec 16, 2025), `dark-mode` (updated Aug 6, 2024), `materials` (updated Sep 9, 2025), `branding` (updated Sep 9, 2026), `accessibility` (contrast & vision sections, updated Jun 9, 2025)
> - Apple Developer Documentation: `Adopting Liquid Glass`, `Applying Liquid Glass to custom views`, `SwiftUI.Glass`, `SwiftUI.GlassEffectContainer`, `SwiftUI.ScrollEdgeEffectStyle`, `SwiftUI.Material`, `UIKit.UIColor` (`UI element colors`, `Standard colors`), `UIKit.UIBlurEffect.Style`, `UIKit.UIGlassEffect`, `AppKit.NSVisualEffectView.Material`, `AppKit.NSVisualEffectView.BlendingMode`, `AppKit.NSGlassEffectView`, `UIWhitePointAdaptivityStyle`

---

## Table of Contents

1. [Color Architecture, Rules & Specifications](#1-color-architecture-rules--specifications)
   - [1.1 Core Color Principles & Best Practices](#11-core-color-principles--best-practices)
   - [1.2 Inclusive Color, Color Blindness & Cultural Semantics](#12-inclusive-color-color-blindness--cultural-semantics)
   - [1.3 Contrast Ratio Standards (WCAG AA, AAA Target & APCA)](#13-contrast-ratio-standards-wcag-aa-aaa-target--apca)
   - [1.4 Color Management, Wide Color (Display P3) & True Tone](#14-color-management-wide-color-display-p3--true-tone)
   - [1.5 Unified System Colors Specification Table (All 12 Colors × 4 Variants)](#15-unified-system-colors-specification-table-all-12-colors--4-variants)
   - [1.6 iOS & iPadOS System Gray Colors Specification Table (All 6 Grays × 4 Variants)](#16-ios--ipados-system-gray-colors-specification-table-all-6-grays--4-variants)
   - [1.7 iOS & iPadOS Dynamic System Semantic Colors (Labels, Backgrounds, Fills, Separators, Links)](#17-ios--ipados-dynamic-system-semantic-colors-labels-backgrounds-fills-separators-links)
   - [1.8 macOS Dynamic System Semantic Colors (Complete 35-Color AppKit Table) & App Accent Colors](#18-macos-dynamic-system-semantic-colors-complete-35-color-appkit-table--app-accent-colors)
   - [1.9 Platform-Specific Color Rules (tvOS, visionOS, watchOS)](#19-platform-specific-color-rules-tvos-visionos-watchos)
2. [Dark Mode Architecture & Rules](#2-dark-mode-architecture--rules)
   - [2.1 System Appearance Compliance & Mode Rules](#21-system-appearance-compliance--mode-rules)
   - [2.2 Dark Mode Color Behavior & Contrast Rules](#22-dark-mode-color-behavior--contrast-rules)
   - [2.3 Base vs. Elevated Surface Levels (iOS & iPadOS)](#23-base-vs-elevated-surface-levels-ios--ipados)
   - [2.4 Icons, SF Symbols, Images & Text in Dark Mode](#24-icons-sf-symbols-images--text-in-dark-mode)
   - [2.5 macOS Desktop Tinting (Graphite Accent)](#25-macos-desktop-tinting-graphite-accent)
   - [2.6 Platform Support & Required Testing Matrix](#26-platform-support--required-testing-matrix)
3. [Liquid Glass — Complete Design & Engineering Specification](#3-liquid-glass--complete-design--engineering-specification)
   - [3.1 Two-Layer Material Architecture (Functional Layer vs. Content Layer)](#31-two-layer-material-architecture-functional-layer-vs-content-layer)
   - [3.2 Optical & Physical Properties](#32-optical--physical-properties)
   - [3.3 Variants: Regular vs. Clear vs. Identity (and the 35% Dimming Rule)](#33-variants-regular-vs-clear-vs-identity-and-the-35-dimming-rule)
   - [3.4 Liquid Glass Color & Tinting Discipline](#34-liquid-glass-color--tinting-discipline)
   - [3.5 Scroll Edge Effects (`ScrollEdgeEffectStyle`: Automatic, Soft, Hard, Hidden)](#35-scroll-edge-effects-scrolledgeeffectstyle-automatic-soft-hard-hidden)
   - [3.6 Background Extension Effect (Sidebars & Inspectors)](#36-background-extension-effect-sidebars--inspectors)
   - [3.7 Custom Liquid Glass Views, `GlassEffectContainer`, Union & Morphing](#37-custom-liquid-glass-views-glasseffectcontainer-union--morphing)
   - [3.8 Anti-Patterns, System Component Adoption & Compatibility](#38-anti-patterns-system-component-adoption--compatibility)
   - [3.9 Accessibility & Display Preference Fallbacks](#39-accessibility--display-preference-fallbacks)
   - [3.10 Cross-Platform Liquid Glass Behavior](#310-cross-platform-liquid-glass-behavior)
4. [Standard Materials & Vibrancy (Content Layer)](#4-standard-materials--vibrancy-content-layer)
   - [4.1 Core Standard Material Rules](#41-core-standard-material-rules)
   - [4.2 SwiftUI `Material` & UIKit `UIBlurEffect.Style` Reference](#42-swiftui-material--uikit-uiblureffectstyle-reference)
   - [4.3 iOS & iPadOS Vibrancy (`UIVibrancyEffectStyle`) Hierarchy & Constraints](#43-ios--ipados-vibrancy-uivibrancyeffectstyle-hierarchy--constraints)
   - [4.4 macOS Standard Materials (`NSVisualEffectView.Material`) & Blending Modes](#44-macos-standard-materials-nsvisualeffectviewmaterial--blending-modes)
   - [4.5 tvOS Standard Materials Matrix](#45-tvos-standard-materials-matrix)
   - [4.6 visionOS Glass Material, Component Thickness & Vibrancy](#46-visionos-glass-material-component-thickness--vibrancy)
   - [4.7 watchOS Modal Materials](#47-watchos-modal-materials)
5. [Branding Guidelines](#5-branding-guidelines)
   - [5.1 Brand Restraint, Accent Color & Liquid Glass Content-Layer Integration](#51-brand-restraint-accent-color--liquid-glass-content-layer-integration)
   - [5.2 Typography, Familiar Patterns, Logos, Launch Screens & Trademarks](#52-typography-familiar-patterns-logos-launch-screens--trademarks)
6. [Master Do / Don't Quick-Reference Checklist](#6-master-do--dont-quick-reference-checklist)

---

## 1. Color Architecture, Rules & Specifications

### 1.1 Core Color Principles & Best Practices

- **Never use the same color to mean different things.** Maintain strict semantic consistency across the entire UI—especially when color communicates status or interactivity. Example: if the brand/accent color indicates an interactive borderless button, never reuse that same or similar hue to style noninteractive decorative text.
- **Avoid hard-coding system color values.** Documented RGB tables exist strictly as design-time references. Actual rendered color values can shift from release to release and in response to environmental/accessibility variables. Always apply system colors through framework APIs (`SwiftUI.Color`, `UIKit.UIColor`, `AppKit.NSColor`). Note: retrieving raw `CGColor` values from a dynamic `UIColor` freezes them—you must resolve against the current trait collection (`resolvedColor(with:)`) or use the dynamic color object directly.
- **Never redefine semantic meanings of dynamic system colors.** Use each dynamic semantic color strictly for its designated UI role—for example, never use `separator` as a text color or `secondaryLabel` as a background color. Doing so breaks automatic platform and appearance adaptations.
- **Provide all four appearance/contrast variants for custom colors.** Every custom color defined in an Xcode Color Set asset must supply:
  1. **Default (Light)**
  2. **Default (Dark)**
  3. **Increased Contrast (Light)** (significantly stronger differentiation)
  4. **Increased Contrast (Dark)** (significantly stronger differentiation)
  - *Critical Liquid Glass rule:* **Even if an app ships in a single appearance mode (e.g., dark-only), you MUST provide both light and dark color variants** to support Liquid Glass adaptivity.
  - *Visual behavior example (Notes app Done button in HIG):* In Default Light and Default Dark, the yellow Liquid Glass Done button has a vibrant yellow fill with a **white** checkmark. With **Increase Contrast** turned on (both Light and Dark), the yellow darkens/adjusts and the checkmark flips to **black** to maximize foreground/background differentiation.
- **Test under real-world lighting conditions:**
  - Bright outdoor sunlight makes colors appear **darker and more muted**.
  - Dim/dark environments make colors appear **brighter and more saturated**.
  - In **visionOS**, physical walls and objects reflect light and bleed color through glass windows, altering perceived app colors.
- **Test across diverse devices and display profiles:**
  - Account for **True Tone** displays (iPhone, iPad, Mac), which adjust white point using ambient light sensors (see §1.4).
  - Test **tvOS** apps across multiple HD and 4K TV brands and picture settings.
  - Test color profiles on macOS via **System Settings > Displays** (switching between Display P3 and sRGB).
- **Account for artwork and translucency interaction.** Dynamic artwork behind or beside UI can demand shifting nearby chrome (e.g., Apple Maps uses a light scheme in map mode and switches to a dark scheme in satellite mode). Colors also shift perceptually when placed behind or applied to translucent bars and materials.
- **Prefer system color pickers** (e.g., SwiftUI `ColorPicker`) whenever letting users select colors, providing platform consistency and cross-app saved color palettes.

---

### 1.2 Inclusive Color, Color Blindness & Cultural Semantics

- **Never rely solely on color** to differentiate objects, indicate interactivity, or communicate essential status/information. Always pair color with secondary non-color cues:
  - Text labels
  - Distinct glyph/icon shapes (e.g., HIG `accessibility` example: do not use a plain green circle vs. plain red circle; use a **green circle with a checkmark** vs. a **red octagon with an X**)
  - Layout, position, animation, or haptics where appropriate
- **Watch high-risk color-blindness pairings.** People with color vision deficiency have particular difficulty distinguishing **red–green** and **blue–orange** combinations.
- **Allow customizable palettes for dense visual content.** For charts, data visualizations, or game characters, consider letting people customize color schemes.
- **Respect cultural and regional color meanings.** Color semantics vary globally. Example from HIG: in the Stocks app, an upward-trending positive stock chart line is **green** in English locales, but **red** in Chinese locales (where red conveys rising/positive fortune).

---

### 1.3 Contrast Ratio Standards (WCAG AA, AAA Target & APCA)

Apple HIG cites both **WCAG (Web Content Accessibility Guidelines)** and **APCA (Accessible Perceptual Contrast Algorithm)** as contrast measurement standards, and defines the following concrete thresholds across HIG `accessibility` and `dark-mode`:

| Context / Standard | Text Size | Text Weight | Required / Target Ratio | Source in Apple HIG |
| :--- | :--- | :--- | :--- | :--- |
| **WCAG Level AA Minimum** (Accessibility Inspector baseline) | Up to `17 pt` | All weights | **4.5 : 1** minimum | HIG `accessibility` |
| **WCAG Level AA Minimum** (Large text) | `18 pt` and larger | All weights | **3 : 1** minimum | HIG `accessibility` |
| **WCAG Level AA Minimum** (Bold text) | All sizes | Bold | **3 : 1** minimum | HIG `accessibility` |
| **Dark Mode Baseline** | All text / foreground | All | **4.5 : 1** minimum across all appearances | HIG `dark-mode` |
| **Custom Colors Target (WCAG AAA)** | Especially small text | All | **7 : 1** recommended target | HIG `dark-mode` |

- **Increase Contrast fallback rule:** If default colors do not meet the WCAG AA minimums above, the app **must** at minimum supply a higher-contrast color scheme when the system **Increase Contrast** setting is enabled.
- **Dual-mode verification:** Always verify contrast ratios in **both Light and Dark appearances** using **Accessibility Inspector** or standard contrast calculators.

---

### 1.4 Color Management, Wide Color (Display P3) & True Tone

- **Terminology:**
  - *Color model:* Mathematical color representation (e.g., RGB, CMYK).
  - *Color space (gamut):* The range of colors expressible within a model (e.g., **sRGB**, **Display P3**).
  - *Color profile:* Formula or lookup table mapping numerical values to physical display colors; embedded in image files so devices reproduce colors accurately.
- **Always embed color profiles in images.** sRGB produces accurate colors across most standard displays.
- **Wide Color (Display P3) specification:**
  - Display P3 spans a substantially larger gamut than sRGB, enabling richer, more saturated imagery, lifelike photos/videos, and clearer visual data/status indicators.
  - **Export spec:** Use the **Display P3** color profile at **16 bits per pixel (per channel)** and export in **PNG** format.
  - **Design requirement:** You must design wide-color assets and select P3 colors on a wide-color-capable display.
- **sRGB vs. P3 Asset Catalog variations:** While P3 assets generally render acceptably on sRGB displays, two closely adjacent P3 colors may become indistinguishable and P3 gradients can clip on sRGB screens. Use the **Xcode Asset Catalog** to provide dedicated sRGB and Display P3 image/color variants when fidelity matters.
- **True Tone & White Point Adaptivity (`UIWhitePointAdaptivityStyle`):**
  - Reading, photo, video, and gaming apps can tune how aggressively True Tone shifts white point via the `UIWhitePointAdaptivityStyle` Info.plist key.
  - *Split View precedence rule:* When two apps share the screen in Split View, the system applies the **weaker** white-point adaptivity style to the entire display (e.g., `UIWhitePointAdaptivityStyleReading` overrides `UIWhitePointAdaptivityStylePhoto` across the whole screen).

---

### 1.5 Unified System Colors Specification Table (All 12 Colors × 4 Variants)

> **Important (June 9, 2025 HIG Unification):** Starting with the June 9, 2025 HIG update (iOS 26 / iPadOS 26 / macOS 26 / tvOS 26 / watchOS 26 / visionOS 26 Liquid Glass generation), Apple **unified all 12 system colors** into a single cross-platform specification table across iOS, iPadOS, macOS, tvOS, watchOS, and visionOS.
> - **visionOS:** System colors use the **Default (dark)** values below.
> - **APIs:** SwiftUI `Color.<name>` · UIKit `UIColor.system<Name>` · AppKit `NSColor.system<Name>`.
> - **Do not hard-code these values in production code**—they are reference values for design tools.

| Color | APIs (SwiftUI / UIKit / AppKit) | Default (Light) | Default (Dark) *(also visionOS)* | Increased Contrast (Light) | Increased Contrast (Dark) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Red** | `Color.red` / `UIColor.systemRed` / `NSColor.systemRed` | `R: 255, G: 56, B: 60` (`#FF383C`) | `R: 255, G: 66, B: 69` (`#FF4245`) | `R: 233, G: 21, B: 45` (`#E9152D`) | `R: 255, G: 97, B: 101` (`#FF6165`) |
| **Orange** | `Color.orange` / `UIColor.systemOrange` / `NSColor.systemOrange` | `R: 255, G: 141, B: 40` (`#FF8D28`) | `R: 255, G: 146, B: 48` (`#FF9230`) | `R: 197, G: 83, B: 0` (`#C55300`) | `R: 255, G: 160, B: 86` (`#FFA056`) |
| **Yellow** | `Color.yellow` / `UIColor.systemYellow` / `NSColor.systemYellow` | `R: 255, G: 204, B: 0` (`#FFCC00`) | `R: 255, G: 214, B: 0` (`#FFD600`) | `R: 161, G: 106, B: 0` (`#A16A00`) | `R: 254, G: 223, B: 67` (`#FEDF43`) |
| **Green** | `Color.green` / `UIColor.systemGreen` / `NSColor.systemGreen` | `R: 52, G: 199, B: 89` (`#34C759`) | `R: 48, G: 209, B: 88` (`#30D158`) | `R: 0, G: 137, B: 50` (`#008932`) | `R: 74, G: 217, B: 104` (`#4AD968`) |
| **Mint** | `Color.mint` / `UIColor.systemMint` / `NSColor.systemMint` | `R: 0, G: 200, B: 179` (`#00C8B3`) | `R: 0, G: 218, B: 195` (`#00DAC3`) | `R: 0, G: 133, B: 117` (`#008575`) | `R: 84, G: 223, B: 203` (`#54DFCB`) |
| **Teal** | `Color.teal` / `UIColor.systemTeal` / `NSColor.systemTeal` | `R: 0, G: 195, B: 208` (`#00C3D0`) | `R: 0, G: 210, B: 224` (`#00D2E0`) | `R: 0, G: 129, B: 152` (`#008198`) | `R: 59, G: 221, B: 236` (`#3BDDEC`) |
| **Cyan** | `Color.cyan` / `UIColor.systemCyan` / `NSColor.systemCyan` | `R: 0, G: 192, B: 232` (`#00C0E8`) | `R: 60, G: 211, B: 254` (`#3CD3FE`) | `R: 0, G: 126, B: 174` (`#007EAE`) | `R: 109, G: 217, B: 255` (`#6DD9FF`) |
| **Blue** | `Color.blue` / `UIColor.systemBlue` / `NSColor.systemBlue` | `R: 0, G: 136, B: 255` (`#0088FF`) | `R: 0, G: 145, B: 255` (`#0091FF`) | `R: 30, G: 110, B: 244` (`#1E6EF4`) | `R: 92, G: 184, B: 255` (`#5CB8FF`) |
| **Indigo** | `Color.indigo` / `UIColor.systemIndigo` / `NSColor.systemIndigo` | `R: 97, G: 85, B: 245` (`#6155F5`) | `R: 109, G: 124, B: 255` (`#6D7CFF`) | `R: 86, G: 74, B: 222` (`#564ADE`) | `R: 167, G: 170, B: 255` (`#A7AAFF`) |
| **Purple** | `Color.purple` / `UIColor.systemPurple` / `NSColor.systemPurple` | `R: 203, G: 48, B: 224` (`#CB30E0`) | `R: 219, G: 52, B: 242` (`#DB34F2`) | `R: 176, G: 47, B: 194` (`#B02FC2`) | `R: 234, G: 141, B: 255` (`#EA8DFF`) |
| **Pink** | `Color.pink` / `UIColor.systemPink` / `NSColor.systemPink` | `R: 255, G: 45, B: 85` (`#FF2D55`) | `R: 255, G: 55, B: 95` (`#FF375F`) | `R: 231, G: 18, B: 77` (`#E7124D`) | `R: 255, G: 138, B: 196` (`#FF8AC4`) |
| **Brown** | `Color.brown` / `UIColor.systemBrown` / `NSColor.systemBrown` | `R: 172, G: 127, B: 94` (`#AC7F5E`) | `R: 183, G: 138, B: 102` (`#B78A66`) | `R: 149, G: 109, B: 81` (`#956D51`) | `R: 219, G: 166, B: 121` (`#DBA679`) |

---

### 1.6 iOS & iPadOS System Gray Colors Specification Table (All 6 Grays × 4 Variants)

> In SwiftUI, `Color.gray` is the equivalent of UIKit's `UIColor.systemGray`. Grays 2–6 are exposed via `UIColor.systemGray2` through `UIColor.systemGray6` (usable in SwiftUI via `Color(uiColor: .systemGray2)` etc.). Notice how in Light mode, Gray → Gray (6) progresses **lighter** (toward white), whereas in Dark mode, Gray → Gray (6) progresses **darker** (toward near-black `#1C1C1E`), keeping Gray (6) closest to the canvas background in both appearances.

| Name | UIKit API | SwiftUI API | Default (Light) | Default (Dark) | Increased Contrast (Light) | Increased Contrast (Dark) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Gray** | `UIColor.systemGray` | `Color.gray` | `R: 142, G: 142, B: 147` (`#8E8E93`) | `R: 142, G: 142, B: 147` (`#8E8E93`) | `R: 108, G: 108, B: 112` (`#6C6C70`) | `R: 174, G: 174, B: 178` (`#AEAEB2`) |
| **Gray (2)** | `UIColor.systemGray2` | — | `R: 174, G: 174, B: 178` (`#AEAEB2`) | `R: 99, G: 99, B: 102` (`#636366`) | `R: 142, G: 142, B: 147` (`#8E8E93`) | `R: 124, G: 124, B: 128` (`#7C7C80`) |
| **Gray (3)** | `UIColor.systemGray3` | — | `R: 199, G: 199, B: 204` (`#C7C7CC`) | `R: 72, G: 72, B: 74` (`#48484A`) | `R: 174, G: 174, B: 178` (`#AEAEB2`) | `R: 84, G: 84, B: 86` (`#545456`) |
| **Gray (4)** | `UIColor.systemGray4` | — | `R: 209, G: 209, B: 214` (`#D1D1D6`) | `R: 58, G: 58, B: 60` (`#3A3A3C`) | `R: 188, G: 188, B: 192` (`#BCBCC0`) | `R: 68, G: 68, B: 70` (`#444446`) |
| **Gray (5)** | `UIColor.systemGray5` | — | `R: 229, G: 229, B: 234` (`#E5E5EA`) | `R: 44, G: 44, B: 46` (`#2C2C2E`) | `R: 216, G: 216, B: 220` (`#D8D8DC`) | `R: 54, G: 54, B: 56` (`#363638`) |
| **Gray (6)** | `UIColor.systemGray6` | — | `R: 242, G: 242, B: 247` (`#F2F2F7`) | `R: 28, G: 28, B: 30` (`#1C1C1E`) | `R: 235, G: 235, B: 240` (`#EBEBF0`) | `R: 36, G: 36, B: 38` (`#242426`) |

---

### 1.7 iOS & iPadOS Dynamic System Semantic Colors (Labels, Backgrounds, Fills, Separators, Links)

#### A. Foreground Semantic Colors (HIG `color` + UIKit `UI element colors`)

| Category | Semantic Name | Intended Use | UIKit API (`UIColor`) | SwiftUI Equivalent |
| :--- | :--- | :--- | :--- | :--- |
| **Labels** | Label (Primary) | Text label containing primary content | `UIColor.label` | `.primary` |
| **Labels** | Secondary label | Text label containing secondary content | `UIColor.secondaryLabel` | `.secondary` |
| **Labels** | Tertiary label | Text label containing tertiary content | `UIColor.tertiaryLabel` | `.tertiary` |
| **Labels** | Quaternary label | Text label containing quaternary content | `UIColor.quaternaryLabel` | `.quaternary` |
| **Text** | Placeholder text | Placeholder text in controls or text views | `UIColor.placeholderText` | — *(or `Color(uiColor: .placeholderText)`)* |
| **Separators** | Separator | Thin border/divider allowing some underlying content to show through | `UIColor.separator` | — *(standard `Divider`)* |
| **Separators** | Opaque separator | Border/divider hiding all underlying content | `UIColor.opaqueSeparator` | — |
| **Links** | Link | Text that functions as an interactive link | `UIColor.link` | — *(standard `Link`)* |
| **Tint** | Tint color | Resolves at runtime from app or trait hierarchy tint color | `UIColor.tintColor` | `Color.accentColor` / `.tint` |

*(Nonadaptable UIKit legacy constants: `UIColor.darkText` for fixed text on light backgrounds, `UIColor.lightText` for fixed text on dark backgrounds—avoid in adaptive UI.)*

#### B. Standard & Grouped Content Background Colors (3 Levels Each)

iOS defines **two** 3-level background color families. Use **Grouped** backgrounds for grouped table/list views; otherwise use **System** backgrounds. In both sets, hierarchy maps identically:
- **Primary:** Overall view canvas
- **Secondary:** Grouping content or elements within the overall view
- **Tertiary:** Grouping content or elements nested within secondary elements

| Hierarchy Level | System Backgrounds (Standard Views) | Grouped Backgrounds (Grouped Lists / Tables) |
| :--- | :--- | :--- |
| **Level 1 (Primary)** | `UIColor.systemBackground` — Main background of interface | `UIColor.systemGroupedBackground` — Main background of grouped interface |
| **Level 2 (Secondary)** | `UIColor.secondarySystemBackground` — Content layered atop main background | `UIColor.secondarySystemGroupedBackground` — Content layered atop main grouped background |
| **Level 3 (Tertiary)** | `UIColor.tertiarySystemBackground` — Content layered atop secondary background | `UIColor.tertiarySystemGroupedBackground` — Content layered atop secondary grouped background |

*(Note: `groupTableViewBackground` is deprecated. In Dark Mode, all 6 background tokens automatically resolve to **Base** or **Elevated** variants depending on presentation context—see §2.3.)*

#### C. System Fill Colors (4 Levels — UIKit `UI element colors`)

Overlay translucent fill colors designed for UI shapes and control surfaces layered over backgrounds:

| Level | UIKit API (`UIColor`) | Intended Use (Apple Official Definition) |
| :--- | :--- | :--- |
| **Fill 1 (Primary)** | `UIColor.systemFill` | Overlay fill color for **thin and small shapes** (e.g., slider tracks, small badges) |
| **Fill 2 (Secondary)** | `UIColor.secondarySystemFill` | Overlay fill color for **medium-size shapes** (e.g., switch backgrounds) |
| **Fill 3 (Tertiary)** | `UIColor.tertiarySystemFill` | Overlay fill color for **large shapes** (e.g., input fields, search bars, buttons) |
| **Fill 4 (Quaternary)** | `UIColor.quaternarySystemFill` | Overlay fill color for **large areas containing complex content** (e.g., expanded table cells) |

---

### 1.8 macOS Dynamic System Semantic Colors (Complete 35-Color AppKit Table) & App Accent Colors

macOS exposes 35 dynamic semantic colors (also inspectable in the **Developer** palette of the standard macOS Color Panel):

| # | Semantic Color Name | Intended Use | AppKit API (`NSColor`) |
| :--- | :--- | :--- | :--- |
| 1 | Alternate selected control text color | Text on a selected surface in a list or table | `alternateSelectedControlTextColor` |
| 2 | Alternating content background colors | Backgrounds of alternating rows or columns in a list, table, or collection view | `alternatingContentBackgroundColors` |
| 3 | Control accent | The accent color people select in System Settings | `controlAccentColor` |
| 4 | Control background color | Background of a large interface element, such as a browser or table | `controlBackgroundColor` |
| 5 | Control color | Surface of a control | `controlColor` |
| 6 | Control text color | Text of a control that is available | `controlTextColor` |
| 7 | Current control tint | System-defined control tint | `currentControlTint` |
| 8 | Unavailable control text color | Text of a control that is unavailable/disabled | `disabledControlTextColor` |
| 9 | Find highlight color | Color of a find indicator | `findHighlightColor` |
| 10 | Grid color | Gridlines of an interface element, such as a table | `gridColor` |
| 11 | Header text color | Text of a header cell in a table | `headerTextColor` |
| 12 | Highlight color | Virtual light source onscreen | `highlightColor` |
| 13 | Keyboard focus indicator color | Ring around the currently focused control during keyboard navigation | `keyboardFocusIndicatorColor` |
| 14 | Label color | Text of a label containing primary content | `labelColor` |
| 15 | Link color | A link to other content | `linkColor` |
| 16 | Placeholder text color | Placeholder string in a control or text view | `placeholderTextColor` |
| 17 | Quaternary label color | Text of lesser importance than a tertiary label (e.g., watermark text) | `quaternaryLabelColor` |
| 18 | Secondary label color | Text of lesser importance than a primary label (e.g., subheading or extra info) | `secondaryLabelColor` |
| 19 | Selected content background color | Background for selected content in a key window or view | `selectedContentBackgroundColor` |
| 20 | Selected control color | Surface of a selected control | `selectedControlColor` |
| 21 | Selected control text color | Text of a selected control | `selectedControlTextColor` |
| 22 | Selected menu item text color | Text of a selected menu item | `selectedMenuItemTextColor` |
| 23 | Selected text background color | Background of selected text | `selectedTextBackgroundColor` |
| 24 | Selected text color | Color for selected text | `selectedTextColor` |
| 25 | Separator color | Separator between different sections of content | `separatorColor` |
| 26 | Shadow color | Virtual shadow cast by a raised object onscreen | `shadowColor` |
| 27 | Tertiary label color | Text of lesser importance than a secondary label | `tertiaryLabelColor` |
| 28 | Text background color | Background color behind text | `textBackgroundColor` |
| 29 | Text color | Text in a document | `textColor` |
| 30 | Under page background color | Background behind a document's content | `underPageBackgroundColor` |
| 31 | Unemphasized selected content background color | Selected content background in a non-key window or view | `unemphasizedSelectedContentBackgroundColor` |
| 32 | Unemphasized selected text background color | Background for selected text in a non-key window or view | `unemphasizedSelectedTextBackgroundColor` |
| 33 | Unemphasized selected text color | Selected text in a non-key window or view | `unemphasizedSelectedTextColor` |
| 34 | Window background color | Background of a window | `windowBackgroundColor` |
| 35 | Window frame text color | Text in the window's title bar area | `windowFrameTextColor` |

#### macOS App Accent Color Rules
- Since macOS 11, apps can declare an **app accent color** to tint buttons, selection highlighting, and sidebar icons.
- The system applies the app's accent color **only when** the user's **System Settings > General > Accent color** is set to **Multicolor**.
- If the user picks any explicit color (other than Multicolor), macOS overrides the app's accent color throughout the app—**with one exception**: a **fixed-color sidebar icon** retains its semantic fixed color so its meaning is preserved.

---

### 1.9 Platform-Specific Color Rules (tvOS, visionOS, watchOS)

| Platform | Official HIG Color Rules |
| :--- | :--- |
| **tvOS** | • Choose a **limited color palette** that coordinates with the app logo so branding stays subtle and defers to media content.<br>• **Never use color alone to indicate focus**—subtle scaling and responsive animation are the primary focus indicators. |
| **visionOS** | • **Use color sparingly, especially on glass**—physical surroundings and virtual environments show through glass windows and can compromise colorful UI legibility.<br>• **Prefer color in bold text and large areas**; color on lightweight text or tiny regions is hard to read.<br>• **Balance brightness in fully immersive experiences:** avoid fully bright, flashing, or moving objects on very dark/black backgrounds when eyes have dark-adapted (causes visual discomfort). Reserve full brightness for contexts where the overall scene is bright.<br>• System colors use **Default (dark)** RGB values. |
| **watchOS** | • **Use background color semantically** to support content or establish place (e.g., Activity ring infographic backgrounds matching Move/Exercise/Stand ring colors), never as pure visual flourish.<br>• **Avoid full-screen background color** in views that stay onscreen for long durations (e.g., workouts, audio playback).<br>• **Support tinted mode in graphic complications**—watch faces may render complication images, gauges, and text in a single wearer-selected monochrome tint. |

---

## 2. Dark Mode Architecture & Rules

### 2.1 System Appearance Compliance & Mode Rules

- **Never offer an app-specific Light/Dark appearance toggle.** It creates extra work for users and makes the app feel broken when it ignores systemwide appearance settings.
- **Support live dynamic switching (`Auto`).** Users frequently enable Automatic mode, which transitions between Light and Dark while your app is actively running.
- **Rare dark-only exception:** Permanently dark interfaces are appropriate only in rare cases such as immersive media viewing or specialized dark apps (e.g., Apple **Stocks**), where dark chrome recedes to spotlight media/charts.
  - *Cross-reference to Color HIG:* Even dark-only apps must define both light and dark custom color variants so **Liquid Glass** adaptivity functions properly.

### 2.2 Dark Mode Color Behavior & Contrast Rules

- **Dimmer backgrounds, brighter foregrounds—not naive inversions.** Many Dark Mode colors invert their Light counterparts, while others shift hue/luminance asymmetrically to preserve perceptual clarity.
- **Use semantic dynamic colors and Xcode Color Sets.** Never hard-code non-adaptive colors.
- **Contrast thresholds:** Maintain at least **4.5:1** everywhere, and aim for **7:1** on custom foreground/background combinations (especially small text).
- **Soften white image backgrounds.** Slightly darken embedded content images that have bright white backgrounds so they don't painfully glow against surrounding Dark Mode surfaces.

### 2.3 Base vs. Elevated Surface Levels (iOS & iPadOS)

In Dark Mode, iOS and iPadOS avoid flat pure-black stacking by defining **two dynamic background levels** that encode z-axis depth:

| Surface Level | Appearance & Depth Cue | When Applied Automatically by the System |
| :--- | :--- | :--- |
| **Base** | Dimmer (true black / deeper dark grays) — causes background surfaces to **recede** | Full-screen base views and background windows |
| **Elevated** | Slightly brighter dark gray (near-black, NOT pure black) — causes foreground surfaces to **advance** | • Modal sheets and popovers presented in the foreground<br>• Visual separation between apps in multitasking (Split View / Slide Over)<br>• Separation between windows in multi-window contexts |

- **Rule:** Always prefer the system background colors (`systemBackground` / `systemGroupedBackground` hierarchies). They shift automatically from **Base** to **Elevated** whenever a view is presented in a foreground elevation context; custom fixed backgrounds break these system depth distinctions.

### 2.4 Icons, SF Symbols, Images & Text in Dark Mode

- **SF Symbols:** Preferred everywhere—they automatically adapt to Dark Mode when tinted with dynamic colors or combined with vibrancy.
- **Custom interface icons:** Create separate Light and Dark icon variants when edge contrast fails. Examples from HIG:
  - A *full moon* icon may need a subtle dark outline on Light backgrounds, but none on Dark backgrounds.
  - A *black oil droplet* icon needs no border on Light backgrounds, but requires a **subtle white/light border** on Dark backgrounds to keep its silhouette visible.
- **Full-color illustrations & images:** Reuse a single asset only if it holds up in both modes; otherwise tune color values in a dark variant and bundle both inside one named **Asset Catalog** image set.
- **Text & vibrancy:**
  - Always use the four system label levels (`label`, `secondaryLabel`, `tertiaryLabel`, `quaternaryLabel`)—they adapt automatically.
  - Use **system text fields and text views** rather than manually drawing text so vibrancy and increased contrast adjust automatically on all backgrounds.

### 2.5 macOS Desktop Tinting (Graphite Accent)

- When a macOS user selects the **Graphite** accent color in System Settings > General, macOS enables **desktop tinting**: window backgrounds subtly sample color from the desktop wallpaper so windows harmonize with their surroundings.
- **Custom component rule:** Add subtle transparency to custom component backgrounds/bezels **ONLY when**:
  1. The component has a visible background or bezel, **AND**
  2. The component is in a **neutral (uncolored) state**.
- **Never** add transparency to a component in a **colored/active state**, because desktop tinting would cause its semantic color to shift unpredictably when the window moves or the wallpaper changes.

### 2.6 Platform Support & Required Testing Matrix

- **Supported platforms:** iOS, iPadOS, macOS, tvOS (no additional tvOS-specific caveats).
- **Not supported:** **visionOS** (glass automatically adapts to ambient luminance; no Dark Mode toggle) and **watchOS**.
- **Mandatory 8-state QA test matrix:** Test every screen across:
  - Light vs. Dark (including live Auto transitions)
  - **Increase Contrast** ON vs. OFF
  - **Reduce Transparency** ON vs. OFF
  - **Increase Contrast + Reduce Transparency turned ON BOTH separately AND together**
  - *Specific HIG gotcha:* Turning on **Increase Contrast in Dark Mode** can unexpectedly **reduce** contrast between dark text and a dark background if colors were chosen improperly—always audit that exact combination!

---

## 3. Liquid Glass — Complete Design & Engineering Specification

### 3.1 Two-Layer Material Architecture (Functional Layer vs. Content Layer)

Apple platforms now separate all materials into two strict architectural roles:

| Layer | Material System | Role & Permitted Elements | Prohibited Usage |
| :--- | :--- | :--- | :--- |
| **Functional Layer** *(topmost floating layer)* | **Liquid Glass** | Floating controls & navigation chrome: tab bars, sidebars, toolbars, menus, sheets, action sheets, popovers, system buttons, focused tvOS controls | **Do NOT stack Liquid Glass on top of Liquid Glass** ("glass on glass"); **do NOT overuse** across many custom controls |
| **Content Layer** *(scrolling/canvas layer beneath)* | **Standard Materials** (blur, vibrancy, blending modes) & dynamic semantic backgrounds | App backgrounds, cards, grouped surfaces, overlays, structural visual differentiation beneath Liquid Glass | **Do NOT use Liquid Glass in the content layer** — creates confusing visual hierarchy and noise |

- **Sole Content-Layer Exception:** Controls inside the content layer that feature a **transient interactive element**—specifically **Sliders** and **Toggles**—transform their knob/thumb into Liquid Glass **momentarily during active user interaction** to emphasize interactivity.

---

### 3.2 Optical & Physical Properties

Liquid Glass is a real-time dynamic material (not a static frosted blur) combining physical glass optics with fluid responsiveness:
1. **Refraction & Lensing:** Bends light at edges and surfaces to pick up, lens, and transmit colors and shapes from underlying content scrolling or resting behind it.
2. **Dynamic Specular Highlights:** Crisp edge/surface highlights respond dynamically to motion, device tilt, focus movement, and lighting.
3. **Real-Time Interactivity (`.interactive()`):** Reacts fluidly to touch and pointer input (e.g., buttons fluidly morphing into menus and popovers; slider/toggle thumbs transforming on touch).
4. **Adaptive Light/Dark Legibility:**
   - **Smaller elements (toolbars, tab bars):** Automatically flip between a light and dark Liquid Glass appearance depending on the brightness of the content passing directly beneath them. Symbols and text stay monochromatic by default (darker over light content, lighter over dark content).
   - **Larger elements (sidebars, expanded full-height sheets):** Render **more opaque** to maintain legibility over complex backgrounds and support denser content on their surface. (Inset half-sheets allow underlying content to peek around edges, then transition to a more opaque appearance when expanded to full height.)
5. **Hardware Concentricity:** Curvature of controls, sheets, popovers, windows, and icons derives concentrically from hardware corners (SwiftUI `ConcentricRectangle`, `.rect(corners:isUniform:)`; UIKit `UICornerConfiguration` / `cornerConfiguration`).

---

### 3.3 Variants: Regular vs. Clear vs. Identity (and the 35% Dimming Rule)

SwiftUI exposes Liquid Glass variants on the `Glass` struct (and corresponding styles on `UIGlassEffect.Style` / `NSGlassEffectView`):

| Variant | SwiftUI API | Optical Behavior | When to Use | Dimming / Legibility Rule |
| :--- | :--- | :--- | :--- | :--- |
| **Regular** *(default)* | `Glass.regular` (`.regular`) | Blurs and dynamically adjusts luminosity of underlying content to preserve foreground legibility; shifts darker over dark content and lighter over light content | **Default for almost all UI:** navigation bars, toolbars, tab bars, alerts, sidebars, popovers, controls with significant text, or anywhere background complexity could hurt legibility | Legible out of the box; enhanced automatically by Scroll Edge Effects |
| **Clear** | `Glass.clear` (`.clear`) | **Highly translucent**; lets rich underlying visual detail show prominently through the glass | **ONLY** for components floating over **visually rich media backgrounds** (photos, videos) where prioritizing content visibility is essential | **Mandatory dimming check:**<br>• If underlying content is **bright**, add a **dark dimming layer of 35% opacity** (HIG `materials`; SwiftUI `Glass.clear` API doc shows `.background(.black.opacity(0.3))` example).<br>• If underlying content is **already sufficiently dark**, or using **AVKit** standard media controls (which include their own dimming layer), **do NOT** add an extra dimming layer. |
| **Identity** | `Glass.identity` (`.identity`) | Leaves content unaffected as if no glass effect were applied | Conditional toggling / disabling a glass effect while preserving view identity | N/A |

---

### 3.4 Liquid Glass Color & Tinting Discipline

- **Default state = colorless.** By default, Liquid Glass has no inherent pigment—it infuses colors from the content directly behind it.
- **Tint sparingly for emphasis only.** Applying color to Liquid Glass creates a colored/stained-glass look. Reserve tinting strictly for elements that genuinely need visual hierarchy elevation:
  - Primary calls to action (e.g., **Done** button)
  - Status indicators or selected tab item symbols/labels
- **Tint the background for primary actions—NOT text/symbols.** Apply accent color to the Liquid Glass background (`.buttonStyle(.glassProminent)` / `.glassEffect(.regular.tint(.accentColor))`) to elevate prominence.
- **Never tint multiple toolbar controls' backgrounds.** Only the single primary action (e.g., Done) should carry a tinted Liquid Glass background; tinting every button in a toolbar is an explicit HIG anti-pattern.
- **Match label color strategy to background richness:**
  - Over **colorful or visually rich content**, prefer a **monochromatic** toolbar/tab bar appearance (or ensure strong visual differentiation).
  - Over **primarily monochromatic content**, using the brand accent color is effective.
  - **Best branding pattern:** Place brand color in the **content layer** so it scrolls beneath neutral Liquid Glass controls and tints them organically (see §5.1).
- **Audit resting-state overlap.** Although colorful items may scroll briefly beneath controls, ensure the **default/resting state** (such as the top of a scroll view) does not overlap similar colors between the content layer and controls.

---

### 3.5 Scroll Edge Effects (`ScrollEdgeEffectStyle`: Automatic, Soft, Hard, Hidden)

Scroll edge effects obscure/fade scrolling content as it passes beneath pinned functional controls (bars, toolbars, large titles) to guarantee contrast and legibility.

| Style | SwiftUI API (`ScrollEdgeEffectStyle`) | Visual Appearance | Usage Guidance |
| :--- | :--- | :--- | :--- |
| **Automatic** *(default)* | `.automatic` | Platform- and context-determined transition at both edges along the scroll axis | Default on standard `ScrollView` / `List` under system bars |
| **Soft** | `.soft` | Subtle, translucent **blurred gradient** that gets progressively more opaque toward the screen edge | Smooth, gradual blending behind floating controls |
| **Hard** | `.hard` | Clearly defined, **straight linear, nearly opaque** boundary separating pinned controls from scrolling content | When content requires a crisp, unmistakable edge boundary beneath controls |
| **None (Hidden)** | `.scrollEdgeEffectHidden(_:for:)` | Completely transparent overlap; no blur/opacity transition | Only when scroll edge treatment is explicitly undesired on a given edge |

- **Configuring edges in SwiftUI:** `.scrollEdgeEffectStyle(_:for:)` and `.scrollEdgeEffectHidden(_:for:)`.
- **Registering custom bars for Scroll Edge Effects:**
  - **SwiftUI:** `safeAreaBar(edge:alignment:spacing:content:)`
  - **UIKit:** `UIScrollEdgeElementContainerInteraction`
- **Warning:** Custom backgrounds on navigation bars, toolbars, tab bars, or split views can break or conflict with system Scroll Edge Effects—remove custom bar backgrounds.

---

### 3.6 Background Extension Effect (Sidebars & Inspectors)

When building split-view layouts with sidebars or inspectors (e.g., hero imagery on detail/product pages), use the **Background Extension Effect** to create a seamless edge-to-edge experience without actually sliding interactive content under the sidebar:
- **How it works:** Mirrors adjacent content visually under the sidebar/inspector and applies a blur so the floating Liquid Glass sidebar remains legible while picking up edge-to-edge color.
- **APIs:**
  - **SwiftUI:** `backgroundExtensionEffect()`
  - **UIKit:** `UIBackgroundExtensionView`
  - **AppKit:** `NSBackgroundExtensionView`
- **Audit safe areas:** Verify content safe areas adjacent to sidebars and inspectors so underlying content peeks through properly.

---

### 3.7 Custom Liquid Glass Views, `GlassEffectContainer`, Union & Morphing

#### A. Core APIs Across Frameworks

| Capability | SwiftUI | UIKit | AppKit |
| :--- | :--- | :--- | :--- |
| **Standard Glass Buttons** | `.buttonStyle(.glass)`<br>`.buttonStyle(.glassProminent)`<br>`.buttonStyle(.glass(_:))` | `UIButton.Configuration.glass()`<br>`.prominentGlass()`<br>`.clearGlass()`<br>`.prominentClearGlass()` | `NSButton.BezelStyle.glass` |
| **Custom Glass View / Effect** | `.glassEffect(_:in:)` *(defaults to `.regular` in `Capsule`)* | `UIGlassEffect(style:)` (`tintColor`, `isInteractive`) | `NSGlassEffectView` (`contentView`, `cornerRadius`, `style`, `tintColor`, `effectIsInteractive`) |
| **Glass Configuration** | `Glass.regular`, `.clear`, `.identity`<br>Chainable: `.tint(_:)`, `.interactive(_:)` | `UIGlassEffect.Style` | `NSGlassEffectView.Style` |

- **Modifier ordering rule in SwiftUI:** Apply `.glassEffect(_:in:)` **AFTER** other modifiers that affect the view's visual appearance (font, padding, frame, etc.), because `glassEffect` captures the content to send to the container for rendering.
- **Shape guidance:** Default shape is `Capsule`. Use `.rect(cornerRadius:)` (or `ConcentricRectangle`) for larger custom components that would look awkward as a `Capsule` or `Circle`.

#### B. Combining & Morphing with `GlassEffectContainer`
- **Always wrap multiple nearby custom Liquid Glass views in `GlassEffectContainer(spacing:)`:**
  1. **Performance:** Renders multiple glass shapes in a unified pass instead of costly isolated passes. Too many containers or standalone glass effects degrades performance.
  2. **Organic Shape Blending:** Controls proximity threshold via `spacing`. Larger `spacing` causes neighboring glass shapes to begin merging/blending sooner during movement or transitions. If container `spacing` exceeds the interior `HStack`/`VStack` spacing, shapes blend together even at rest.
- **Unified Static Capsules (`glassEffectUnion(id:namespace:)`):**
  - Groups multiple separate views sharing the same ID, shape, and glass effect into **one continuous Liquid Glass capsule at rest** (useful for dynamic views or views outside a single stack).
- **Coordinated Morphing Transitions (`glassEffectID(_:in:)` + `GlassEffectTransition`):**
  - Assign unique IDs per glass element within a `@Namespace` so SwiftUI tracks shapes across hierarchy insertions/removals inside `withAnimation`.
  - **`.matchedGeometry`** *(default)*: Morphs shapes fluidly into/out of one another when added/removed within the container's `spacing` distance.
  - **`.materialize`**: Use for simpler/custom transitions or when elements are farther apart than the container's `spacing`. Both transitions animate more than simple opacity.

---

### 3.8 Anti-Patterns, System Component Adoption & Compatibility

- **Adopt via standard components first:** Rebuilding with the latest SDK automatically upgrades `NavigationStack`, `NavigationSplitView`, `toolbar`, `UINavigationBar`, `UITabBar`, `UIToolbar`, `UISplitViewController`, `NSToolbar`, `NSSplitView`, sheets, popovers, menus, and standard controls (`Button`, `Toggle`, `Slider`, `Stepper`, `Picker`, `TextField`).
- **Remove legacy custom backgrounds:** Strip custom backgrounds and `UIVisualEffectView` overlays from navigation bars, tab bars, toolbars, split views, popovers, and sheets so they do not fight Liquid Glass or Scroll Edge Effects.
- **Avoid Glass-on-Glass stacking:** Never layer Liquid Glass controls on top of another Liquid Glass surface. Avoid overcrowding or overlapping controls; respect standard system spacing metrics.
- **Toolbar grouping & hiding rules:**
  - Group related toolbar buttons inside a shared Liquid Glass pill; separate unrelated functional groups with fixed spacers (`ToolbarSpacer(.fixed)` in SwiftUI, `fixedSpace(_:)` in UIKit, `.space` in AppKit).
  - Do **not** mix text and icons inside buttons that share a single Liquid Glass background.
  - Hide the **entire toolbar item** (`.hidden(_:)` / `isHidden`) rather than hiding only its inner view, or an empty glass pill remains onscreen.
  - Always provide accessibility labels for icon-only toolbar buttons.
- **Tab bars, Search & Action Sheets:**
  - Adaptive tab-to-sidebar: SwiftUI `.sidebarAdaptable`, UIKit `UITabBarController.Mode.tabSidebar`.
  - Scroll minimization (iOS): `.tabBarMinimizeBehavior(.onScrollDown)` shrinks tab bars to elevate content while scrolling down and expands on scroll up.
  - Semantic Search tab: `Tab(role: .search)` / `UISearchTab` automatically separates search into its own trailing Liquid Glass pill.
  - Action sheets originate inline from their triggering source control (`confirmationDialog`, `sourceView`/`sourceItem`, `beginSheetModal`) and allow interaction with the rest of the interface while active.
- **Temporary Legacy Compatibility Opt-Out:** To build with the latest SDK while temporarily keeping pre-Liquid-Glass styling, add `UIDesignRequiresCompatibility` to `Info.plist`.

---

### 3.9 Accessibility & Display Preference Fallbacks

Liquid Glass automatically responds on standard system components to:
1. **User's preferred Liquid Glass look** in device Appearance/Display settings (e.g., Clear vs. Tinted/reduced translucency look).
2. **Reduce Transparency:** Replaces or reduces translucent refraction with higher-opacity legible backing surfaces.
3. **Increase Contrast:** Strengthens borders, foreground contrast, and tints (e.g., flipping prominent yellow button labels from white to black).
4. **Reduce Motion:** Tones down/replaces fluid morphing, zooming, scaling, bounce springs, z-axis depth animations, and blur transitions with simpler fades (per HIG `accessibility`).

- **Developer obligation:** Standard system components adapt automatically, **but any custom `.glassEffect` view, custom color, or custom morphing animation MUST be explicitly tested** across every combination of Reduce Transparency, Increase Contrast, Reduce Motion, and preferred Liquid Glass appearance settings.

---

### 3.10 Cross-Platform Liquid Glass Behavior

| Platform | Specific Liquid Glass Behavior |
| :--- | :--- |
| **iOS & iPadOS** | Floating tab bars (with optional scroll minimization & separated trailing Search tab), grouped toolbar pills, inset half-sheets that turn opaque at full height, iPadOS continuous window resizing & new menu bar, concentric corner geometry. |
| **macOS** | `NSGlassEffectView`, `NSButton.BezelStyle.glass`, `NSBackgroundExtensionView`, floating sidebars/toolbars/menus with automatic icon adoption on standard selectors. |
| **tvOS** | Appears in navigation elements, Top Shelf, Control Center; buttons/image views **adopt Liquid Glass upon gaining focus** (use standard focus APIs: `focusable(_:)`, `isFocused`, `UIFocusItem`). Supported on **Apple TV 4K (2nd generation) and newer**; older hardware retains previous appearance. |
| **watchOS** | Minimal, automatic Liquid Glass updates appear even without recompiling against the latest SDK; adopt watchOS 10+ standard toolbar APIs and button styles to guarantee full support. |
| **visionOS** | Windows continue using visionOS's adaptive environmental **glass** material (see §4.6). |

---

## 4. Standard Materials & Vibrancy (Content Layer)

### 4.1 Core Standard Material Rules

Standard materials (blur + vibrancy + blending modes) establish structure and visual separation **inside the content layer** beneath Liquid Glass.

- **Choose semantically, never by apparent color.** System settings (Light/Dark, Reduce Transparency, Increase Contrast) alter rendered colors; always pick materials by intended role.
- **Always pair materials with vibrant foreground colors.** Never place non-vibrant static grays (e.g., `systemGray3`) atop translucent materials—contrast fails across shifting backgrounds. System vibrant colors automatically preserve contrast without appearing muddy, washed out, or overly saturated.
- **Thickness vs. Context trade-off:**
  - **Thicker materials** (more opaque) → stronger legibility and contrast for text and fine details.
  - **Thinner materials** (more translucent) → preserves visual awareness of underlying background context.
- **SwiftUI vibrancy caveat:** Applying a custom non-hierarchical `.foregroundStyle(_:)` on top of a SwiftUI `Material` **disables vibrancy**; stick to hierarchical foreground styles (`.primary`, `.secondary`, `.tertiary`, `.quaternary`) to keep vibrancy active.
- **Blur scope in SwiftUI:** Standard SwiftUI `Material` blurs content **inside your app only**—not content behind your app (e.g., Home Screen wallpaper does not bleed into a widget via `.regularMaterial`).

---

### 4.2 SwiftUI `Material` & UIKit `UIBlurEffect.Style` Reference

#### SwiftUI `Material` Types (`background(.<name>Material)`)
| SwiftUI Material | Opacity / Role |
| :--- | :--- |
| `.ultraThinMaterial` (`Material.ultraThin`) | Mostly translucent; diffuse gradient of underlying background colors |
| `.thinMaterial` (`Material.thin`) | More translucent than opaque; diffuse and slightly darkened gradient |
| `.regularMaterial` (`Material.regular`) | Somewhat translucent (default standard material); diffuse and darkened gradient |
| `.thickMaterial` (`Material.thick`) | More opaque than translucent; dark, muted gradient for strong foreground contrast |
| `.ultraThickMaterial` (`Material.ultraThick`) | Mostly opaque |
| `.bar` (`Material.bar`) | Matches the appearance of standard system toolbars |

*(Also supports `.materialActiveAppearance(_:)` to explicitly control active vs. inactive appearance.)*

#### UIKit `UIBlurEffect.Style` Complete Taxonomy

| Category | Constants |
| :--- | :--- |
| **Adaptable (Auto Light/Dark)** *(preferred)* | `systemUltraThinMaterial`, `systemThinMaterial`, `systemMaterial` *(default)*, `systemThickMaterial`, `systemChromeMaterial` |
| **Fixed Light** | `systemUltraThinMaterialLight`, `systemThinMaterialLight`, `systemMaterialLight`, `systemThickMaterialLight`, `systemChromeMaterialLight` |
| **Fixed Dark** | `systemUltraThinMaterialDark`, `systemThinMaterialDark`, `systemMaterialDark`, `systemThickMaterialDark`, `systemChromeMaterialDark` |
| **Additional / Legacy** | `extraLight`, `light`, `dark`, `extraDark`, `regular` *(adapts)*, `prominent` *(adapts)* |

---

### 4.3 iOS & iPadOS Vibrancy (`UIVibrancyEffectStyle`) Hierarchy & Constraints

Vibrancy levels encode relative contrast from highest (default) to lowest (quaternary):

| Element Type | Constants (Highest → Lowest Contrast) | Material Compatibility Rule |
| :--- | :--- | :--- |
| **Labels** | 1. `UIVibrancyEffectStyle.label` *(default)*<br>2. `UIVibrancyEffectStyle.secondaryLabel`<br>3. `UIVibrancyEffectStyle.tertiaryLabel`<br>4. `UIVibrancyEffectStyle.quaternaryLabel` | Levels 1–3 work on **all** materials.<br>**CRITICAL RULE: Avoid `quaternaryLabel` on `thin` and `ultraThin` materials** — contrast is too low. |
| **Fills** | 1. `UIVibrancyEffectStyle.fill` *(default)*<br>2. `UIVibrancyEffectStyle.secondaryFill`<br>3. `UIVibrancyEffectStyle.tertiaryFill` | All 3 fill levels work on **all** materials. |
| **Separator** | 1. `UIVibrancyEffectStyle.separator` *(single level)* | Works well on **all** materials. |

---

### 4.4 macOS Standard Materials (`NSVisualEffectView.Material`) & Blending Modes

macOS defines vibrant versions of all system colors plus **14 semantic materials** (do not use the 5 deprecated appearance-based materials):

#### Semantic `NSVisualEffectView.Material` Constants
| Material Constant | Designated Purpose |
| :--- | :--- |
| `.titlebar` | Window's titlebar |
| `.selection` | Selection highlight background |
| `.menu` | Menus |
| `.popover` | Background of popover windows |
| `.sidebar` | Background of window sidebars |
| `.headerView` | In-line header or footer views |
| `.sheet` | Background of sheet windows |
| `.windowBackground` | Background of opaque windows |
| `.hudWindow` | Background of heads-up display (HUD) windows |
| `.fullScreenUI` | Background of a full-screen modal interface |
| `.toolTip` | Background of a tooltip |
| `.contentBackground` | Background of opaque content |
| `.underWindowBackground` | Area shown under a window's background |
| `.underPageBackground` | Area behind the pages of a document |

*(Deprecated macOS materials — avoid: `.appearanceBased`, `.light`, `.dark`, `.mediumLight`, `.ultraDark`.)*

#### `NSVisualEffectView.BlendingMode`
| Mode | Behavior |
| :--- | :--- |
| `.behindWindow` | Blends and blurs with content **behind the window** (desktop wallpaper, other windows) |
| `.withinWindow` | Blends and blurs with content **behind the view inside the current window only** |

- **Custom vibrancy rule:** Evaluate deliberately when to allow vibrancy in custom macOS views/controls; test across contexts to verify vibrancy improves clarity rather than reducing legibility.

---

### 4.5 tvOS Standard Materials Matrix

Used to structure elements inside the content layer beneath Liquid Glass:

| SwiftUI Material | Recommended tvOS Usage |
| :--- | :--- |
| `ultraThin` | Full-screen views requiring a **light** color scheme |
| `thin` | Overlay views that partially obscure onscreen content and require a **light** color scheme |
| `regular` | Overlay views that partially obscure onscreen content |
| `thick` | Overlay views that partially obscure onscreen content and require a **dark** color scheme |

---

### 4.6 visionOS Glass Material, Component Thickness & Vibrancy

- **System Window Glass:** Standard visionOS windows use an unmodifiable system **glass** material that lets physical light, real-world objects, and virtual Environments pass through to keep wearers grounded. It clamps extreme background color range while adapting luminance automatically (**visionOS has no Dark Mode setting**).
- **Prefer translucency over opaque windows:** Large opaque backgrounds block spatial awareness and make people feel constricted.
- **Custom Component Material Hierarchy on Glass:**

| Material | visionOS Component Role | Example |
| :--- | :--- | :--- |
| `thin` | Brings attention to **interactive elements** | Buttons, selected items |
| `regular` | Visually **separates sections** of an app | Sidebars, grouped table views |
| `thick` | Creates a **darker distinct element** sitting atop a `regular` background | Text input fields inside a content area |

- **visionOS Vibrancy Levels (3 levels — no quaternary):**
  1. `UIVibrancyEffectStyle.label` — Standard text (very high contrast)
  2. `UIVibrancyEffectStyle.secondaryLabel` — Descriptive text such as footnotes and subtitles (high contrast)
  3. `UIVibrancyEffectStyle.tertiaryLabel` — Inactive elements only, when high legibility is not required (muted contrast)

---

### 4.7 watchOS Modal Materials

- Full-screen modal views are pervasive on watchOS; system material layers orient users and separate controls from underlying content.
- Standard modal pattern: full-screen transparent material sheet background + **thinner material** for action buttons + **vibrant label text**.
- **Rule:** Never remove or replace default material backgrounds provided for watchOS modal sheets.

---

## 5. Branding Guidelines

### 5.1 Brand Restraint, Accent Color & Liquid Glass Content-Layer Integration

- **Branding must always defer to content.** Never dedicate screen real estate to an element whose sole job is showcasing brand chrome at the expense of user content.
- **Brand voice & tone:** Express brand personality consistently across all written copy (word choice, structure, warmth/optimism, restrained punctuation/emoji where appropriate).
- **Judicious Accent Color Discipline (updated Sept 9, 2026 HIG):**
  - Overusing brand color across controls overwhelms the UI and dilutes visual hierarchy.
  - Minimize brand color on controls—reserve it strictly for **primary actions** or **status indicators** (e.g., unread badges, selected tab icon).
  - **Signature Liquid Glass branding pattern:** Move brand color **into the content layer** (instead of coloring every toolbar/control button) so brand color scrolls beneath neutral Liquid Glass controls and gets picked up optically and dynamically. *(HIG example: airport indoor map puts brand color in the map/content layer rather than coloring every floating control button.)*

### 5.2 Typography, Familiar Patterns, Logos, Launch Screens & Trademarks

- **Custom brand typography:**
  - Must remain legible at all sizes and support **Bold Text** and **Dynamic Type**.
  - **Recommended pairing:** Use your custom brand font for **headlines and subheadings**, and use **system fonts** for **body copy and captions** (engineered for optimal small-size legibility).
- **Familiar components & standard patterns:**
  - Express identity through familiar platform components rather than reinventing standard UI. If customizing a component's styling, preserve standard sizing, placement, and behavioral expectations.
  - Keep UI in expected locations, use standard SF Symbols for common actions, and follow platform conventions for navigation and modality.
- **Logo restraint:**
  - **Resist displaying your logo throughout the app** (and never crowd navigation bars or views with persistent logos) unless strictly essential for providing context. Users already know which app they opened—use that space for useful information and controls.
- **Never use a Launch Screen for branding:**
  - Launch screens exist solely to minimize perceived startup latency and disappear too quickly to communicate brand messaging.
  - If you want an introductory brand moment, use a dedicated **Welcome / Onboarding screen** instead.
- **Apple Trademark Compliance:**
  - Never include Apple trademarks in your app name or imagery (adhere to the Apple Trademark List and Guidelines for Using Apple Trademarks).

---

## 6. Master Do / Don't Quick-Reference Checklist

| Domain | DO | DON'T |
| :--- | :--- | :--- |
| **Color Semantics** | Use dynamic system APIs (`Color`, `UIColor`, `NSColor`) for their exact semantic roles; supply all 4 variants (Light, Dark, Increased Contrast Light/Dark) for custom colors even in dark-only apps. | Hard-code RGB values from HIG tables; reuse interactive accent color for static text; repurpose semantic tokens (`separator` for text, etc.). |
| **Accessibility & Contrast** | Meet WCAG AA (**4.5:1** ≤17 pt; **3:1** ≥18 pt or Bold) and aim for **7:1** on custom small text; pair color with glyphs/shapes/labels; localize cultural color meanings. | Rely solely on color (especially red–green or blue–orange); skip testing Dark Mode + Increase Contrast + Reduce Transparency together. |
| **Color Management** | Embed profiles; use Display P3 at 16-bit/channel PNG for wide-color assets; add sRGB fallbacks in Asset Catalogs when P3 gradients clip. | Author P3 colors on an sRGB monitor or assume True Tone behaves identically without setting `UIWhitePointAdaptivityStyle` when needed. |
| **Dark Mode** | Respect system Light/Dark/Auto; rely on Base vs. Elevated dynamic backgrounds; soften bright white image backgrounds; add subtle borders/variants for dark-on-dark icons. | Ship an app-specific appearance toggle; use opaque pure-black custom backgrounds everywhere; add desktop-tinting transparency to colored macOS control states. |
| **Liquid Glass** | Keep Liquid Glass strictly in the floating **functional layer**; use `.regular` by default; add a **35% dark dimming layer** behind `.clear` over bright media; tint only the single primary CTA background; batch custom glass inside `GlassEffectContainer`; use Scroll Edge Effects (`safeAreaBar` / `UIScrollEdgeElementContainerInteraction`). | Put Liquid Glass in the content layer (except transient slider/toggle knobs); stack **glass on glass**; tint multiple toolbar buttons; keep custom backgrounds on system bars/sheets/popovers; skip Reduce Transparency & Reduce Motion QA. |
| **Standard Materials** | Use standard materials (`ultraThin`–`thick`, `NSVisualEffectView.Material`) in the content layer; always pair with vibrant foregrounds (`UIVibrancyEffectStyle` / hierarchical SwiftUI styles). | Use `quaternaryLabel` on `thin` or `ultraThin` materials; use non-vibrant static grays (`systemGray3`) atop materials; override SwiftUI material foregrounds with custom non-hierarchical styles. |
| **Branding** | Defer to content; move brand color into the content layer beneath Liquid Glass; pair custom display fonts with system body fonts; use Onboarding for brand intros. | Plaster logos across navigation bars/screens; flood all controls with brand color; use launch screens as splash/branding ads; use Apple trademarks. |
