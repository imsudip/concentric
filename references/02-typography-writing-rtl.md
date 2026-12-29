# Apple Human Interface Guidelines — Reference Report 02: Typography, Writing, Right-to-Left (RTL) & Inclusion

> **Sources Verified (Live Apple HIG DocC JSON + Dec 2026 HIG Mirror Cross-Check):**
> - **Typography:** `https://developer.apple.com/design/human-interface-guidelines/typography` (Last HIG change log entry: December 16, 2025 — *Added emphasized weights to the Dynamic Type style specifications for each platform*; all **33/33** specification, API, tracking, and change-log tables transcribed losslessly from live DocC JSON, including `small` resolution/tracking footnotes)
> - **Writing:** `https://developer.apple.com/design/human-interface-guidelines/writing` (Last HIG change log entry: December 16, 2025 — *Clarified guidance on language patterns, and added guidance for possessive pronouns*)
> - **Right to left:** `https://developer.apple.com/design/human-interface-guidelines/right-to-left`
> - **Inclusion:** `https://developer.apple.com/design/human-interface-guidelines/inclusion`
> - **Cross-Referenced HIG Component & Pattern Pages** (for component-level capitalization, punctuation, tooltip, label color, contrast, and RTL rules): `Accessibility`, `Alerts`, `Buttons`, `Labels`, `Menus`, `The menu bar`, `Offering help` (tooltips/help tags), `Notifications`, `Lists and tables`, `Outline views`, `Boxes`, `Sliders`, `Combo boxes`, `Segmented controls`, `Tab views`, `Panels`, `Privacy`, `Widgets`, `Apple Pay`, `Game Center`, `Wallet`, `SF Symbols`, `Icons`, `Layout`, `Keyboards`.

---

## Table of Contents

1. [Part 1: Typography (`typography`)](#part-1-typography-typography)
   - [1.1 Ensuring Legibility & Platform Size Floors](#11-ensuring-legibility--platform-size-floors)
   - [1.2 Conveying Hierarchy](#12-conveying-hierarchy)
   - [1.3 System Fonts, Optical Sizing, Variable Fonts & Symbolic Traits](#13-system-fonts-optical-sizing-variable-fonts--symbolic-traits)
   - [1.4 Using Custom Fonts](#14-using-custom-fonts)
   - [1.5 Supporting Dynamic Type & Layout Adaptations](#15-supporting-dynamic-type--layout-adaptations)
   - [1.6 Platform Considerations (iOS/iPadOS, macOS, tvOS, visionOS, watchOS)](#16-platform-considerations)
   - [1.7 Complete Typography Specification Tables (All 33 Live HIG Tables)](#17-complete-typography-specification-tables)
     - [1.7.1 iOS, iPadOS Dynamic Type Sizes (`xSmall`–`xxxLarge`)](#171-ios-ipados-dynamic-type-sizes)
     - [1.7.2 iOS, iPadOS Larger Accessibility Type Sizes (`AX1`–`AX5`)](#172-ios-ipados-larger-accessibility-type-sizes)
     - [1.7.3 macOS Built-in Text Styles](#173-macos-built-in-text-styles)
     - [1.7.4 tvOS Built-in Text Styles](#174-tvos-built-in-text-styles)
     - [1.7.5 visionOS Text Styles (Official Live HIG Scope Note)](#175-visionos-text-styles-official-live-hig-scope-note)
     - [1.7.6 watchOS Dynamic Type Sizes (`xSmall`–`xxxLarge`)](#176-watchos-dynamic-type-sizes)
     - [1.7.7 watchOS Larger Accessibility Type Sizes (`AX1`–`AX3`)](#177-watchos-larger-accessibility-type-sizes)
     - [1.7.8 Complete Tracking Tables (SF Pro, SF Pro Rounded, New York, macOS, tvOS, SF Compact, SF Compact Rounded)](#178-complete-tracking-tables)
   - [1.8 Typography Resources, Videos & Change Log](#18-typography-resources-videos--change-log)
2. [Part 2: Writing (`writing` + Component Capitalization & Punctuation Rules)](#part-2-writing-writing)
   - [2.1 Core Principles (Voice, Tone, Clarity, Universality)](#21-core-principles)
   - [2.2 UX Writing Best Practices](#22-ux-writing-best-practices)
   - [2.3 Component-by-Component Capitalization & Punctuation Reference Matrix](#23-component-by-component-capitalization--punctuation-reference-matrix)
   - [2.4 System Label Color Hierarchy (`Labels` HIG)](#24-system-label-color-hierarchy-labels-hig)
   - [2.5 Writing Resources, Videos & Change Log](#25-writing-resources-videos--change-log)
3. [Part 3: Right to Left (`right-to-left`)](#part-3-right-to-left-right-to-left)
   - [3.1 System Framework Defaults](#31-system-framework-defaults)
   - [3.2 Text Alignment Rules (UI Chrome, Paragraphs, Lists)](#32-text-alignment-rules)
   - [3.3 Numbers & Characters](#33-numbers--characters)
   - [3.4 Controls & Script Optical Balancing (+2 pt Rule)](#34-controls--script-optical-balancing)
   - [3.5 Images & Meaningful Ordering](#35-images--meaningful-ordering)
   - [3.6 Interface Icons, SF Symbols & Composite Icon Balance](#36-interface-icons-sf-symbols--composite-icon-balance)
   - [3.7 Master RTL Mirroring Decision Matrix (What Flips vs. What NEVER Flips)](#37-master-rtl-mirroring-decision-matrix)
   - [3.8 RTL Resources & Videos](#38-rtl-resources--videos)
4. [Part 4: Inclusion (`inclusion`)](#part-4-inclusion-inclusion)
   - [4.1 Inclusive by Design & Dimensions of Human Perspective](#41-inclusive-by-design--dimensions-of-human-perspective)
   - [4.2 Welcoming Language](#42-welcoming-language)
   - [4.3 Being Approachable](#43-being-approachable)
   - [4.4 Gender Identity & Nongendered Representation](#44-gender-identity--nongendered-representation)
   - [4.5 People, Diversity & Relatable Settings](#45-people-diversity--relatable-settings)
   - [4.6 Avoiding Stereotypes & Culture-Specific Assumptions](#46-avoiding-stereotypes--culture-specific-assumptions)
   - [4.7 Accessibility & Disability Spectrum](#47-accessibility--disability-spectrum)
   - [4.8 Languages, Localization & Cultural Color Meanings](#48-languages-localization--cultural-color-meanings)
   - [4.9 Inclusion Resources & Videos](#49-inclusion-resources--videos)

---

# Part 1: Typography (`typography`)

> *Official abstract:* "Your typographic choices can help you display legible text, convey an information hierarchy, communicate important content, and express your brand or style."

## 1.1 Ensuring Legibility & Platform Size Floors

- **Follow platform default and minimum sizes for BOTH system and custom fonts** to maintain readability across viewing distances and conditions.
- **Weight affects legibility:** If using a custom font with a thin weight, aim for **larger than the recommended sizes** to preserve legibility (cross-reinforced in `Accessibility` HIG: *"Thicker weights are easier to read for smaller font sizes; consider increasing the font size when using a thin weight"*).

### Table 1: Recommended Default & Minimum Font Sizes by Platform

| Platform | Default size | Minimum size |
| --- | --- | --- |
| iOS, iPadOS | 17 pt | 11 pt |
| macOS | 13 pt | 10 pt |
| tvOS | 29 pt | 23 pt |
| visionOS | 17 pt | 12 pt |
| watchOS | 16 pt | 12 pt |

- **Test legibility in different contexts:** Particularly important when porting or running games/apps across platforms (e.g., landscape iPhone game overlays). If text proves hard to read during testing:
  1. Increase type size (to at least the platform recommended minimum).
  2. Increase contrast by modifying text/background colors or placing text inside visible shaded background shapes (e.g., a shaded lozenge behind labels over busy game artwork).
  3. Switch to typefaces optimized for legibility, such as the system fonts.
- **Avoid light font weights in general:** With system-provided fonts, **prefer `Regular`, `Medium`, `Semibold`, or `Bold`**. **Avoid `Ultralight`, `Thin`, and `Light`**, which can be difficult to see, especially at small text sizes.
- **Companion Legibility Benchmarks from `Accessibility` HIG (`Foundations/Accessibility.md`):**
  - **Enlargement target:** Give people the option to enlarge text by at least **200%** (**140%** in watchOS apps), via Dynamic Type or custom UI.
  - **WCAG Level AA Minimum Contrast Ratios** (used by Xcode Accessibility Inspector; HIG also notes APCA as a standard measure; must verify in both Light and Dark Mode, and support *Increase Contrast*):

| Text size | Text weight | Minimum contrast ratio |
| --- | --- | --- |
| Up to 17 pts | All | 4.5:1 |
| 18 pts | All | 3:1 |
| All | Bold | 3:1 |

---

## 1.2 Conveying Hierarchy

- **Use weight, size, and color** to emphasize important information and communicate visual hierarchy. **Preserve relative hierarchy and visual distinction** when people adjust text sizes.
- **Minimize the number of typefaces**, even in highly customized interfaces. Too many typefaces obscure hierarchy, hinder readability, and make interfaces feel inconsistent or poorly designed.
- **Prioritize important content when responding to text-size changes:** Not all text needs to scale equally when people request larger type:
  - Example 1 (Productivity UI): When increasing text size to read content inside a tabbed window, people do **not** expect the tab titles themselves to grow huge.
  - Example 2 (Games): Players care more about scaling a character's dialog than transient hit-damage numbers.

---

## 1.3 System Fonts, Optical Sizing, Variable Fonts & Symbolic Traits

Apple provides **two typeface families** supporting extensive weights, sizes, styles, and languages (downloadable at [Fonts for Apple platforms](https://developer.apple.com/fonts/)):

### Typeface Families & Variants

| Family | Classification | Variants | Rounded Variants | Notes |
| --- | --- | --- | --- | --- |
| **San Francisco (SF)** | Sans serif | `SF Pro`, `SF Compact`, `SF Arabic`, `SF Armenian`, `SF Georgian`, `SF Hebrew`, `SF Mono` | `SF Pro Rounded`, `SF Compact Rounded`, `SF Arabic Rounded`, `SF Armenian Rounded`, `SF Georgian Rounded`, `SF Hebrew Rounded` *(note: SF Mono has no rounded variant listed)* | Rounded variants coordinate with soft/rounded UI elements or provide an alternative typographic voice. Supports multiple widths including **Condensed** and **Expanded** (and **Compressed** per WWDC22/110381). |
| **New York (NY)** | Serif | `New York` | None | Designed to work well both standalone and paired alongside SF fonts. |

### Variable Fonts & Dynamic Optical Sizing

- Both **SF** and **NY** ship in the **variable font** format, combining styles in a single file and supporting continuous interpolation to create intermediate styles.
- **Optical sizing** adjusts typographic glyph designs to fit different point sizes.
- **Dynamic optical sizes** (on all Apple platforms) merge discrete optical sizes (formerly *Text* and *Display*) and weights into a single continuous design, interpolating every glyph/letterform to match the exact point size.
- **When to use discrete optical sizes:** Only when working in a design tool that does not support all variable font features.

### Weights, Widths & SF Symbols Alignment

- **Weights:** 9 weights ranging from `Ultralight` to `Black`, available in both **upright** and **italic** styles (`Ultralight`, `Thin`, `Light`, `Regular`, `Medium`, `Semibold`, `Bold`, `Heavy`, `Black`).
- **Widths (SF):** Multiple width styles, including `Condensed` and `Expanded` (WWDC22/110381 also introduces `Compressed`).
- **SF Symbols integration:** SF Symbols use equivalent weights and automatically align with San Francisco text across all weights and sizes, enabling exact weight matching between symbols and adjacent text.

### Built-in Text Styles & Symbolic Traits

- A **text style** bundles **font weight**, **point size**, and **leading** values per text size (e.g., *Body* optimizes comfortable multi-line reading; *Headline* distinguishes headings from surrounding copy).
- **Prefer built-in text styles:** Ensures consistent hierarchy, automatic Dynamic Type scaling, and larger accessibility type size support where available.
- **Symbolic traits** let you modify built-in text styles without losing Dynamic Type:
  - **Bold / Emphasized trait:** Adds weight to create another hierarchy level.
    - SwiftUI: [`bold()`](https://developer.apple.com/documentation/swiftui/text/bold())
    - UIKit: [`traitBold`](https://developer.apple.com/documentation/uikit/uifontdescriptor/symbolictraits-swift.struct/traitbold) on [`UIFontDescriptor`](https://developer.apple.com/documentation/uikit/uifontdescriptor)
    - Emphasized weights resolve to **Medium**, **Semibold**, **Bold**, or **Heavy** depending on the style and platform (see specification tables in Section 1.7).
  - **Leading trait** (SwiftUI [`leading(_:)`](https://developer.apple.com/documentation/swiftui/font/leading(_:))):
    - **Loose leading** (more vertical space between lines): Use for wide columns or long passages so readers keep their place moving line to line.
    - **Tight leading** (less vertical space between lines): Use to fit multiple lines into height-constrained containers (e.g., a list row).
    - **Hard rule:** **Avoid tight leading whenever displaying three or more lines of text**, even when vertical height is constrained.

### System Font Access & Tabular Figures / Monospaced Digits

- **Never embed system fonts** in your app or game. Access them via platform APIs:
  - SwiftUI [`Font.Design`](https://developer.apple.com/documentation/swiftui/font/design):
    - `Font.Design.default` — platform system font (SF Pro / SF Compact)
    - `Font.Design.serif` — New York
    - `Font.Design.rounded` — rounded SF variant
    - `Font.Design.monospaced` — SF Mono
- **Tabular Figures / Monospaced Digits (HIG + Official Apple API Companion Note):**
  - The live `typography` HIG page lists `SF Mono` in the San Francisco family and AppKit's `userFixedPitchFont(ofSize:)` for monospaced document text; it does **not** include a dedicated HIG paragraph on tabular figures.
  - In Apple's companion SwiftUI/UIKit/AppKit APIs, use [`Font.monospacedDigit()`](https://developer.apple.com/documentation/swiftui/font/monospaceddigit()) (SwiftUI: *"Returns a modified font that uses fixed-width digits, while leaving other characters proportionally spaced"*), `UIFont.monospacedDigitSystemFont(ofSize:weight:)` (UIKit), or `NSFont.monospacedDigitSystemFont(ofSize:weight:)` (AppKit) for counters, timers, financial figures, and tabular numeric columns so numerals align vertically without horizontal jitter during live updates.
- **Adjust tracking in interface mockups:** Running apps adjust tracking dynamically at every point size; static design mockups using variable system fonts don't need manual optical-size switching, **but do need manual tracking adjustments** using the Section 1.7.8 tables.

---

## 1.4 Using Custom Fonts

- **Ensure legibility** across viewing distances and conditions, guided by the recommended minimum font sizes for styles and weights in Section 1.7.
- **Implement full accessibility parity** manually (system fonts do this automatically):
  - Support **Dynamic Type** scaling (where available) — SwiftUI/UIKit guide: [Applying custom fonts to text](https://developer.apple.com/documentation/swiftui/applying-custom-fonts-to-text).
  - Respond when users enable **Bold Text** in Accessibility settings.
- **Games (Unity):** Use [Apple's Unity plug-ins](https://github.com/apple/unityplugins) to support Dynamic Type; if not suitable for your game, provide explicit in-game controls to let players adjust text size.

---

## 1.5 Supporting Dynamic Type & Layout Adaptations

- **Supported platforms:** iOS, iPadOS, tvOS, visionOS, and watchOS. (**macOS does NOT support Dynamic Type.**)
- **Widgets note (`Widgets` HIG):** On iOS, iPadOS, and visionOS, widgets support Dynamic Type sizes from **Large to AX5** when using SwiftUI `Font` or `Font.custom(_:size:)`.
- **Testing path (iOS/iPadOS):** `Settings > Accessibility > Display & Text Size > Larger Text` → enable **Larger Accessibility Text Sizes** and verify comfortable readability across every size (also downloadable via [Apple Design Resources](https://developer.apple.com/design/resources/)).
- **Mandatory Layout Adaptation Rules:**
  1. **Adapt layouts to ALL font sizes:** Confirm text and glyphs remain legible and unclipped at every size from `xSmall` through `AX5`.
  2. **Scale meaningful interface icons with font size:** Icons conveying important meaning must grow alongside text. Using **SF Symbols** provides automatic Dynamic Type scaling.
  3. **Minimize text truncation as font size increases:**
     - Aim to display **as much useful text at the largest accessibility size (`AX5`) as at the largest standard size (`xxxLarge`)**.
     - **Avoid truncating text in scrollable regions** unless people can open a separate view to read the rest.
     - Configure labels to wrap to as many lines as needed (UIKit [`numberOfLines`](https://developer.apple.com/documentation/uikit/uilabel/numberoflines) = `0`).
  4. **Switch from horizontal/inline layouts to vertical stacked layouts at large sizes:**
     - In horizontally constrained contexts, inline items (glyphs, timestamps, avatars) and container edges crowd text, causing truncation or overlap.
     - Detect accessibility categories (UIKit [`isAccessibilityCategory`](https://developer.apple.com/documentation/uikit/uicontentsizecategory/isaccessibilitycategory)) and **stack primary text above secondary items**.
     - *HIG Mail example:* At default size, the header places avatar/initials on the left beside a 2-line layout (sender + date on line 1; recipient + attachment glyph on line 2). At `AX5`, it stacks vertically: sender on line 1, recipient on line 2, date + attachment glyph on line 3.
  5. **Reduce column count in multicolumn layouts** at large font sizes to avoid horizontal crowding, truncation, and unreadable line lengths.
  6. **Preserve consistent information hierarchy at all sizes:** Keep primary elements near the top of a view even at very large sizes so people don't lose track of them.

---

## 1.6 Platform Considerations

### iOS & iPadOS
- **System font:** `SF Pro`. Apps can also use `New York (NY)`.
- **Dynamic Type:** Supported (`xSmall`–`xxxLarge` + `AX1`–`AX5`).

### macOS
- **System font:** `SF Pro`. `New York (NY)` is available for Mac apps built with **Mac Catalyst**.
- **Dynamic Type:** **Not supported on macOS.**
- **Dynamic System Font Variants:** Match standard system controls using AppKit `NSFont` variant APIs:

#### Table 2: macOS Dynamic System Font Variants & AppKit APIs

| Dynamic font variant | API |
| --- | --- |
| Control content | [`controlContentFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/controlcontentfont(ofsize:)) |
| Label | [`labelFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/labelfont(ofsize:)) |
| Menu | [`menuFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/menufont(ofsize:)) |
| Menu bar | [`menuBarFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/menubarfont(ofsize:)) |
| Message | [`messageFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/messagefont(ofsize:)) |
| Palette | [`paletteFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/palettefont(ofsize:)) |
| Title | [`titleBarFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/titlebarfont(ofsize:)) |
| Tool tips | [`toolTipsFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/tooltipsfont(ofsize:)) |
| Document text (user) | [`userFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/userfont(ofsize:)) |
| Monospaced document text (user fixed pitch) | [`userFixedPitchFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/userfixedpitchfont(ofsize:)) |
| Bold system font | [`boldSystemFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/boldsystemfont(ofsize:)) |
| System font | [`systemFont(ofSize:)`](https://developer.apple.com/documentation/appkit/nsfont/systemfont(ofsize:)) |

### tvOS
- **System font:** `SF Pro`. Apps can also use `New York (NY)`.
- **Dynamic Type:** Supported. Large viewing-distance baseline (default 29 pt, minimum 23 pt).

### visionOS
- **System font:** `SF Pro`. If using `New York (NY)`, you must explicitly specify the type styles you want.
- **Weight & Title Style Adaptations:**
  - Uses **bolder versions** of the Dynamic Type `Body` and `Title` styles for spatial legibility.
  - Introduces **`Extra Large Title 1`** (`Font.TextStyle.extraLargeTitle`) and **`Extra Large Title 2`** (`Font.TextStyle.extraLargeTitle2`) for wide, editorial-style layouts.
  - Use **vibrancy** to indicate hierarchy in text and symbols (see `Materials > visionOS`).
- **Prefer 2D text over 3D text:** Deeper 3D text characters are harder to read. Reserve 3D text for small decorative/attention-grabbing moments; use 2D text (little or no visual depth) for anything people must read and understand.
- **Test across spatial scales:** Pick a text style that looks good at full scale, then verify legibility as people scale windows/objects.
- **Maximize contrast:** Default system text is **white** for strong contrast against default system glass/background materials. Always test alternative text colors across varied contexts.
- **Off-background floating text:** Make text **bold** to improve legibility. **Avoid adding drop shadows** for contrast — the space may lack an appropriate surface to cast a shadow onto, and you cannot predict what shadow size/density fits the wearer's current Environment.
- **Billboarding (keep text facing the wearer):** For text anchored to a 3D point/object in space (e.g., a label floating above a virtual lamp on a physical desk), rotate the label around the **y-axis** as the wearer or object moves so the text baseline remains **perpendicular to the wearer's line of sight** and never degrades to an illegible oblique/side angle.

### watchOS
- **System font:** `SF Compact`. Apps can also use `New York (NY)`.
- **Complications font:** `SF Compact Rounded`.
- **Dynamic Type:** Supported (`xSmall`, `Small` [default 38mm], `Large` [default 40/41/42mm], `xLarge` [default 44/45/49mm], `xxLarge`, `xxxLarge`, plus `AX1`–`AX3`).

---

## 1.7 Complete Typography Specification Tables

> **Emphasized Variants Rule (All Platforms):** Display emphasized variants using symbolic traits — SwiftUI [`bold()`](https://developer.apple.com/documentation/swiftui/text/bold()) or UIKit [`traitBold`](https://developer.apple.com/documentation/uikit/uifontdescriptor/symbolictraits-swift.struct/traitbold) in [`UIFontDescriptor`](https://developer.apple.com/documentation/uikit/uifontdescriptor). Emphasized weights resolve to `Medium`, `Semibold`, `Bold`, or `Heavy` as specified in every table below.

### 1.7.1 iOS, iPadOS Dynamic Type Sizes

*Resolution note (all 7 standard tables): Point size based on image resolution of 144 ppi for @2x and 216 ppi for @3x designs.*

#### Table 3: iOS, iPadOS — `xSmall`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 31 | 38 | Bold |
| Title 1 | Regular | 25 | 31 | Bold |
| Title 2 | Regular | 19 | 24 | Bold |
| Title 3 | Regular | 17 | 22 | Semibold |
| Headline | Semibold | 14 | 19 | Semibold |
| Body | Regular | 14 | 19 | Semibold |
| Callout | Regular | 13 | 18 | Semibold |
| Subhead | Regular | 12 | 16 | Semibold |
| Footnote | Regular | 12 | 16 | Semibold |
| Caption 1 | Regular | 11 | 13 | Semibold |
| Caption 2 | Regular | 11 | 13 | Semibold |

#### Table 4: iOS, iPadOS — `Small`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 32 | 39 | Bold |
| Title 1 | Regular | 26 | 32 | Bold |
| Title 2 | Regular | 20 | 25 | Bold |
| Title 3 | Regular | 18 | 23 | Semibold |
| Headline | Semibold | 15 | 20 | Semibold |
| Body | Regular | 15 | 20 | Semibold |
| Callout | Regular | 14 | 19 | Semibold |
| Subhead | Regular | 13 | 18 | Semibold |
| Footnote | Regular | 12 | 16 | Semibold |
| Caption 1 | Regular | 11 | 13 | Semibold |
| Caption 2 | Regular | 11 | 13 | Semibold |

#### Table 5: iOS, iPadOS — `Medium`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 33 | 40 | Bold |
| Title 1 | Regular | 27 | 33 | Bold |
| Title 2 | Regular | 21 | 26 | Bold |
| Title 3 | Regular | 19 | 24 | Semibold |
| Headline | Semibold | 16 | 21 | Semibold |
| Body | Regular | 16 | 21 | Semibold |
| Callout | Regular | 15 | 20 | Semibold |
| Subhead | Regular | 14 | 19 | Semibold |
| Footnote | Regular | 12 | 16 | Semibold |
| Caption 1 | Regular | 11 | 13 | Semibold |
| Caption 2 | Regular | 11 | 13 | Semibold |

#### Table 6: iOS, iPadOS — `Large (default)`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 34 | 41 | Bold |
| Title 1 | Regular | 28 | 34 | Bold |
| Title 2 | Regular | 22 | 28 | Bold |
| Title 3 | Regular | 20 | 25 | Semibold |
| Headline | Semibold | 17 | 22 | Semibold |
| Body | Regular | 17 | 22 | Semibold |
| Callout | Regular | 16 | 21 | Semibold |
| Subhead | Regular | 15 | 20 | Semibold |
| Footnote | Regular | 13 | 18 | Semibold |
| Caption 1 | Regular | 12 | 16 | Semibold |
| Caption 2 | Regular | 11 | 13 | Semibold |

#### Table 7: iOS, iPadOS — `xLarge`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 36 | 43 | Bold |
| Title 1 | Regular | 30 | 37 | Bold |
| Title 2 | Regular | 24 | 30 | Bold |
| Title 3 | Regular | 22 | 28 | Semibold |
| Headline | Semibold | 19 | 24 | Semibold |
| Body | Regular | 19 | 24 | Semibold |
| Callout | Regular | 18 | 23 | Semibold |
| Subhead | Regular | 17 | 22 | Semibold |
| Footnote | Regular | 15 | 20 | Semibold |
| Caption 1 | Regular | 14 | 19 | Semibold |
| Caption 2 | Regular | 13 | 18 | Semibold |

#### Table 8: iOS, iPadOS — `xxLarge`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 38 | 46 | Bold |
| Title 1 | Regular | 32 | 39 | Bold |
| Title 2 | Regular | 26 | 32 | Bold |
| Title 3 | Regular | 24 | 30 | Semibold |
| Headline | Semibold | 21 | 26 | Semibold |
| Body | Regular | 21 | 26 | Semibold |
| Callout | Regular | 20 | 25 | Semibold |
| Subhead | Regular | 19 | 24 | Semibold |
| Footnote | Regular | 17 | 22 | Semibold |
| Caption 1 | Regular | 16 | 21 | Semibold |
| Caption 2 | Regular | 15 | 20 | Semibold |

#### Table 9: iOS, iPadOS — `xxxLarge`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 40 | 48 | Bold |
| Title 1 | Regular | 34 | 41 | Bold |
| Title 2 | Regular | 28 | 34 | Bold |
| Title 3 | Regular | 26 | 32 | Semibold |
| Headline | Semibold | 23 | 29 | Semibold |
| Body | Regular | 23 | 29 | Semibold |
| Callout | Regular | 22 | 28 | Semibold |
| Subhead | Regular | 21 | 28 | Semibold |
| Footnote | Regular | 19 | 24 | Semibold |
| Caption 1 | Regular | 18 | 23 | Semibold |
| Caption 2 | Regular | 17 | 22 | Semibold |

---

### 1.7.2 iOS, iPadOS Larger Accessibility Type Sizes

*Resolution note (all 5 accessibility tables): Point size based on image resolution of 144 ppi for @2x and 216 ppi for @3x designs.*

#### Table 10: iOS, iPadOS — `AX1`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 44 | 52 | Bold |
| Title 1 | Regular | 38 | 46 | Bold |
| Title 2 | Regular | 34 | 41 | Bold |
| Title 3 | Regular | 31 | 38 | Semibold |
| Headline | Semibold | 28 | 34 | Semibold |
| Body | Regular | 28 | 34 | Semibold |
| Callout | Regular | 26 | 32 | Semibold |
| Subhead | Regular | 25 | 31 | Semibold |
| Footnote | Regular | 23 | 29 | Semibold |
| Caption 1 | Regular | 22 | 28 | Semibold |
| Caption 2 | Regular | 20 | 25 | Semibold |

#### Table 11: iOS, iPadOS — `AX2`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 48 | 57 | Bold |
| Title 1 | Regular | 43 | 51 | Bold |
| Title 2 | Regular | 39 | 47 | Bold |
| Title 3 | Regular | 37 | 44 | Semibold |
| Headline | Semibold | 33 | 40 | Semibold |
| Body | Regular | 33 | 40 | Semibold |
| Callout | Regular | 32 | 39 | Semibold |
| Subhead | Regular | 30 | 37 | Semibold |
| Footnote | Regular | 27 | 33 | Semibold |
| Caption 1 | Regular | 26 | 32 | Semibold |
| Caption 2 | Regular | 24 | 30 | Semibold |

#### Table 12: iOS, iPadOS — `AX3`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 52 | 61 | Bold |
| Title 1 | Regular | 48 | 57 | Bold |
| Title 2 | Regular | 44 | 52 | Bold |
| Title 3 | Regular | 43 | 51 | Semibold |
| Headline | Semibold | 40 | 48 | Semibold |
| Body | Regular | 40 | 48 | Semibold |
| Callout | Regular | 38 | 46 | Semibold |
| Subhead | Regular | 36 | 43 | Semibold |
| Footnote | Regular | 33 | 40 | Semibold |
| Caption 1 | Regular | 32 | 39 | Semibold |
| Caption 2 | Regular | 29 | 35 | Semibold |

#### Table 13: iOS, iPadOS — `AX4`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 56 | 66 | Bold |
| Title 1 | Regular | 53 | 62 | Bold |
| Title 2 | Regular | 50 | 59 | Bold |
| Title 3 | Regular | 49 | 58 | Semibold |
| Headline | Semibold | 47 | 56 | Semibold |
| Body | Regular | 47 | 56 | Semibold |
| Callout | Regular | 44 | 52 | Semibold |
| Subhead | Regular | 42 | 50 | Semibold |
| Footnote | Regular | 38 | 46 | Semibold |
| Caption 1 | Regular | 37 | 44 | Semibold |
| Caption 2 | Regular | 34 | 41 | Semibold |

#### Table 14: iOS, iPadOS — `AX5`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 60 | 70 | Bold |
| Title 1 | Regular | 58 | 68 | Bold |
| Title 2 | Regular | 56 | 66 | Bold |
| Title 3 | Regular | 55 | 65 | Semibold |
| Headline | Semibold | 53 | 62 | Semibold |
| Body | Regular | 53 | 62 | Semibold |
| Callout | Regular | 51 | 60 | Semibold |
| Subhead | Regular | 49 | 58 | Semibold |
| Footnote | Regular | 44 | 52 | Semibold |
| Caption 1 | Regular | 43 | 51 | Semibold |
| Caption 2 | Regular | 40 | 48 | Semibold |

---

### 1.7.3 macOS Built-in Text Styles

#### Table 15: macOS Built-in Text Styles

| Text style | Weight | Size (points) | Line height (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 26 | 32 | Bold |
| Title 1 | Regular | 22 | 26 | Bold |
| Title 2 | Regular | 17 | 22 | Bold |
| Title 3 | Regular | 15 | 20 | Semibold |
| Headline | Bold | 13 | 16 | Heavy |
| Body | Regular | 13 | 16 | Semibold |
| Callout | Regular | 12 | 15 | Semibold |
| Subheadline | Regular | 11 | 14 | Semibold |
| Footnote | Regular | 10 | 13 | Semibold |
| Caption 1 | Regular | 10 | 13 | Medium |
| Caption 2 | Medium | 10 | 13 | Semibold |

*Resolution note: Point size based on image resolution of 144 ppi for @2x designs.*

---

### 1.7.4 tvOS Built-in Text Styles

#### Table 16: tvOS Built-in Text Styles

| Text style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Title 1 | Medium | 76 | 96 | Bold |
| Title 2 | Medium | 57 | 66 | Bold |
| Title 3 | Medium | 48 | 56 | Bold |
| Headline | Medium | 38 | 46 | Bold |
| Subtitle 1 | Regular | 38 | 46 | Medium |
| Callout | Medium | 31 | 38 | Bold |
| Body | Medium | 29 | 36 | Bold |
| Caption 1 | Medium | 25 | 32 | Bold |
| Caption 2 | Medium | 23 | 30 | Bold |

*Resolution note: Point size based on image resolution of 72 ppi for @1x and 144 ppi for @2x designs.*

---

### 1.7.5 visionOS Text Styles (Official Live HIG Scope Note)

- **Important verification note:** Apple's live `typography` HIG page does **not** publish a standalone numeric text-style specification table for visionOS (unlike iOS/iPadOS, macOS, tvOS, and watchOS).
- Instead, the live HIG explicitly specifies:
  1. **Default / Minimum size:** `17 pt` default / `12 pt` minimum (Table 1).
  2. **Typeface:** `SF Pro` system font (`New York` requires explicitly specifying type styles).
  3. **Text style adjustments:** visionOS uses **bolder versions** of the Dynamic Type `Body` and `Title` styles and adds **`Extra Large Title 1`** (`Font.TextStyle.extraLargeTitle`) and **`Extra Large Title 2`** (`Font.TextStyle.extraLargeTitle2`) for wide, editorial-style layouts.
  4. **Tracking:** visionOS shares the **iOS, iPadOS, visionOS tracking values** tables (Tables 26–28 below).

---

### 1.7.6 watchOS Dynamic Type Sizes

*(Note: watchOS skips `Medium` and maps case sizes directly to default categories: `Small` = 38mm, `Large` = 40mm/41mm/42mm, `xLarge` = 44mm/45mm/49mm.)*

#### Table 17: watchOS — `xSmall`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 30 | 32.5 | Bold |
| Title 1 | Regular | 28 | 30.5 | Semibold |
| Title 2 | Regular | 24 | 26.5 | Semibold |
| Title 3 | Regular | 17 | 19.5 | Semibold |
| Headline | Semibold | 14 | 16.5 | Semibold |
| Body | Regular | 14 | 16.5 | Semibold |
| Caption 1 | Regular | 13 | 15.5 | Semibold |
| Caption 2 | Regular | 12 | 14.5 | Semibold |
| Footnote 1 | Regular | 11 | 13.5 | Semibold |
| Footnote 2 | Regular | 10 | 12.5 | Semibold |

#### Table 18: watchOS — `Small (default 38mm)`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 32 | 34.5 | Bold |
| Title 1 | Regular | 30 | 32.5 | Semibold |
| Title 2 | Regular | 26 | 28.5 | Semibold |
| Title 3 | Regular | 18 | 20.5 | Semibold |
| Headline | Semibold | 15 | 17.5 | Semibold |
| Body | Regular | 15 | 17.5 | Semibold |
| Caption 1 | Regular | 14 | 16.5 | Semibold |
| Caption 2 | Regular | 13 | 15.5 | Semibold |
| Footnote 1 | Regular | 12 | 14.5 | Semibold |
| Footnote 2 | Regular | 11 | 13.5 | Semibold |

#### Table 19: watchOS — `Large (default 40mm/41mm/42mm)`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 36 | 38.5 | Bold |
| Title 1 | Regular | 34 | 36.5 | Semibold |
| Title 2 | Regular | 28 | 30.5 | Semibold |
| Title 3 | Regular | 19 | 21.5 | Semibold |
| Headline | Semibold | 16 | 18.5 | Semibold |
| Body | Regular | 16 | 18.5 | Semibold |
| Caption 1 | Regular | 15 | 17.5 | Semibold |
| Caption 2 | Regular | 14 | 16.5 | Semibold |
| Footnote 1 | Regular | 13 | 15.5 | Semibold |
| Footnote 2 | Regular | 12 | 14.5 | Semibold |

#### Table 20: watchOS — `xLarge (default 44mm/45mm/49mm)`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 40 | 42.5 | Bold |
| Title 1 | Regular | 38 | 40.5 | Semibold |
| Title 2 | Regular | 30 | 32.5 | Semibold |
| Title 3 | Regular | 20 | 22.5 | Semibold |
| Headline | Semibold | 17 | 19.5 | Semibold |
| Body | Regular | 17 | 19.5 | Semibold |
| Caption 1 | Regular | 16 | 18.5 | Semibold |
| Caption 2 | Regular | 15 | 17.5 | Semibold |
| Footnote 1 | Regular | 14 | 16.5 | Semibold |
| Footnote 2 | Regular | 13 | 15.5 | Semibold |

#### Table 21: watchOS — `xxLarge`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 41 | 43.5 | Bold |
| Title 1 | Regular | 39 | 41.5 | Semibold |
| Title 2 | Regular | 31 | 33.5 | Semibold |
| Title 3 | Regular | 21 | 23.5 | Semibold |
| Headline | Semibold | 18 | 20.5 | Semibold |
| Body | Regular | 18 | 20.5 | Semibold |
| Caption 1 | Regular | 17 | 19.5 | Semibold |
| Caption 2 | Regular | 16 | 18.5 | Semibold |
| Footnote 1 | Regular | 15 | 17.5 | Semibold |
| Footnote 2 | Regular | 14 | 16.5 | Semibold |

#### Table 22: watchOS — `xxxLarge`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 42 | 44.5 | Bold |
| Title 1 | Regular | 40 | 42.5 | Semibold |
| Title 2 | Regular | 32 | 34.5 | Semibold |
| Title 3 | Regular | 22 | 24.5 | Semibold |
| Headline | Semibold | 19 | 21.5 | Semibold |
| Body | Regular | 19 | 21.5 | Semibold |
| Caption 1 | Regular | 18 | 20.5 | Semibold |
| Caption 2 | Regular | 17 | 19.5 | Semibold |
| Footnote 1 | Regular | 16 | 18.5 | Semibold |
| Footnote 2 | Regular | 15 | 17.5 | Semibold |

---

### 1.7.7 watchOS Larger Accessibility Type Sizes

#### Table 23: watchOS — `AX1`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 44 | 46.5 | Bold |
| Title 1 | Regular | 42 | 44.5 | Semibold |
| Title 2 | Regular | 34 | 41 | Semibold |
| Title 3 | Regular | 24 | 26.5 | Semibold |
| Headline | Semibold | 21 | 23.5 | Semibold |
| Body | Regular | 21 | 23.5 | Semibold |
| Caption 1 | Regular | 18 | 20.5 | Semibold |
| Caption 2 | Regular | 17 | 19.5 | Semibold |
| Footnote 1 | Regular | 16 | 18.5 | Semibold |
| Footnote 2 | Regular | 15 | 17.5 | Semibold |

#### Table 24: watchOS — `AX2`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 45 | 47.5 | Bold |
| Title 1 | Regular | 43 | 46 | Semibold |
| Title 2 | Regular | 35 | 37.5 | Semibold |
| Title 3 | Regular | 25 | 27.5 | Semibold |
| Headline | Semibold | 22 | 24.5 | Semibold |
| Body | Regular | 22 | 24.5 | Semibold |
| Caption 1 | Regular | 19 | 21.5 | Semibold |
| Caption 2 | Regular | 18 | 20.5 | Semibold |
| Footnote 1 | Regular | 17 | 19.5 | Semibold |
| Footnote 2 | Regular | 16 | 17.5 | Semibold |

#### Table 25: watchOS — `AX3`

| Style | Weight | Size (points) | Leading (points) | Emphasized weight |
| --- | --- | --- | --- | --- |
| Large Title | Regular | 46 | 48.5 | Bold |
| Title 1 | Regular | 44 | 47 | Semibold |
| Title 2 | Regular | 36 | 38.5 | Semibold |
| Title 3 | Regular | 26 | 28.5 | Semibold |
| Headline | Semibold | 23 | 25.5 | Semibold |
| Body | Regular | 23 | 25.5 | Semibold |
| Caption 1 | Regular | 20 | 22.5 | Semibold |
| Caption 2 | Regular | 19 | 21.5 | Semibold |
| Footnote 1 | Regular | 18 | 20.5 | Semibold |
| Footnote 2 | Regular | 17 | 19.5 | Semibold |

---

### 1.7.8 Complete Tracking Tables

> **Official Footnote & Scope Verification Notes:**
> - **SF Mono:** Apple's live `typography` HIG page does **not** publish a separate tracking table for `SF Mono` (because monospace advance widths are fixed; the live HIG publishes exactly 7 tracking tables: `SF Pro`, `SF Pro Rounded`, `New York` for iOS/iPadOS/visionOS; `macOS tracking values`; `tvOS tracking values`; `SF Compact` and `SF Compact Rounded` for watchOS).
> - **Verbatim Source Fidelity Note (Rows `52 pt` & `53 pt`):** In Apple's live DocC JSON, iOS/iPadOS/visionOS `SF Pro` lists `52 pt -> +0.33` and `53 pt -> +0.31`, whereas both `macOS tracking values` and `tvOS tracking values` list `52 pt -> +0.31` and `53 pt -> +0.33`. Similarly, `New York` at `11 pt` prints `+.12` and at `15 pt` prints `+0` / `+0.00`. All values below are preserved **character-for-character** from Apple's live JSON.

#### iOS, iPadOS, visionOS Tracking Values

##### Table 26: iOS, iPadOS, visionOS — `SF Pro`

| Size (points) | Tracking (1/1000 em) | Tracking (points) |
| --- | --- | --- |
| 6 | +41 | +0.24 |
| 7 | +34 | +0.23 |
| 8 | +26 | +0.21 |
| 9 | +19 | +0.17 |
| 10 | +12 | +0.12 |
| 11 | +6 | +0.06 |
| 12 | 0 | 0.0 |
| 13 | -6 | -0.08 |
| 14 | -11 | -0.15 |
| 15 | -16 | -0.23 |
| 16 | -20 | -0.31 |
| 17 | -26 | -0.43 |
| 18 | -25 | -0.44 |
| 19 | -24 | -0.45 |
| 20 | -23 | -0.45 |
| 21 | -18 | -0.36 |
| 22 | -12 | -0.26 |
| 23 | -4 | -0.10 |
| 24 | +3 | +0.07 |
| 25 | +6 | +0.15 |
| 26 | +8 | +0.22 |
| 27 | +11 | +0.29 |
| 28 | +14 | +0.38 |
| 29 | +14 | +0.40 |
| 30 | +14 | +0.40 |
| 31 | +13 | +0.39 |
| 32 | +13 | +0.41 |
| 33 | +12 | +0.40 |
| 34 | +12 | +0.40 |
| 35 | +11 | +0.38 |
| 36 | +10 | +0.37 |
| 37 | +10 | +0.36 |
| 38 | +10 | +0.37 |
| 39 | +10 | +0.38 |
| 40 | +10 | +0.37 |
| 41 | +9 | +0.36 |
| 42 | +9 | +0.37 |
| 43 | +9 | +0.38 |
| 44 | +8 | +0.37 |
| 45 | +8 | +0.35 |
| 46 | +8 | +0.36 |
| 47 | +8 | +0.37 |
| 48 | +8 | +0.35 |
| 49 | +7 | +0.33 |
| 50 | +7 | +0.34 |
| 51 | +7 | +0.35 |
| 52 | +6 | +0.33 |
| 53 | +6 | +0.31 |
| 54 | +6 | +0.32 |
| 56 | +6 | +0.30 |
| 58 | +5 | +0.28 |
| 60 | +4 | +0.26 |
| 62 | +4 | +0.24 |
| 64 | +4 | +0.22 |
| 66 | +3 | +0.19 |
| 68 | +2 | +0.17 |
| 70 | +2 | +0.14 |
| 72 | +2 | +0.14 |
| 76 | +1 | +0.07 |
| 80 | 0 | 0 |
| 84 | 0 | 0 |
| 88 | 0 | 0 |
| 92 | 0 | 0 |
| 96 | 0 | 0 |

*Note: Not all apps express tracking values as 1/1000 em. Point size based on image resolution of 144 ppi for @2x and 216 ppi for @3x designs.*

##### Table 27: iOS, iPadOS, visionOS — `SF Pro Rounded`

| Size (points) | Tracking (1/1000 em) | Tracking (points) |
| --- | --- | --- |
| 6 | +87 | +0.51 |
| 7 | +80 | +0.54 |
| 8 | +72 | +0.57 |
| 9 | +65 | +0.57 |
| 10 | +58 | +0.57 |
| 11 | +52 | +0.56 |
| 12 | +46 | +0.54 |
| 13 | +40 | +0.51 |
| 14 | +35 | +0.48 |
| 15 | +30 | +0.44 |
| 16 | +26 | +0.41 |
| 17 | +22 | +0.37 |
| 18 | +21 | +0.37 |
| 19 | +20 | +0.37 |
| 20 | +18 | +0.36 |
| 21 | +17 | +0.35 |
| 22 | +16 | +0.34 |
| 23 | +16 | +0.35 |
| 24 | +15 | +0.35 |
| 25 | +14 | +0.35 |
| 26 | +14 | +0.36 |
| 27 | +14 | +0.36 |
| 28 | +13 | +0.36 |
| 29 | +13 | +0.37 |
| 30 | +12 | +0.37 |
| 31 | +12 | +0.36 |
| 32 | +12 | +0.38 |
| 33 | +12 | +0.39 |
| 34 | +12 | +0.38 |
| 35 | +11 | +0.38 |
| 36 | +11 | +0.39 |
| 37 | +10 | +0.38 |
| 38 | +10 | +0.39 |
| 39 | +10 | +0.38 |
| 40 | +10 | +0.39 |
| 41 | +10 | +0.38 |
| 42 | +10 | +0.39 |
| 43 | +9 | +0.38 |
| 44 | +8 | +0.37 |
| 45 | +8 | +0.37 |
| 46 | +8 | +0.36 |
| 47 | +8 | +0.37 |
| 48 | +8 | +0.35 |
| 49 | +8 | +0.36 |
| 50 | +7 | +0.34 |
| 51 | +6 | +0.32 |
| 52 | +6 | +0.33 |
| 53 | +6 | +0.31 |
| 54 | +6 | +0.32 |
| 56 | +6 | +0.30 |
| 58 | +4 | +0.25 |
| 60 | +4 | +0.23 |
| 62 | +4 | +0.21 |
| 64 | +3 | +0.19 |
| 66 | +2 | +0.16 |
| 68 | +2 | +0.13 |
| 70 | +2 | +0.14 |
| 72 | +2 | +0.11 |
| 76 | +1 | +0.07 |
| 80 | 0 | 0.00 |
| 84 | 0 | 0.00 |
| 88 | 0 | 0.00 |
| 92 | 0 | 0.00 |
| 96 | 0 | 0.00 |

*Note: Not all apps express tracking values as 1/1000 em. Point size based on image resolution of 144 ppi for @2x and 216 ppi for @3x designs.*

##### Table 28: iOS, iPadOS, visionOS — `New York`

| Size (points) | Tracking (1/1000 em) | Tracking (points) |
| --- | --- | --- |
| 6 | +40 | +0.23 |
| 7 | +32 | +0.22 |
| 8 | +25 | +0.20 |
| 9 | +20 | +0.18 |
| 10 | +16 | +0.15 |
| 11 | +11 | +.12 |
| 12 | +6 | +0.07 |
| 13 | +4 | +0.05 |
| 14 | +2 | +0.03 |
| 15 | +0 | +0.00 |
| 16 | -2 | -0.03 |
| 17 | -4 | -0.07 |
| 18 | -6 | -0.11 |
| 19 | -8 | -0.15 |
| 20 | -10 | -0.20 |
| 21 | -10 | -0.21 |
| 22 | -10 | -0.23 |
| 23 | -11 | -0.25 |
| 24 | -11 | -0.26 |
| 25 | -11 | -0.27 |
| 26 | -12 | -0.29 |
| 27 | -12 | -0.32 |
| 28 | -12 | -0.33 |
| 29 | -12 | -0.34 |
| 30 | -12 | -0.37 |
| 31 | -13 | -0.39 |
| 32 | -13 | -0.41 |
| 33 | -13 | -0.42 |
| 34 | -14 | -0.45 |
| 35 | -14 | -0.48 |
| 36 | -14 | -0.49 |
| 38 | -14 | -0.52 |
| 40 | -14 | -0.55 |
| 42 | -14 | -0.57 |
| 44 | -14 | -0.62 |
| 46 | -14 | -0.65 |
| 48 | -14 | -0.68 |
| 50 | -14 | -0.71 |
| 52 | -14 | -0.74 |
| 54 | -15 | -0.79 |
| 58 | -15 | -0.85 |
| 62 | -15 | -0.91 |
| 66 | -15 | -0.97 |
| 70 | -16 | -1.06 |
| 72 | -16 | -1.09 |
| 80 | -16 | -1.21 |
| 88 | -16 | -1.33 |
| 96 | -16 | -1.50 |
| 100 | -16 | -1.56 |
| 120 | -16 | -1.88 |
| 140 | -16 | -2.26 |
| 160 | -16 | -2.58 |
| 180 | -17 | -2.99 |
| 200 | -17 | -3.32 |
| 220 | -18 | -3.76 |
| 240 | -18 | -4.22 |
| 260 | -18 | -4.57 |

*Note: Not all apps express tracking values as 1/1000 em. Point size based on image resolution of 144 ppi for @2x and 216 ppi for @3x designs.*

#### macOS Tracking Values

##### Table 29: macOS Tracking Values (`SF Pro`)

| Size (points) | Tracking (1/1000 em) | Tracking (points) |
| --- | --- | --- |
| 6 | +41 | +0.24 |
| 7 | +34 | +0.23 |
| 8 | +26 | +0.21 |
| 9 | +19 | +0.17 |
| 10 | +12 | +0.12 |
| 11 | +6 | +0.06 |
| 12 | 0 | 0.0 |
| 13 | -6 | -0.08 |
| 14 | -11 | -0.15 |
| 15 | -16 | -0.23 |
| 16 | -20 | -0.31 |
| 17 | -26 | -0.43 |
| 18 | -25 | -0.44 |
| 19 | -24 | -0.45 |
| 20 | -23 | -0.45 |
| 21 | -18 | -0.36 |
| 22 | -12 | -0.26 |
| 23 | -4 | -0.10 |
| 24 | +3 | +0.07 |
| 25 | +6 | +0.15 |
| 26 | +8 | +0.22 |
| 27 | +11 | +0.29 |
| 28 | +14 | +0.38 |
| 29 | +14 | +0.40 |
| 30 | +14 | +0.40 |
| 31 | +13 | +0.39 |
| 32 | +13 | +0.41 |
| 33 | +12 | +0.40 |
| 34 | +12 | +0.40 |
| 35 | +11 | +0.38 |
| 36 | +10 | +0.37 |
| 37 | +10 | +0.36 |
| 38 | +10 | +0.37 |
| 39 | +10 | +0.38 |
| 40 | +10 | +0.37 |
| 41 | +9 | +0.36 |
| 42 | +9 | +0.37 |
| 43 | +9 | +0.38 |
| 44 | +8 | +0.37 |
| 45 | +8 | +0.35 |
| 46 | +8 | +0.36 |
| 47 | +8 | +0.37 |
| 48 | +8 | +0.35 |
| 49 | +7 | +0.33 |
| 50 | +7 | +0.34 |
| 51 | +7 | +0.35 |
| 52 | +6 | +0.31 |
| 53 | +6 | +0.33 |
| 54 | +6 | +0.32 |
| 56 | +6 | +0.30 |
| 58 | +5 | +0.28 |
| 60 | +4 | +0.26 |
| 62 | +4 | +0.24 |
| 64 | +4 | +0.22 |
| 66 | +3 | +0.19 |
| 68 | +2 | +0.17 |
| 70 | +2 | +0.14 |
| 72 | +2 | +0.14 |
| 76 | +1 | +0.07 |
| 80 | 0 | 0 |
| 84 | 0 | 0 |
| 88 | 0 | 0 |
| 92 | 0 | 0 |
| 96 | 0 | 0 |

*Note: Not all apps express tracking values as 1/1000 em. Point size based on image resolution of 144 ppi for @2x and 216 ppi for @3x designs.*

#### tvOS Tracking Values

##### Table 30: tvOS Tracking Values (`SF Pro`)

| Size (points) | Tracking (1/1000 em) | Tracking (points) |
| --- | --- | --- |
| 6 | +41 | +0.24 |
| 7 | +34 | +0.23 |
| 8 | +26 | +0.21 |
| 9 | +19 | +0.17 |
| 10 | +12 | +0.12 |
| 11 | +6 | +0.06 |
| 12 | 0 | 0.0 |
| 13 | -6 | -0.08 |
| 14 | -11 | -0.15 |
| 15 | -16 | -0.23 |
| 16 | -20 | -0.31 |
| 17 | -26 | -0.43 |
| 18 | -25 | -0.44 |
| 19 | -24 | -0.45 |
| 20 | -23 | -0.45 |
| 21 | -18 | -0.36 |
| 22 | -12 | -0.26 |
| 23 | -4 | -0.10 |
| 24 | +3 | +0.07 |
| 25 | +6 | +0.15 |
| 26 | +8 | +0.22 |
| 27 | +11 | +0.29 |
| 28 | +14 | +0.38 |
| 29 | +14 | +0.40 |
| 30 | +14 | +0.40 |
| 31 | +13 | +0.39 |
| 32 | +13 | +0.41 |
| 33 | +12 | +0.40 |
| 34 | +12 | +0.40 |
| 35 | +11 | +0.38 |
| 36 | +10 | +0.37 |
| 37 | +10 | +0.36 |
| 38 | +10 | +0.37 |
| 39 | +10 | +0.38 |
| 40 | +10 | +0.37 |
| 41 | +9 | +0.36 |
| 42 | +9 | +0.37 |
| 43 | +9 | +0.38 |
| 44 | +8 | +0.37 |
| 45 | +8 | +0.35 |
| 46 | +8 | +0.36 |
| 47 | +8 | +0.37 |
| 48 | +8 | +0.35 |
| 49 | +7 | +0.33 |
| 50 | +7 | +0.34 |
| 51 | +7 | +0.35 |
| 52 | +6 | +0.31 |
| 53 | +6 | +0.33 |
| 54 | +6 | +0.32 |
| 56 | +6 | +0.30 |
| 58 | +5 | +0.28 |
| 60 | +4 | +0.26 |
| 62 | +4 | +0.24 |
| 64 | +4 | +0.22 |
| 66 | +3 | +0.19 |
| 68 | +2 | +0.17 |
| 70 | +2 | +0.14 |
| 72 | +2 | +0.14 |
| 76 | +1 | +0.07 |
| 80 | 0 | 0 |
| 84 | 0 | 0 |
| 88 | 0 | 0 |
| 92 | 0 | 0 |
| 96 | 0 | 0 |

*Note: Not all apps express tracking values as 1/1000 em. Point size based on image resolution of 144 ppi for @2x and 216 ppi for @3x designs.*

#### watchOS Tracking Values

##### Table 31: watchOS — `SF Compact`

| Size (points) | Tracking (1/1000 em) | Tracking (points) |
| --- | --- | --- |
| 6 | +50 | +0.29 |
| 7 | +30 | +0.21 |
| 8 | +30 | +0.23 |
| 9 | +30 | +0.26 |
| 10 | +30 | +0.29 |
| 11 | +24 | +0.26 |
| 12 | +20 | +0.23 |
| 13 | +16 | +0.20 |
| 14 | +14 | +0.19 |
| 15 | +4 | +0.06 |
| 16 | 0 | 0.00 |
| 17 | -4 | -0.07 |
| 18 | -8 | -0.14 |
| 19 | -12 | -0.22 |
| 20 | 0 | 0.00 |
| 21 | -2 | -0.04 |
| 22 | -4 | -0.09 |
| 23 | -6 | -0.13 |
| 24 | -8 | -0.19 |
| 25 | -10 | -0.24 |
| 26 | -11 | -0.28 |
| 27 | -12 | -0.30 |
| 28 | -12 | -0.34 |
| 29 | -14 | -0.38 |
| 30 | -14 | -0.42 |
| 31 | -15 | -0.45 |
| 32 | -16 | -0.50 |
| 33 | -17 | -0.55 |
| 34 | -18 | -0.60 |
| 35 | -18 | -0.63 |
| 36 | -20 | -0.69 |
| 37 | -20 | -0.72 |
| 38 | -20 | -0.74 |
| 39 | -20 | -0.76 |
| 40 | -20 | -0.78 |
| 41 | -20 | -0.80 |
| 42 | -20 | -0.82 |
| 43 | -20 | -0.84 |
| 44 | -20 | -0.86 |
| 45 | -20 | -0.88 |
| 46 | -20 | -0.92 |
| 47 | -20 | -0.94 |
| 48 | -20 | -0.96 |
| 49 | -21 | -1.00 |
| 50 | -21 | -1.03 |
| 51 | -21 | -1.05 |
| 52 | -21 | -1.07 |
| 53 | -22 | -1.11 |
| 54 | -22 | -1.13 |
| 56 | -22 | -1.20 |
| 58 | -22 | -1.25 |
| 60 | -22 | -1.32 |
| 62 | -22 | -1.36 |
| 64 | -23 | -1.44 |
| 66 | -24 | -1.51 |
| 68 | -24 | -1.56 |
| 70 | -24 | -1.64 |
| 72 | -24 | -1.69 |
| 76 | -25 | -1.86 |
| 80 | -26 | -1.99 |
| 84 | -26 | -2.13 |
| 88 | -26 | -2.28 |
| 92 | -28 | -2.47 |
| 96 | -28 | -2.62 |

*Note: Not all apps express tracking values as 1/1000 em. Point size based on image resolution of 144 ppi for @2x designs.*

##### Table 32: watchOS — `SF Compact Rounded`

| Size (points) | Tracking (1/1000 em) | Tracking (points) |
| --- | --- | --- |
| 6 | +28 | +0.16 |
| 7 | +26 | +0.18 |
| 8 | +24 | +0.19 |
| 9 | +22 | +0.19 |
| 10 | +20 | +0.20 |
| 11 | +18 | +0.19 |
| 12 | +16 | +0.19 |
| 13 | +14 | +0.18 |
| 14 | +12 | +0.16 |
| 15 | +10 | +0.15 |
| 16 | +8 | +0.12 |
| 17 | +6 | +0.10 |
| 18 | +4 | +0.07 |
| 19 | +2 | +0.04 |
| 20 | 0 | 0.00 |
| 21 | -2 | -0.04 |
| 22 | -4 | -0.09 |
| 23 | -6 | -0.13 |
| 24 | -8 | -0.19 |
| 25 | -10 | -0.24 |
| 26 | -11 | -0.28 |
| 27 | -12 | -0.30 |
| 28 | -12 | -0.34 |
| 29 | -14 | -0.38 |
| 30 | -14 | -0.42 |
| 31 | -15 | -0.45 |
| 32 | -16 | -0.50 |
| 33 | -17 | -0.55 |
| 34 | -18 | -0.60 |
| 35 | -18 | -0.63 |
| 36 | -20 | -0.69 |
| 37 | -20 | -0.72 |
| 38 | -20 | -0.74 |
| 39 | -20 | -0.76 |
| 40 | -20 | -0.78 |
| 41 | -20 | -0.80 |
| 42 | -20 | -0.82 |
| 43 | -20 | -0.84 |
| 44 | -20 | -0.86 |
| 45 | -20 | -0.88 |
| 46 | -20 | -0.92 |
| 47 | -20 | -0.94 |
| 48 | -20 | -0.96 |
| 49 | -21 | -1.00 |
| 50 | -21 | -1.03 |
| 51 | -21 | -1.05 |
| 52 | -21 | -1.07 |
| 53 | -22 | -1.11 |
| 54 | -22 | -1.13 |
| 56 | -22 | -1.20 |
| 58 | -22 | -1.25 |
| 60 | -22 | -1.32 |
| 62 | -22 | -1.36 |
| 64 | -23 | -1.44 |
| 66 | -24 | -1.51 |
| 68 | -24 | -1.56 |
| 70 | -24 | -1.64 |
| 72 | -24 | -1.69 |
| 76 | -25 | -1.86 |
| 80 | -26 | -1.99 |
| 84 | -26 | -2.13 |
| 88 | -26 | -2.28 |
| 92 | -28 | -2.47 |
| 96 | -28 | -2.62 |

*Note: Not all apps express tracking values as 1/1000 em. Point size based on image resolution of 144 ppi for @2x designs.*

---

## 1.8 Typography Resources, Videos & Change Log

- **Related HIG & Downloads:** [Fonts for Apple platforms](https://developer.apple.com/fonts/), [SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols)
- **Developer Documentation:** [Text input and output (SwiftUI)](https://developer.apple.com/documentation/swiftui/text-input-and-output), [Text display and fonts (UIKit)](https://developer.apple.com/documentation/uikit/text-display-and-fonts), [Fonts (AppKit)](https://developer.apple.com/documentation/appkit/fonts)
- **WWDC Videos Referenced:**
  - [WWDC24 10074 — Get started with Dynamic Type](https://developer.apple.com/videos/play/wwdc2024/10074) (fundamentals, SwiftUI/UIKit scaling, Large Content Viewer for navigation controls)
  - [WWDC22 110381 — Meet the expanded San Francisco font family](https://developer.apple.com/videos/play/wwdc2022/110381) (Condensed, Compressed, Expanded widths; SF Arabic & SF Arabic Rounded)
  - [WWDC20 10175 — The details of UI typography](https://developer.apple.com/videos/play/wwdc2020/10175) (variable fonts, optical sizes, weights, Dynamic Type with custom fonts)

### Table 33: Typography HIG Change Log

| Date | Changes |
| --- | --- |
| December 16, 2025 | Added emphasized weights to the Dynamic Type style specifications for each platform. |
| March 7, 2025 | Expanded guidance for Dynamic Type. |
| June 10, 2024 | Added guidance for using Apple’s Unity plug-ins to support Dynamic Type in a Unity-based game and enhanced guidance on billboarding in a visionOS app or game. |
| September 12, 2023 | Added artwork illustrating system font weights, and clarified tvOS specification table descriptions. |
| June 21, 2023 | Updated to include guidance for visionOS. |

---

# Part 2: Writing (`writing`)

> *Official abstract:* "The words you choose within your app are an essential part of its user experience."

## 2.1 Core Principles

1. **Determine your app's voice:**
   - Identify who you are talking to, what vocabulary is familiar to them, and how you want them to feel (e.g., trust & stability for a banking app vs. excitement & fun for a game).
   - **Maintain a common-terms glossary** and reference it to keep terminology consistent across the entire app so the experience feels cohesive.
2. **Match your tone to the context:**
   - Voice stays constant; **tone adapts** to what people are doing both in the physical world and inside the app.
   - Situational context determines both wording and onscreen presentation.
   - *Official Apple Watch contrast examples:*
     - **Serious/Urgent (Fall Detection):** *"It looks like you've taken a hard fall."* — straightforward and direct.
     - **Celebratory (Activity):** *"You set a personal record for your longest daily Move streak, 35 days!"* — light and congratulatory.
3. **Be clear and concise:**
   - Choose easily understood words that convey the exact meaning.
   - Audit every single word to verify it needs to be there; if fewer words work, cut the rest.
   - **Read your writing out loud** whenever in doubt.
4. **Write for everyone:**
   - Use simple, plain language designed for **accessibility** (VoiceOver) and **localization**.
   - Avoid jargon and gendered terminology (cross-references: [Apple Style Guide — Writing inclusively](https://help.apple.com/applestyleguide/#/apdcb2a65d68), `VoiceOver`, `Localization`).

---

## 2.2 UX Writing Best Practices

- **Consider each screen's purpose & information order:**
  - Put the **most important information first**.
  - Format text for scannability.
  - If conveying more than one idea, consider splitting across multiple screens and designing the narrative flow across screens.
- **Be action oriented:**
  - Use **active voice** and clear labels.
  - For **buttons and links**, almost always **start with / use a verb**.
  - Prioritize clarity over cuteness/cleverness (e.g., prefer **"Send"** over *"Let's do it!"*).
  - For **links**, **never use "Click here"**; use descriptive phrases (e.g., *"Learn more about UX Writing"*) — critical for screen-reader (VoiceOver) navigation.
- **Build language patterns:**
  - Consistent recurring patterns build familiarity and make ongoing UI copywriting easier and more cohesive.
- **Adopt capitalization rules aligned with your style and apply them consistently:**
  - **Title case** = more formal; **Sentence case** = more casual.
  - Choose one style per UI element type and enforce it consistently across the entire app (e.g., title case for all alerts or sentence case for all headlines), while respecting component-specific HIG rules (see Section 2.3).
- **Use consistent language throughout multistep flows:**
  - Start a flow clearly (e.g., **"Get Started"**).
  - Step forward consistently: either hint at the next step or use uniform terms like **"Continue"** or **"Next"** — don't mix them arbitrarily.
  - Signal completion unambiguously (e.g., **"Done"**).
- **Use possessive pronouns sparingly (updated Dec 16, 2025):**
  - *My* and *your* are often redundant — **"Favorites"** is more succinct than *"Your Favorites"*.
  - If you do use possessive pronouns, use them **consistently** and **never switch perspectives** (don't mix *My* and *Your* for the same person).
  - **Avoid *we* altogether** in UI copy because it's ambiguous who "we" refers to — especially in error messages (prefer **"Unable to load content"** over *"We're having trouble loading this content"*). *(Note nuance with `Inclusion` HIG Section 4.2: if a brand ever uses "we/our", reserve it strictly for the company/software, never to imply an overly personal relationship.)*
- **Write for how people use each device:**
  - Keep core terminology consistent across devices, but **adapt interaction verbs to the platform's input method** (e.g., never say *"click"* on touch devices like iPhone/iPad when you mean **"tap"**, and never say *"tap"* for a Mac menu item).
  - Account for **screen size, privacy, and viewing distance:**
    - **iPhone & Apple Watch:** Personal devices allowing personalization, but small screens demand strict brevity.
    - **Apple TV (tvOS):** Shared living-room spaces where multiple people may view the screen (be mindful who you address) AND large viewing distances require large text, which also demands brevity.
- **Provide clear next steps on empty / blank screens:**
  - Empty states (completed to-do list, empty bookmarks folder) welcome and educate users while expressing voice.
  - Always guide users on what to do next and include a **button or link** to take action when possible.
  - Because empty states are **temporary**, never place crucial persistent information inside them.
- **Write clear, blameless, actionable error messages:**
  - Prevent errors first.
  - Display errors **as close to the problem as possible**.
  - **Avoid blame** and clearly state **how to fix the issue** (prefer **"Choose a password with at least 8 characters."** over *"That password is too short"*).
  - **Avoid cute/insincere interjections** like *"oops!"* or *"uh-oh"*.
  - If copy alone can't resolve a widespread error, **redesign the interaction**.
- **Choose the right delivery method:**
  - Match urgency, importance, whether immediate action is required, and how much context is needed to the right component (`Notifications`, `Alerts`, `Action sheets`) with an appropriate tone.
- **Keep settings labels clear and simple:**
  - Label practically; add an explanation only if the label alone isn't self-explanatory.
  - **Describe what a setting does when turned ON** — people infer the OFF state (e.g., Apple Watch Handwashing Timer: *"Apple Watch can detect when you're washing your hands and start a 20-second timer."* — no need to state it won't start when off).
  - When directing people to a setting, **provide a direct link or button** instead of describing where to navigate to find it.
- **Show hints and constructive inline validation in text fields:**
  - Label all fields clearly; supply **hint/placeholder text** showing expected format (e.g., `"name@example.com"`) or describing the field (e.g., `"Your name"`).
  - Display validation errors **right next to the field**.
  - Instruct positively instead of scolding (prefer **"Use only letters for your name"** over *"Don't use numbers or symbols"*).
  - Avoid robotic, unhelpful messages like *"Invalid name"*.

---

## 2.3 Component-by-Component Capitalization & Punctuation Reference Matrix

Because Apple's `Writing` page delegates component-specific capitalization and punctuation rules to individual HIG component/pattern pages, the matrix below consolidates **every exact rule from the live Apple HIG** across UI elements:

| UI Component / Element | Capitalization | Punctuation Rules | Copy & Structure Rules | Source HIG Page |
| --- | --- | --- | --- | --- |
| **Alert Title (complete sentence)** | **Sentence-style** | **Include appropriate ending punctuation** (e.g., period or question mark) | Clear, specific (what happened, context, why); avoid `"Error"` or `"Error 329347 occurred"`; avoid wrapping past 2 lines. | `Alerts` |
| **Alert Title (sentence fragment)** | **Title-style** | **No ending punctuation** | Same brevity & clarity rules as above. | `Alerts` |
| **Alert Informative Message** | **Sentence-style** | **Complete sentences with appropriate ending punctuation** | Include only if it adds value; keep as short as possible. | `Alerts` |
| **Alert Action Buttons** | **Sentence-style** *(per Alerts HIG)* | **No ending punctuation** | 1–2 words; verbs/verb phrases matching alert text (`"View All"`, `"Reply"`, `"Ignore"`). Use `"OK"` **only** in informational alerts (avoid `"Yes"`/`"No"`). Always use `"Cancel"` to cancel. | `Alerts` |
| **Standard Push / Action Buttons** | **Title-style** | **No ending punctuation** — EXCEPT **append trailing ellipsis (`…`)** when a push button opens another window, view, or app for additional input (e.g., `Edit…`) | Start with a verb (`"Add to Cart"`). | `Buttons` |
| **Menus & Menu Items** | **Title-style** (capitalize every word except articles, coordinating conjunctions, short prepositions; always capitalize last word regardless of part of speech) | **No ending punctuation** — EXCEPT **append trailing ellipsis (`…`)** when the action requires more input/choices before completing (e.g., `Open…`) | Prefer short, 1-word titles in the macOS menu bar; title-style if multi-word. | `Menus`, `The menu bar` |
| **Tooltips / Help Tags (macOS & visionOS)** | **Sentence case** | **Omit ending punctuation**, even for complete sentences (unless required to match app style) | Max **60–75 characters** (accounting for localization expansion). Prefer sentence fragments omitting articles; start with a verb (`"Restore default settings"`). Describe only the hovered/focused control; don't repeat its name; omit tooltips on text-labeled visionOS buttons; can be context-sensitive. API: `help(_:)`. | `Offering help`, `Buttons` |
| **Introductory Label — Slider** | **Sentence-style** | **End with a colon (`:`)** | Introduces the slider control. | `Sliders` |
| **Introductory Label — Combo Box** | **Title-style** | **End with a colon (`:`)** | Lets people know what items to expect. | `Combo boxes` |
| **Box Title (macOS)** | **Sentence-style** | **No ending punctuation** — EXCEPT **append a colon (`:`)** when used in a settings pane | Brief phrase describing the box contents. | `Boxes` |
| **Table & Outline View Column Headers** | **Title-style** | **No punctuation** (specifically **avoid a trailing colon**) | Nouns or short noun phrases. | `Lists and tables`, `Outline views` |
| **Tab View Labels & Segmented Controls** | **Title-style** | **No ending punctuation** | Nouns or short noun phrases (verbs occasionally OK for tabs). Text-labeled segmented controls need no introductory label. | `Tab views`, `Segmented controls` |
| **Panel Titles (macOS)** | **Title-style** | **No ending punctuation** | Brief noun or noun phrase (`"Fonts"`, `"Colors"`, `"Inspector"`). | `Panels` |
| **Notification Title** | **Title-style** | **No ending punctuation** | Brief, glanceable (headline, event name, subject). Avoid generic titles like `New Document` — let system show app name instead. | `Notifications` |
| **Notification Hidden-Preview Placeholder** | **Sentence-style** | Fragment (e.g., `"Friend request"`, `"New comment"`, `"Reminder"`, `"Shipment"`) | API: `hiddenPreviewsBodyPlaceholder`. | `Notifications` |
| **Privacy Purpose String (Usage Description)** | **Sentence case** | **Complete sentence; include a period (`.`) at the end** | Brief, direct, specific, **avoid passive voice**. | `Privacy`, `Wallet` |
| **Widget Gallery Description** | **Sentence-style** | Complete imperative sentence | Start with an action verb (`"See the current weather..."`); never start with *"This widget shows…"* or *"Use this widget to…"*. | `Widgets` |
| **Apple Pay Invalid-Data Errors** | **Sentence-style** | **No ending punctuation** | Noun phrases, specific to field & expectation (`"Zip code doesn't match city"`), **≤128 characters**. | `Apple Pay` |
| **Game Center Achievements** | Title: **Title-style**; Description: **Sentence-style** | Standard | Both title and description truncate past **2 lines**. | `Game Center` |

---

## 2.4 System Label Color Hierarchy (`Labels` HIG)

- **Static text (`Label`/`Text`):** Use for small uneditable text; make useful label text (error messages, locations, IP addresses) **selectable and copyable**.
- **Four semantic label color levels** communicate typographic hierarchy automatically across Light/Dark Mode and contrast settings:

| System color | Example usage | iOS, iPadOS, tvOS, visionOS (`UIColor`) | macOS (`NSColor`) |
| --- | --- | --- | --- |
| Label | Primary information | `label` | `labelColor` |
| Secondary label | A subheading or supplemental text | `secondaryLabel` | `secondaryLabelColor` |
| Tertiary label | Text that describes an unavailable item or behavior | `tertiaryLabel` | `tertiaryLabelColor` |
| Quaternary label | Watermark text | `quaternaryLabel` | `quaternaryLabelColor` |

---

## 2.5 Writing Resources, Videos & Change Log

- **Related:** [Apple Style Guide](https://help.apple.com/applestyleguide/#/), [Writing inclusively](https://help.apple.com/applestyleguide/#/apdcb2a65d68), `Inclusion`, `Accessibility`, `Color`
- **WWDC Videos Referenced:**
  - [WWDC26 290 — Craft clear names for features and labels in your app](https://developer.apple.com/videos/play/wwdc2026/290)
  - [WWDC25 404 — Make a big impact with small writing changes](https://developer.apple.com/videos/play/wwdc2025/404)
  - [WWDC22 10037 — Writing for interfaces](https://developer.apple.com/videos/play/wwdc2022/10037)
- **Change Log:**
  - **December 16, 2025:** Clarified guidance on language patterns, and added guidance for possessive pronouns.
  - **February 27, 2023:** New page.

---

# Part 3: Right to Left (`right-to-left`)

> *Official abstract:* "Support right-to-left languages like Arabic and Hebrew by reversing your interface as needed to match the reading direction of the related scripts."

## 3.1 System Framework Defaults

- Apple's system UI frameworks (SwiftUI, UIKit, AppKit) support **RTL by default**, automatically flipping standard system UI components and layouts when the device or app language is RTL (e.g., Arabic, Hebrew).
- Using standard system components and leading/trailing layout constraints often requires **zero manual flipping** for standard UI chrome.
- Keyboard shortcuts (per `Inputs/Keyboards.md`): the system automatically localizes primary/modifier keys and **automatically mirrors keyboard shortcuts** in RTL layouts.
- Custom controls, custom icons, mixed-script text, numerals, currencies, and mathematical displays require explicit attention to the rules below.

---

## 3.2 Text Alignment Rules

1. **Match UI chrome & short text (1–2 lines) to the interface reading direction:**
   - If text is left-aligned with content in LTR, right-align it with the mirrored content in RTL.
   - Note: Centered placeholder images inside cards stay unflipped while adjacent text bars flip from left-aligned to right-aligned.
2. **Align paragraphs (defined as 3 or more lines of text) by the PARAGRAPH'S OWN LANGUAGE, NOT the current interface context:**
   - Right-aligning an English/LTR paragraph inside an RTL interface makes the start of each line hard to locate.
   - **Exact rule:**
     - **1–2 lines:** Align to the **interface context's** reading direction.
     - **3+ lines (a paragraph):** Align to the **paragraph text's own script/language** (e.g., in an RTL UI, an Arabic paragraph is right-aligned and an English paragraph below it is **left-aligned**).
3. **Use a single consistent alignment for ALL items in a list:**
   - Reverse the alignment of **every item in a list** to match the RTL context, **including list items displayed in a different (LTR) script** — never mix left- and right-aligned rows inside the same list.

---

## 3.3 Numbers & Characters

- **Locale-appropriate numeral systems:**
  - **Hebrew** uses **Western Arabic numerals** (`1, 2, 3`).
  - **Arabic** may use **Western Arabic** OR **Eastern Arabic numerals** (`١, ٢, ٣`), varying by country/region and even sub-regions within the same country.
  - Apps covering math/number-heavy topics should explicitly handle locale-specific numeral conventions; general apps can rely on system-provided number representations.
- **NEVER reverse the digit order of a specific number:**
  - Digits inside a specific number — such as `"541"`, `"12345"`, phone numbers, or credit card numbers — **always remain in the exact same left-to-right digit order** regardless of surrounding RTL script or whether Western or Eastern Arabic numerals are used.
- **DO reverse the sequence order of numerals expressing progress, rating, or counting direction — NEVER mirror/flip the numeral glyphs themselves:**
  - For progress bars, sliders, rating controls (e.g., 5-star rating with numerals 1–5 underneath), and ordered sequences:
    - In LTR: stars fill left-to-right and labels run `1  2  3  4  5` left-to-right.
    - In RTL: stars fill right-to-left and labels run `5  4  3  2  1` from left to right (i.e., `1` on the right to `5` on the left), using locale-appropriate numerals (Western or Eastern Arabic), while each individual digit glyph remains unflipped.

---

## 3.4 Controls & Script Optical Balancing

1. **Flip controls that indicate progress from one value to another:**
   - Sliders and progress indicators move **right-to-left** in RTL because users perceive forward progress as matching reading direction.
   - **Also swap and flip accompanying start/end glyphs** (e.g., a volume slider places the quiet left-facing speaker on the **right** and the loud left-facing speaker with sound waves on the **left**).
2. **Flip controls that navigate or step through a fixed order:**
   - Back buttons must point **right** in RTL.
   - Previous/Next buttons stepping through ordered lists flip to match reading order.
3. **NEVER flip controls that refer to an actual physical/onscreen direction:**
   - A control meaning *"to the right"* or pointing to a specific onscreen area must **always point right** regardless of LTR/RTL context.
4. **Visually balance adjacent Latin (ALL CAPS) and RTL scripts (+2 pt rule):**
   - Arabic and Hebrew scripts **do not have uppercase letters**, so at the same nominal point size they look optically too small alongside ALL-CAPS Latin text in buttons, labels, and titles (their glyphs don't reach both the ascender and baseline uniformly like Latin caps).
   - **Exact HIG recommendation:** Increase the Arabic or Hebrew font size by **about 2 points** when visually balancing against uppercased Latin text.

---

## 3.5 Images & Meaningful Ordering

- **AVOID flipping photographs, illustrations, and general artwork:**
  - Mirroring images often corrupts meaning (e.g., flipping a globe puts Africa on the far right and Australia on the far left) and **may violate copyright** on licensed artwork.
  - If an image's content is strongly tied to reading direction, **create a dedicated localized variant** instead of mirroring the original.
- **DO reverse the positions of multiple images when their order is meaningful:**
  - Sequences ordered chronologically, alphabetically, or by favorites/priority reverse their horizontal layout order (e.g., item 1 starts at the top-right and proceeds right-to-left), while each individual image/shape inside the sequence remains unflipped.

---

## 3.6 Interface Icons, SF Symbols & Composite Icon Balance

- **Prefer SF Symbols:** Provides automatic RTL variants and localized symbols for Arabic, Hebrew, and many other scripts (`SF Symbols` HIG notes variants for Latin, Arabic, Hebrew, Hindi, Thai, Chinese, Japanese, Korean, Cyrillic, Devanagari, and Indic numeral systems). Custom SF Symbols can explicitly annotate directionality ([Creating custom SF Symbols](https://developer.apple.com/documentation/technologyoverviews/creating-custom-sf-symbols)).
- **DO flip icons representing text or reading direction:**
  - Examples shown in HIG: bulleted lists (bullets move to right), closed books (spine moves to right), left-aligned document text lines (become right-aligned), window titlebars with leading traffic-light dots (dots move to right), sidebar layouts (sidebar moves to right), inline typing/pencil-at-end-of-dots (dots align right, pencil moves to left of dots).
- **Create localized versions of icons displaying actual text/characters:**
  - For script-related concepts (signature, rich-text icon, I-beam text cursor), provide script-localized glyphs rather than raw flipping (e.g., SF Symbols replaces Latin `A` with Hebrew *Alef* or Arabic *Ain*/*Dad*, and mirrors signature start `X` from left to right).
  - If a custom icon uses letters/words for a concept **unrelated** to reading or writing, redesign it **without text**.
- **DO flip icons showing forward or backward motion:**
  - Reading direction = forward; opposite = backward.
  - Example: Speaker with sound waves emanates **right** in LTR and flips to emanate **left** in RTL; shopping cart facing right flips to face left.
- **NEVER flip logos or universal signs and marks:**
  - **Logos** (e.g., Apple TV logo): Flipping causes confusion and can have **legal repercussions** — always display verbatim, even if containing text.
  - **Universal marks** (e.g., checkmark): Must remain consistent everywhere.
- **NEVER flip real-world objects (unless explicitly signifying directionality):**
  - **Clocks:** Analog clocks run clockwise everywhere — keep identical (e.g., 9 o'clock hands stay in 9 o'clock position).
  - **Game controllers:** D-pad on left, action buttons on right — keep identical.
  - **Right-handed tools:** Most people globally are right-handed, so tools slanted for right-handed use (e.g., a standalone pencil slanted 45° with point at bottom-left, or a magnifying glass handle) should **not** be flipped.
- **Deconstruct complex composite icons (component rules + visual balance):**
  1. **Design-language slashes/negations stay unflipped:** In SF Symbols, the prohibition **backslash (`\`)** stays oriented identically in both LTR and RTL even when the underlying symbol flips (e.g., muted speaker flips from right-facing to left-facing, while the backslash over it does **not** flip).
  2. **Badges:**
     - If a badge depicts actual app UI, flip it when the UI flips.
     - If a badge modifies icon meaning (e.g., `+` badge on a shopping cart), evaluate **both meaning and visual balance**: when the cart flips to face left, leaving the `+` badge in the top-right corner visually unbalances the icon — move the `+` badge to the **top-left corner**.
  3. **Handedness tools inside composite icons:** Flip the directional base elements (e.g., text lines & notification dot move from right/left to left/right), while **preserving the tool's slant/orientation** (e.g., magnifying glass keeps its ~135° slant in both LTR and RTL).

---

## 3.7 Master RTL Mirroring Decision Matrix

| Category | Element | Mirror / Flip in RTL? | Exact HIG Rule / Rationale |
| --- | --- | --- | --- |
| **Text** | Short UI text (1–2 lines) & labels | **YES** (right-align) | Matches mirrored interface reading direction. |
| **Text** | Paragraphs (≥3 lines) | **MATCH TEXT LANGUAGE** | Align by the paragraph's own script (English paragraph in RTL UI stays **left-aligned**). |
| **Text** | Lists (including mixed-script items) | **YES — ALL ITEMS** | Consistent right-alignment across every row for smooth scanning. |
| **Text** | RTL label next to ALL-CAPS Latin | **RESIZE (+~2 pt)** | Arabic/Hebrew have no uppercase; enlarge ~2 pt for optical height parity. |
| **Numbers** | Specific numbers (`541`, phone, credit card) | **NEVER** | Digit order within a number never reverses in any script or numeral system. |
| **Numbers** | Individual numeral glyphs (`1`, `2`, `3`) | **NEVER** | Use locale-appropriate numeral system (Western vs. Eastern Arabic), never mirror glyphs. |
| **Numbers** | Sequence of numbers showing progress/rating (`1…5`) | **YES (order only)** | Reverse sequence order right-to-left to match flipped slider/rating bar; keep glyphs unflipped. |
| **Controls** | Sliders & progress indicators | **YES** (+ swap/flip end glyphs) | Forward progress follows reading direction. |
| **Controls** | Navigation (Back, Previous, Next) | **YES** | Back points right; sequential paging follows reading order. |
| **Controls** | Absolute spatial direction ("to the right", points to screen area) | **NEVER** | Physical/onscreen spatial direction does not depend on script. |
| **Controls** | Media playback controls *(Note)* | **Context-dependent — verify scope** | *Scope verification note:* Apple's live `right-to-left` HIG page does **not** explicitly list media playback buttons (Play/Rewind/Fast-Forward) by name; however, its principles state that progress sliders flip while absolute directional controls do not, and standard Apple `AVKit`/SF Symbols playback transport buttons (`backward`, `play`, `forward`) historically remain LTR-oriented as physical tape/timeline metaphors unless representing reading-order pagination. Follow standard system media controls (`AVKit`) rather than manually mirroring playback buttons. |
| **Controls** | Keyboard shortcuts (`Keyboards` HIG) | **YES (automatic)** | System automatically localizes and mirrors shortcuts in RTL. |
| **Images** | Photographs, illustrations, artwork, globes/maps | **NEVER** | Flipping distorts meaning and risks copyright violation; author new localized art if needed. |
| **Images** | Ordered image collections (chronological, alphabetical, favorites) | **YES (positions only)** | Reverse slot positions right-to-left; keep individual image contents unflipped. |
| **Icons** | Text/reading-direction icons (bullets, book spine, doc lines, sidebars) | **YES** | Directly represents reading order. |
| **Icons** | Forward/backward motion (speaker waves, shopping cart) | **YES** | Reading direction = forward motion. |
| **Icons** | Script-containing icons (signature, rich-text, I-beam) | **LOCALIZE** | Replace Latin characters with localized Arabic/Hebrew characters (or remove text if non-script concept). |
| **Icons** | Brand logos (e.g., Apple TV) | **NEVER** | Causes confusion and potential legal repercussions. |
| **Icons** | Universal signs/marks (e.g., checkmark) | **NEVER** | Expected to look identical globally. |
| **Icons** | Real-world objects (clocks, game controllers, right-handed tools like pencils/magnifying glass) | **NEVER** | Clocks/controllers work identically everywhere; most people are right-handed. |
| **Icons** | Prohibition backslash (`\`) overlay | **NEVER** | Keep backslash angle constant for design-language consistency even when base icon flips. |
| **Icons** | Composite icon modifier badges (e.g., `+` on cart) | **REPOSITION FOR BALANCE** | Reposition badge (e.g., top-right → top-left) if needed to preserve visual balance and meaning. |

---

## 3.8 RTL Resources & Videos

- **Related HIG:** `Layout`, `Inclusion`, `SF Symbols`
- **Developer Documentation:** [Localization](https://developer.apple.com/localization/), [Preparing views for localization (SwiftUI)](https://developer.apple.com/documentation/swiftui/preparing-views-for-localization)
- **WWDC Videos Referenced:**
  - [WWDC25 222 — Enhance your app's multilingual experience](https://developer.apple.com/videos/play/wwdc2025/222) (Language Discovery, Natural Selection for bidirectional multi-range text selection)
  - [WWDC22 10034 — Design for Arabic](https://developer.apple.com/videos/play/wwdc2022/10034) (RTL layouts, iconography, Arabic script/typography nuances, Arabic numerals)

---

# Part 4: Inclusion (`inclusion`)

> *Official abstract:* "Inclusive apps and games put people first by prioritizing respectful communication and presenting content and functionality in ways that everyone can access and understand."

## 4.1 Inclusive by Design & Dimensions of Human Perspective

- Inclusion is an **iterative process** requiring ongoing examination of one's own assumptions and openness to evolving understanding.
- **Empathy** reveals when words or images are incomprehensible or carry unintended meaning from another perspective.
- **12 Dimensions of Human Perspective listed by Apple HIG:**
  1. Age
  2. Gender and gender identity
  3. Race and ethnicity
  4. Sexuality
  5. Physical attributes
  6. Cognitive attributes
  7. Permanent, temporary, and situational disabilities
  8. Language and culture
  9. Religion
  10. Education
  11. Political or philosophical opinions
  12. Social and economic context
- **"Inoffensive ≠ Inclusive":** Do not frame inclusion merely as hunting for offensive content. Being inoffensive is necessary but insufficient — design proactively for a welcoming experience everyone can enjoy.

---

## 4.2 Welcoming Language

- **Audit tone from multiple perspectives:** Style communicates almost as much as word choice (e.g., an academic tone implies only highly educated users are welcome). Aim for **clear, direct, and respectful**.
- **Address people directly:**
  - Use ***you* and *your*** — avoid distant third-person terms like *"the user"* or *"the player"*.
  - Reserve ***we* and *our*** strictly for representing your software or company; otherwise they can imply an unwanted personal relationship that feels insulting or condescending. *(And per `Writing` HIG Section 2.2, avoid "we" altogether in UI copy/errors where its referent is unclear.)*
- **Avoid undefined technical or specialized jargon:** Even concise technical terms exclude readers unfamiliar with them. If required, define them first and make definitions easy to look up; plain language is always easier to read and translate.
- **Replace colloquialisms with plain language:** Idioms are culture-specific, hard to translate, and may have exclusionary/oppressive origins (HIG examples: *"peanut gallery"*, *"grandfathered in"*).
- **Use humor with extreme caution:** Highly subjective, hard to localize, risks confusing those who don't get it, irritating repeat users, or insulting those who read it differently.

---

## 4.3 Being Approachable

An approachable app requires **no prerequisite skills or specialized knowledge** and offers a clear path to deeper mastery:
1. Present a **clear, straightforward, platform-consistent interface** (following platform design guides for iOS, iPadOS, macOS, tvOS, visionOS, watchOS, and games).
2. Build in **optional learning paths** — e.g., step-by-step `Onboarding` for newcomers while allowing experienced users to skip straight to content.

---

## 4.4 Gender Identity & Nongendered Representation

- Recognize gender identity as a spectrum beyond the binary of woman and man.
- **Eliminate unnecessary gender references in copy:**
  - *Avoid:* `"You can let a subscriber post his or her recipes to your shared folder"`
  - *Prefer:* `"Subscribers can post recipes to your shared folder"` — plural gender-neutral nouns eliminate awkward singular pronouns and simplify localization into languages with grammatical gender.
- **Customization over gendered defaults:** Avoid gendering avatars, emoji, glyphs, or game characters unnecessarily; give people tools to customize them.
- **Use nongendered imagery for generic people** so *generic person* means *human*, not *man* or *woman*. Official SF Symbols examples:
  - `person.crop.circle`
  - `person.3.fill`
  - `figure.wave`
- **Collecting gender data (only when genuinely required, e.g., health or legal):**
  - Provide inclusive options: **`nonbinary`**, **`self-identify`**, and **`decline to state`**.
  - Allow people to specify their **pronouns** so your app addresses them appropriately.

---

## 4.5 People, Diversity & Relatable Settings

- **Represent human diversity** across copy and imagery (e.g., fitness moves demonstrated across diverse racial backgrounds, body types, ages, and physical capabilities) so people recognize others like themselves.
- **Avoid stereotypical roles:** Do not perpetuate occupational or narrative stereotypes (e.g., only male doctors, only female nurses, or racial/gender-stereotyped heroes and villains).
- **Audit settings and objects:** Avoid unnecessary depictions of extreme affluence (which can feel out of touch/unwelcoming); prefer familiar, relatable places, homes, activities, and everyday objects.

---

## 4.6 Avoiding Stereotypes & Culture-Specific Assumptions

- Actively surface unconscious biases and generalizations:
  - **Narrow family assumptions:** Don't assume *"family"* means only a woman, a man, and their biological children (e.g., in family account-access copy/imagery).
  - **Context- and capability-specific assumptions (HIG Security Questions example):**

| Exclusionary (Assumes Education / Wealth / Vision) | Inclusive Universal Alternatives |
| --- | --- |
| *"What was your favorite subject in college?"* | *"What's your favorite activity?"* |
| *"What was the make of your first car?"* | *"What was the name of your first friend?"* |
| *"How did you feel when you first saw a rainbow?"* | *"What quality describes you best?"* |

---

## 4.7 Accessibility & Disability Spectrum

- Support system accessibility technologies: **VoiceOver**, **Display Accommodations**, **closed captioning**, **Switch Control**, and **Speak Screen**.
- **Never assume any disability prevents someone from enjoying your app or game.**
- **Two foundational principles:**
  1. **Every disability is a spectrum** (e.g., vision spans low vision, complete blindness, color blindness, blurry vision, light sensitivity, peripheral vision loss).
  2. **Everyone experiences disabilities:** alongside age-related and permanent disabilities, everyone faces **temporary disabilities** (e.g., short-term hearing loss from an infection) and **situational disabilities** (e.g., unable to hear on a noisy train).
- **Inclusive content practices:**
  - Include people with disabilities in diverse representation; never use a disability to express a negative quality.
  - **Take a people-first approach** (e.g., describe accomplishments and goals before mentioning a disability), and when writing about a specific person or community, verify how they self-identify ([Apple Style Guide — Writing about disability](https://help.apple.com/applestyleguide/#/apd49cbb2b06)).
  - **Prioritize simplicity and perceivability:** ensure content is perceivable via sight, hearing, or touch.

---

## 4.8 Languages, Localization & Cultural Color Meanings

- **Internationalization** (preparing software to handle diverse languages and regional formats for date, time, currency) precedes **localization** (translating text and resources per locale).
- Plain language, gender-neutral phrasing, diverse imagery, and stereotype-free copy directly streamline localization, as does adopting **SF Symbols** (built-in script/RTL variants).
- **Audit cultural meanings of color per locale:** Colors carry strong culture-specific symbolism (e.g., **white** signifies **death or grief** in some cultures and **purity or peace** in others). Verify color-coded communication conveys the intended meaning in every supported locale.

---

## 4.9 Inclusion Resources & Videos

- **Related:** [Apple Style Guide — Writing inclusively](https://help.apple.com/applestyleguide/#/apdcb2a65d68), [Writing about disability](https://help.apple.com/applestyleguide/#/apd49cbb2b06), `Accessibility`
- **Developer Documentation:** [Expanding your app to new markets](https://developer.apple.com/localization/), [Localization (Xcode)](https://developer.apple.com/documentation/xcode/localization)
- **WWDC Videos Referenced:**
  - [WWDC25 316 — Principles of inclusive app design](https://developer.apple.com/videos/play/wwdc2025/316)
  - [WWDC21 10275 — The practice of inclusive design](https://developer.apple.com/videos/play/wwdc2021/10275)
  - [WWDC21 10304 — The process of inclusive design](https://developer.apple.com/videos/play/wwdc2021/10304)
