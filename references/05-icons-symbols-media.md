# Apple Human Interface Guidelines — Reference Report 05: Iconography, SF Symbols, App Icons, Imagery & Data Visualization (Charts)

> **Scope & Sources Verified Live (Apple HIG DocC JSON + Dec 2026 HIG Mirror Cross-Check):**
> 1. `sf-symbols` — [SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols) *(Last updated: July 28, 2025 — SF Symbols 7)*
> 2. `icons` — [Icons](https://developer.apple.com/design/human-interface-guidelines/icons) *(Last updated: June 9, 2025)*
> 3. `app-icons` — [App icons](https://developer.apple.com/design/human-interface-guidelines/app-icons) *(Last updated: October 28, 2026 — Liquid Glass & Icon Composer)*
> 4. `images` — [Images](https://developer.apple.com/design/human-interface-guidelines/images) *(Last updated: December 16, 2025 — visionOS Spatial Photos & Scenes)*
> 5. `image-views` — [Image views](https://developer.apple.com/design/human-interface-guidelines/image-views) *(Last updated: June 21, 2023)*
> 6. `charting-data` — [Charting data](https://developer.apple.com/design/human-interface-guidelines/charting-data) *(Last updated: September 23, 2022)*
> 7. `charts` — [Charts](https://developer.apple.com/design/human-interface-guidelines/charts) *(Last updated: September 23, 2022)*
> - *Cross-referenced directly linked HIG sections:* `color#Color-management`, `right-to-left#Interface-icons`, `right-to-left#Images`, `typography`, `tab-bars`, and `toolbars`.

---

## Table of Contents

1. [SF Symbols (`sf-symbols`)](#1-sf-symbols-sf-symbols)
2. [Interface Icons & macOS Document Icons (`icons`)](#2-interface-icons--macos-document-icons-icons)
3. [App Icons & Liquid Glass (`app-icons`)](#3-app-icons--liquid-glass-app-icons)
4. [Images & Image Views (`images`, `image-views`)](#4-images--image-views-images-image-views)
5. [Data Visualization: Charting Data & Charts (`charting-data`, `charts`)](#5-data-visualization-charting-data--charts-charting-data-charts)

---

## 1. SF Symbols (`sf-symbols`)

> *Official Summary:* SF Symbols provides thousands of consistent, highly configurable symbols that integrate seamlessly with the San Francisco system font, automatically aligning with text in all weights and sizes.

### 1.1 Scope, Availability & Licensing Restrictions
- **Where to use:** Wherever interface icons appear — toolbars, tab bars, context menus, buttons, lists, and inline within text.
- **OS Version Availability:** Availability of individual symbols and symbol features depends on the target OS version; symbols/features introduced in a given year are unavailable on earlier operating systems.
- **Legal & Trademark Prohibition:** Under Apple's SF Symbols terms and conditions, you are **prohibited from using SF Symbols — or images confusingly similar to them — in app icons, logos, or any other trademarked use**.
- **Restricted / Noncustomizable Apple Product & Feature Symbols:** SF Symbols contains copyrighted symbols depicting Apple hardware products and features. You may display them in your app, but **you cannot customize them or design replicas of Apple products**. In the SF Symbols app, noncustomizable symbols are badged with an **Info icon**, and the inspector pane specifies usage restrictions.

### 1.2 Layer Architecture & Rendering Modes (4 Modes)

To support color rendering modes, SF Symbols organizes a symbol's vector paths into up to three distinct hierarchical layers. For example, in `cloud.sun.rain.fill`:
- **Primary layer:** Cloud paths
- **Secondary layer:** Sun and rays paths
- **Tertiary layer:** Raindrop paths

| Rendering Mode | Behavior | Layer Mapping & Examples |
| :--- | :--- | :--- |
| **Monochrome** | Applies **one color** uniformly to all layers in a symbol. | Paths render in the specified color or as transparent cutouts within a color-filled path (single opacity across all layers). |
| **Hierarchical** | Applies **one color** to all layers, varying opacity by layer hierarchy to create depth and visual emphasis. | E.g., `cloud.sun.rain.fill` in system blue: Primary (cloud) = **100% opacity**, Secondary (sun) = **~50% opacity**, Tertiary (raindrops) = **~25% opacity**. For two-layer symbols (e.g., `square.and.arrow.up`, `folder.badge.plus`, `trash.slash`), the focal/badge/slash layer is full opacity and the container layer is low opacity. |
| **Palette** | Applies **two or more colors**, mapping one color per hierarchical layer. | **2-color fallback rule:** If you specify only **2 colors** for a 3-layer symbol (primary/secondary/tertiary), the **secondary and tertiary layers share the second color**. |
| **Multicolor** | Applies **intrinsic semantic colors** to supported symbols to enhance meaning. | E.g., `leaf` renders green (natural appearance); `trash.slash` renders red (data loss); `folder.badge.plus` renders green badge + blue folder; `calendar.day.timeline.right` renders red indicator + dark gray square + light gray dots. Some multicolor symbols retain layers that accept custom/tint colors. |

- **System Colors & Adaptation:** Using system-provided colors in any rendering mode ensures symbols automatically adapt to Dark Mode, vibrancy, and accessibility settings.
- **Automatic Mode & Legibility Verification:** While the automatic rendering mode picks a symbol's preferred mode, always verify legibility in context (symbol size and background contrast can make another rendering mode clearer).
- **Developer API:** SwiftUI `renderingMode(_:)` (and symbol rendering mode APIs across UIKit/AppKit/SwiftUI).

### 1.3 Gradients (SF Symbols 7+)
- Introduced in **SF Symbols 7** (July 2025).
- Generates a **smooth linear gradient from a single source color** (e.g., a yellow `sun` symbol brightening on the left edge and subtly darkening toward the right edge).
- Works across **all four rendering modes**, with both **system and custom colors**, and on **custom symbols**.
- Renders at any size, but **looks best at larger sizes**.

### 1.4 Variable Color
- Represents a **dynamic characteristic changing over time** (capacity, volume, signal strength) independently of rendering mode.
- Maps a percentage value (**0% to 100%**) to thresholds that apply color across layers.
  - Example (`speaker.wave.3`): 0% = 0 waves colored (mute); increasing decibel thresholds activate 1, 2, or 3 curved wave layers.
  - **Layer Opt-Out:** Static structural layers (such as the speaker cone in `speaker.wave.3`) opt out of variable color while any number of dynamic layers participate.
- **Semantic Rule:** Use **Variable Color to communicate change** — **do not** use it to communicate visual depth (use **Hierarchical** rendering mode for depth and foreground/background separation).

### 1.5 Weights & Scales (27 Combinations)

Every SF Symbol is authored across **9 weights × 3 scales = 27 configurations**:

| Dimension | Values | Relationship to San Francisco System Font |
| :--- | :--- | :--- |
| **9 Weights** | `Ultralight`, `Thin`, `Light`, `Regular`, `Medium`, `Semibold`, `Bold`, `Heavy`, `Black` | 1:1 correspondence with the 9 weights of the San Francisco system font for exact optical weight matching with adjacent text. |
| **3 Scales** | **Small**, **Medium** *(default)*, **Large** | Defined relative to the **cap height** of the San Francisco system font at the same point size, adjusting emphasis without breaking weight matching. |

**Optical Geometry of Scales (using `plus.circle` beside capitalized text):**
- **Small:** The outer circle touches both the cap-height line and the baseline.
- **Medium (default):** The outer circle extends slightly above the cap-height line and below the baseline.
- **Large:** The inner vertical stroke of the `+` sign almost touches both the cap-height line and the baseline, with the outer circle extending substantially beyond.

**Developer APIs:**
- SwiftUI: `imageScale(_:)`
- UIKit: `UIImage.SymbolScale`
- AppKit: `NSImage.SymbolConfiguration`

### 1.6 Design Variants & Automatic Localization

| Variant Category | Forms & Examples | Recommended Usage & System Defaults |
| :--- | :--- | :--- |
| **Outline** *(most common)* | No solid filled areas; resembles text strokes (`heart`, `heart.slash`, `heart.circle`, `heart.square`, rectangle). | Best in **toolbars**, **lists**, and inline alongside text. **Toolbars default to outline.** |
| **Fill** | Interior shapes are solid (`heart.fill`, `heart.slash.fill`, `heart.circle.fill`, `heart.square.fill`). | Higher visual emphasis; best for **iOS tab bars**, **swipe actions**, and accent-colored **selection states**. **iOS tab bars default to fill.** |
| **Slash** | Diagonal slash over outline or fill base (`heart.slash`, `heart.slash.fill`). | Communicates that an item or action is **unavailable, disabled, or muted**. |
| **Enclosed** | Symbol enclosed in a **circle**, **square**, or **rectangle** (combinable with outline or fill). | Improves **legibility at small sizes**. |
| **Localized & Script-Specific** | Automatic variants for **Latin, Arabic, Hebrew, Hindi, Thai, Chinese, Japanese, Korean, Cyrillic, Devanagari, and several Indic numeral systems** (e.g., `doc.richtext`, `character.book.closed`, `character.bubble`, `character`, `textformat.superscript/subscript/size`, `character.textbox`, `character.cursor.ibeam`). | Adapt **automatically** when the device language or RTL layout changes. |

- **Automatic Variant Selection:** Many system views (such as iOS tab bars preferring `fill` and toolbars preferring `outline`) automatically resolve the appropriate variant without requiring manual specification.

### 1.7 Symbol Animations (12 Official Effects)

Animations work across **all built-in and custom symbols**, in **all rendering modes, weights, and scales**. Playback can be discrete (start-to-finish), indefinite/repeating until a condition is met, speed-adjusted, or autoreversed. Developer frameworks: `Symbols` and `SymbolEffect`.

| # | Animation Effect | Introduced / Status | Mechanism & Configuration | Intended Purpose & Examples |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Appear** | SF Symbols 5 | Gradually emerges layers into view (e.g., center-outward radio waves, bottom-to-top photo stack, left-to-right waveform). | Introducing a newly visible state or element. |
| 2 | **Disappear** | SF Symbols 5 | Gradually recedes all symbol layers out of view. | Dismissing or hiding an element/state. |
| 3 | **Bounce** | SF Symbols 5 | Elastic scale up or down, returning to initial state. **Plays once by default.** | Confirms an action occurred or prompts an action to take place. |
| 4 | **Scale** | SF Symbols 5 | Increases or decreases symbol size and **persists** until a new scale is set or the effect is removed. | Drawing sustained attention to a selected item or providing persistent selection feedback. |
| 5 | **Pulse** | SF Symbols 5 | Varies **opacity only** over time. Automatically pulses only layers annotated to pulse (optionally all layers). | Ongoing activity, playing continuously until a condition is met (e.g., AirPlay screen, active pause badge). |
| 6 | **Variable Color** | SF Symbols 5 | Incrementally varies layer opacity. Modes: **Cumulative** (layers stay lit until cycle finishes) or **Iterative** (one layer at a time). Options: **autoreverse**, **hide inactive layers** (vs reduced opacity). Topology: **Open loop** (linear layers, start/end don't meet) vs **Closed loop** (complete circular path with seamless continuous playback). | Progress or ongoing activity: playback (`speaker.wave.3`), connecting (Wi-Fi), broadcasting, sprinklers. |
| 7 | **Replace** | SF Symbols 5 | Transitions between **any arbitrary symbols** across all weights and rendering modes. **3 configurations:**<br>• **Down-up:** Outgoing scales down, incoming scales up (state change).<br>• **Up-up:** Both scale up (state change + forward progression).<br>• **Off-up:** Outgoing hides immediately, incoming scales up (emphasizes next available state/action). | Toggling views/states (grid ↔ bulleted list, rain ↔ partly sunny). |
| 8 | **Magic Replace** | SF Symbols 6 *(now default Replace)* | Smart morphing transition between symbols with **related shapes** (slashes draw on/off, badges appear/disappear or swap independently of base symbol). Automatically falls back to **down-up** (or a custom direction) for unrelated symbols. | Seamless badge/slash state changes (e.g., mic ↔ mic.slash, ID checkmark badge ↔ X badge, card + caution triangle). |
| 9 | **Wiggle** | SF Symbols 6 | Moves symbol back and forth along a directional axis (**vertical**, **horizontal**, or **rotational**). | Highlighting an easily overlooked change/CTA, adding dynamic emphasis, or reinforcing directionality (arrow, lane departure car). |
| 10 | **Breathe** | SF Symbols 6 | Smoothly changes **both opacity and size** (unlike Pulse, which animates opacity alone), giving a living quality. | Status changes or live ongoing sessions (recording session, mindfulness rings, live translation waveform). |
| 11 | **Rotate** | SF Symbols 6 | Spins either the **entire symbol** (gear) or specific layers using **By Layer** rotation (e.g., spinning only desk fan blades or orbital dots). | Visual progress indicator or imitating real-world rotational mechanics. |
| 12 | **Draw On / Draw Off** | SF Symbols 7 | Draws symbol paths along **guide points** offscreen → onscreen (**Draw On**) or onscreen → offscreen (**Draw Off**). Layer timing: **all at once**, **staggered**, or **one layer at a time**. *(WWDC 2025 Session 337 also introduces Variable Draw for strength/progress.)* | Conveying progress (downloads) or reinforcing directional meaning (arrows, handwritten stroke feel). |

**Animation Usage Best Practices:**
- Apply animations **judiciously** — too many distract and overwhelm.
- Ensure every animation serves a **clear semantic purpose** matching user expectations.
- Use animations to communicate complex feedback concisely without extra visual space.
- Align animation style with your app's **brand tone**.

### 1.8 Custom Symbol Design & Annotation Rules
1. **Start from an exported template:** Export a similar system symbol template from the SF Symbols app and modify it in a vector editor. Match system level of detail, optical weight, alignment, position, and perspective. Aim for **simple, recognizable, inclusive, and directly relevant** designs.
2. **Layer annotation:** Annotate each layer in the SF Symbols app with specific colors or hierarchical levels (`primary`, `secondary`, `tertiary`) so each instance can use different rendering modes.
3. **Negative side margins for optical horizontal alignment:** When a custom symbol includes a badge or protrusion that increases width (e.g., a vertical stack of folders where some have badges), define negative side margins using the exact configuration naming pattern:
   - Example: `left-margin-Regular-M`
4. **Animation optimization & Z-order:**
   - Annotate layers for By Layer animations and group related layers into **layer groups**.
   - **Z-order** controls the layer sequence for Variable Color animations (configurable **front-to-back** or **back-to-front**).
5. **Draw whole shapes + Erase layers (critical for animations):** Avoid destructive boolean cutouts between overlapping shapes. For example, like `person.2.fill`, draw the **full shape** of the background person and add an **offset path** of the foreground person annotated as an **erase layer** to create the gap. This preserves full geometry when layers move independently during animations. Always test custom symbols against **all animation presets**.
6. **Use the SF Symbols Component Library:** Do not hand-draw common variants (circles, squares, rectangles, slashes, badges); compose them using the SF Symbols app's component library for exact system consistency.
7. **Accessibility:** Always provide **alternative text labels** (accessibility descriptions) for VoiceOver.
8. **No Apple product replicas:** Never reproduce copyrighted Apple hardware or customize Apple product/feature symbols.

### 1.9 Platform Considerations, Videos & Change Log (`sf-symbols`)
- **Platform Considerations:** *No additional considerations for iOS, iPadOS, macOS, tvOS, visionOS, or watchOS.*
- **WWDC Video:** *What's new in SF Symbols 7* (WWDC 2025, Session 337).
- **Change Log:**
  - `July 28, 2025`: Updated with guidance for Draw animations and gradient rendering in SF Symbols 7.
  - `June 10, 2024`: Updated with guidance for new animations and features of SF Symbols 6.
  - `June 5, 2023`: Added a new section on animations. Included animation guidance for custom symbols.
  - `September 14, 2022`: Added a new section on variable color. Removed instructions on creating custom symbol paths, exporting templates, and layering paths, deferring to developer articles.

---

## 2. Interface Icons & macOS Document Icons (`icons`)

> *Official Summary:* An effective icon is a graphic asset that expresses a single concept in ways people instantly understand.

### 2.1 Interface Icons (Glyphs) vs. App Icons
- **Interface icons (*glyphs* / template images):** Use streamlined shapes defined in **black and clear (transparent)** pixels/paths so the system can dynamically tint the black areas with accent/semantic colors. Unlike app icons, they avoid shading, textures, and highlights.
- **Asset Format:** Prefer **vector formats (PDF or SVG)** for custom interface icons so the system automatically scales them for high-resolution displays (no multi-scale PNG sets required), OR author a **custom SF Symbol** for automatic text-weight and scale matching.

### 2.2 Visual Consistency, Stroke Weight, Optical Balance & Selection States
- **Simplification:** Keep designs highly simplified and universal; excessive detail becomes unreadable at small sizes.
- **Consistency across all icons (custom or mixed with SF Symbols):** Match **size, level of detail, stroke thickness (weight), and perspective**.
  - *Visual weight compensation:* Icons with lighter visual mass (e.g., an alarm clock vs. a solid camera, heart, or envelope) may intentionally extend slightly beyond the top/bottom baseline guides so they appear optically equal in size, while maintaining the **exact same interior/exterior stroke weight**.
- **Weight matching with text:** Match interface icon weight to adjacent text unless intentionally emphasizing one over the other.
- **Optical centering via asset padding:** Asymmetric icons (e.g., a downward arrow pointing to a horizontal bar inside a disk) appear bottom-heavy and too low if centered geometrically. Shift the glyph upward by a few pixels to optically center it, and **bake the extra bottom padding into the icon asset bounding box** so geometric centering of the asset yields optical centering in UI.
- **Selected vs. Unselected States:**
  - **Do not** provide separate selected/unselected icon assets for standard system components (toolbars, tab bars, buttons) unless strictly necessary — the system updates selected appearance automatically (e.g., applying the app's accent color tint in a toolbar).
  - **Filled vs. Outlined Conventions (cross-referenced from `sf-symbols`, `tab-bars`, `toolbars`):**
    - **iOS tab bars** prefer the **fill** variant (and swipe actions / accent-colored selection states benefit from fill).
    - **Toolbars** and **lists** (including macOS/iPadOS/iOS toolbars alongside text) prefer the **outline** variant.
    - **Sizing across toolbars / tab bars / navigation bars:** Modern Apple HIG intentionally replaces legacy hard-coded pixel tables with **SF Symbols** (which adapt automatically to Dynamic Type and regular/compact bar contexts). For custom tab bar icon dimensions, Apple directs designers to **Apple Design Resources**. In toolbars, avoid placing a text-labeled action directly next to a symbol-only action (can look like a single combined control).
- **Inclusion:** Prefer gender-neutral human figures and culturally recognizable metaphors.
- **Text & RTL Localization in Icons (cross-referenced with `right-to-left#Interface-icons`):**
  - Include text only when essential (e.g., text formatting characters like `A`, `B`, `I`, `U`), and **localize individual characters** (Latin, Arabic, Hebrew, Hindi, Japanese, Korean, Thai, Chinese).
  - For abstract passages of text (e.g., `text.page` / `doc.plaintext`), provide a **horizontally flipped RTL version**.
  - **RTL Flipping Rules:**
    - **FLIP:** Icons depicting text alignment/reading direction, book spines, bulleted lists, forward/backward motion (e.g., `speaker.wave.3`), navigation arrows (back/next/previous), and progress controls (sliders/progress bars + accompanying endpoint icons).
    - **DO NOT FLIP:** Logos (even with text), universal marks (`checkmark`), directional controls referring to a literal physical direction ("to the right"), real-world non-directional objects (`clock.fill`), or right-handed tools (`pencil`, `gamecontroller.fill`).
    - **Composite Icons in RTL:** Preserve consistent negation **backslash** orientation (e.g., `speaker.slash.fill` flips the speaker but keeps the backslash angle), preserve tool handedness (e.g., magnifying glass handle stays slanted at ~135° while base mail/text flips), and reposition badges (e.g., `cart.fill.badge.plus` moves the `+` badge from top-right to top-left) to maintain optical balance.
- **Accessibility:** Always supply VoiceOver alternative text labels for custom interface icons.
- **Apple Hardware:** Never draw replicas of Apple hardware; use Apple Design Resources or official SF Symbols.

### 2.3 Standard Interface Icons Specification Tables (All 9 Categories)

Apple's HIG prescribes the following exact SF Symbols for common actions in menus, toolbars, buttons, and interfaces across all platforms *(note: grouped rows preserve Apple's exact `rowspan` merged-cell mappings where multiple actions share one symbol)*:

#### Editing
| Action(s) | Visual Description | SF Symbol Name |
| :--- | :--- | :--- |
| Cut | Pair of scissors | `scissors` |
| Copy | Two copies of a document | `document.on.document` |
| Paste | Document in front of a clipboard | `document.on.clipboard` |
| Done / Save | Checkmark | `checkmark` |
| Cancel / Close | X mark | `xmark` |
| Delete | Trash can | `trash` |
| Undo | Arrow curving toward top left | `arrow.uturn.backward` |
| Redo | Arrow curving toward top right | `arrow.uturn.forward` |
| Compose | Pencil positioned over a square | `square.and.pencil` |
| Duplicate | Square with plus sign on top of another square | `plus.square.on.square` |
| Rename | Pencil | `pencil` |
| Move to / Folder | Folder | `folder` |
| Attach | Paperclip | `paperclip` |
| Add | Plus sign | `plus` |
| More | Ellipsis | `ellipsis` |

#### Selection
| Action(s) | Visual Description | SF Symbol Name |
| :--- | :--- | :--- |
| Select | Checkmark in a circle | `checkmark.circle` |
| Deselect / Close | X mark | `xmark` |
| Delete | Trash can | `trash` |

#### Text Formatting
| Action | Visual Description | SF Symbol Name |
| :--- | :--- | :--- |
| Superscript | Capital `A` with `1` in upper right | `textformat.superscript` |
| Subscript | Capital `A` with `1` in lower right | `textformat.subscript` |
| Bold | Capital `B` in bold | `bold` |
| Italic | Capital `I` in italics | `italic` |
| Underline | Capital `U` with underline | `underline` |
| Align Left | Four left-aligned horizontal lines of varying widths | `text.alignleft` |
| Center | Four center-aligned horizontal lines of varying widths | `text.aligncenter` |
| Justified | Four horizontal lines of identical widths | `text.justify` |
| Align Right | Four right-aligned horizontal lines of varying widths | `text.alignright` |

#### Search
| Action(s) | Visual Description | SF Symbol Name |
| :--- | :--- | :--- |
| Search | Magnifying glass | `magnifyingglass` |
| Find / Find and Replace / Find Next / Find Previous / Use Selection for Find | Magnifying glass above a document | `text.page.badge.magnifyingglass` |
| Filter | Three horizontal lines decreasing in width top to bottom | `line.3.horizontal.decrease` |

#### Sharing and Exporting
| Action(s) | Visual Description | SF Symbol Name |
| :--- | :--- | :--- |
| Share / Export | Arrow pointing up from middle of square | `square.and.arrow.up` |
| Print | Printer | `printer` |

#### Users and Accounts
| Action(s) | Visual Description | SF Symbol Name |
| :--- | :--- | :--- |
| Account / User / Profile | Head and shoulders silhouette in circular outline | `person.crop.circle` |

#### Ratings
| Action | Visual Description | SF Symbol Name |
| :--- | :--- | :--- |
| Dislike | Hand giving thumbs down | `hand.thumbsdown` |
| Like | Hand giving thumbs up | `hand.thumbsup` |

#### Layer Ordering
| Action | Visual Description | SF Symbol Name |
| :--- | :--- | :--- |
| Bring to Front | Stack of 3 overlapping squares, top filled | `square.3.layers.3d.top.filled` |
| Send to Back | Stack of 3 overlapping squares, bottom filled | `square.3.layers.3d.bottom.filled` |
| Bring Forward | Stack of 2 overlapping squares, top filled | `square.2.layers.3d.top.filled` |
| Send Backward | Stack of 2 overlapping squares, bottom filled | `square.2.layers.3d.bottom.filled` |

#### Other
| Action | Visual Description | SF Symbol Name |
| :--- | :--- | :--- |
| Alarm | Alarm clock | `alarm` |
| Archive | File box | `archivebox` |
| Calendar | Calendar | `calendar` |

### 2.4 macOS Document Icons Specifications
- **System Fallback:** If you do not supply a custom document icon, macOS automatically composites your app icon and file extension onto the traditional folded-top-right-corner paper silhouette.
- **Custom Composite Anatomy:** Supply any combination of **Background fill**, **Center image**, and **Text**; macOS automatically layers, positions, masks, and draws the white folded top-right corner.
- **Top-Right Corner Safe Area:** Never place critical content in the top-right corner of the background fill (it is masked and covered by the white folded corner).
- **Center Image Sizing & Margin Rule:**
  - Center image canvas = **50% (half)** of the overall document icon canvas (e.g., 16×16 px center image for a 32×32 px document icon).
  - Define a **~10% margin** around the center image canvas so the artwork occupies **~80%** of the canvas (e.g., **205×205 px** within a **256×256 px** canvas; small optical overhangs into the margin are permitted).
- **Progressive Detail Simplification for Small Sizes:**
  - Document icons display as small as **16×16 px**. Simplify details manually per resolution:
    - `32×32 px`: Reduce grid line count and thicken key strokes aligned to the pixel grid.
    - `16×16 px @2x`: Drop background grid lines while keeping major foreground details.
    - `16×16 px @1x`: Drop fine secondary lines altogether, retaining only the primary iconic silhouette.
- **Extension / Descriptive Term:** Appears at the bottom edge, auto-scaled, and **capitalized automatically** (ALL CAPS). You can replace an unfamiliar extension with a short descriptive word (e.g., `SCENE` instead of `SCN` for SceneKit).

| Asset Slot | Exact Required Sizes (`@1x` / `@2x`) | Notes |
| :--- | :--- | :--- |
| **Background Fill** | `512×512 px @1x`, `1024×1024 px @2x`<br>`256×256 px @1x`, `512×512 px @2x`<br>`128×128 px @1x`, `256×256 px @2x`<br>`32×32 px @1x`, `64×64 px @2x`<br>`16×16 px @1x`, `32×32 px @2x` | Avoid top-right corner (covered by white folded corner). Can be used alone without a center image (e.g., Xcode, TextEdit). |
| **Center Image** | `256×256 px @1x`, `512×512 px @2x`<br>`128×128 px @1x`, `256×256 px @2x`<br>`32×32 px @1x`, `64×64 px @2x`<br>`16×16 px @1x`, `32×32 px @2x` | Half the document icon canvas size; keep primary artwork within ~80% (~10% margin on each edge; e.g., 205×205 px in 256×256 px). |

### 2.5 Platform Considerations, Videos & Change Log (`icons`)
- **Platform Considerations:** macOS Document Icons only (*no additional considerations for iOS, iPadOS, tvOS, visionOS, or watchOS*).
- **WWDC Video:** *Designing Glyphs* (WWDC 2017, Session 823).
- **Change Log:**
  - `June 9, 2025`: Added a table of SF Symbols that represent common actions.
  - `June 21, 2023`: Updated to include guidance for visionOS.

---

## 3. App Icons & Liquid Glass (`app-icons`)

> *Official Summary:* A unique, memorable icon expresses your app's or game's purpose and personality and helps people recognize it at a glance.

App icons appear on the Home Screen, search results, notifications, system settings, and share sheets, and must maintain a visually consistent identity across every Apple platform your app supports.

### 3.1 Master Platform Specifications Table

| Platform | Layout Shape (Unmasked Input) | Icon Shape After System Masking | Layout Size | Style | Supported Appearances |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **iOS, iPadOS, macOS** | Square | Rounded rectangle (square — matches UI & physical device bezel curvature) | **1024×1024 px** | Layered *(Liquid Glass via Icon Composer or nonlayered fallback)* | **Default, Dark, Clear Light, Clear Dark, Tinted Light, Tinted Dark** |
| **tvOS** | Rectangle (landscape) | Rounded rectangle (rectangular, concentric edges) | **800×480 px** | Layered (**Parallax**, 2–5 layers) | N/A |
| **visionOS** | Square | Circular | **1024×1024 px** | Layered (**3D**, 2–3 layers) | N/A |
| **watchOS** | Square | Circular | **1088×1088 px** | Layered *(Liquid Glass via Icon Composer)* | N/A |

- **Automatic Scaling:** The system automatically downscales the master icon for smaller surfaces (Settings, notifications, Spotlight, share sheets).
- **Supported Color Spaces:**
  - **sRGB** (color — all platforms)
  - **Gray Gamma 2.2** (grayscale — all platforms)
  - **Display P3** (wide-gamut color — **iOS, iPadOS, macOS, tvOS, and watchOS only**)

### 3.2 Layered Architecture, Liquid Glass & Icon Composer

| Platform Group | Layer Structure | Authoring Tooling | Dynamic System Effects |
| :--- | :--- | :--- | :--- |
| **iOS, iPadOS, macOS, watchOS** | **1 background layer + 1 or more foreground layers** | Craft foreground layers in any design tool → import into **Icon Composer** (bundled with Xcode & Apple Developer site) → export for Xcode. | **Liquid Glass** attributes: **specular highlights, refraction, and translucency**. Effects adapt automatically to icon size, stay consistent across platforms, and may vary between OS versions. |
| **tvOS** | **2 to 5 layers** (opaque background + transparent middle/foreground layers) | Add layers directly to an **image stack in Xcode**. Preview with **Parallax Previewer** & **Parallax Exporter** (Photoshop plug-in) from Apple Design Resources. | Focus elevation, gentle swaying following remote touch movement, surface illumination, and 3D parallax separation. |
| **visionOS** | **1 background layer + 1 or 2 upper layers** (2–3 layers total) | Add layers directly to an **image stack in Xcode**. | Subtly expands into a 3D object when viewed; system adds **inter-layer depth shadows** and uses the **upper layers' alpha channel** to create an **embossed** appearance; layers move at subtly different rates on focus. |

**Icon Composer Workflow & Layer Authoring Rules:**
- **Icon Composer capabilities:** Define solid/gradient background layers (no need to import a custom background image in most cases), adjust foreground layer placement, apply/preview Liquid Glass properties (specular highlights, refraction, translucency), annotate **default, dark, and mono** appearance variants, preview across OS versions, and export directly for Xcode.
- **Crisp edges:** Prefer **clearly defined edges** on foreground layers; avoid soft or feathered edges so system-drawn specular highlights and shadows render cleanly.
- **Opacity & translucency:** Vary opacity across foreground layers for depth and liveliness (e.g., Photos icon). Best practice: import **fully opaque** layers and dial in transparency inside Icon Composer to evaluate real-time interaction with system lighting.
- **Background layers:** Must be **full-bleed and opaque** if imported as a custom image; ensure gradients respond well to system lighting.
- **Layer asset formats:** Prefer **vector graphics (SVG or PDF)** with **artwork outlined and text converted to outlines** for crisp scaling. For mesh gradients or raster artwork, use lossless **PNG**.
- **Layer groupings:** System effects apply per individual layer by default. Group layers in Icon Composer (or your design tool) to apply Liquid Glass effects (**specular highlights, refraction, translucency**) collectively at the **group level**.

### 3.3 Icon Formats & Automatic Segmentation Fallback (Oct 2026 HIG)
For iOS, iPadOS, macOS, and watchOS, you may supply either:
1. **Layered Icon Composer file (Recommended):** Full control over which elements receive Liquid Glass and how colors map across appearance variants.
2. **Nonlayered bitmap image (e.g., PNG):** The system attempts **automatic segmentation**, separating foreground elements from the background into a 2-layer icon for Dark and Tinted compatibility.
   - **Limitation of automatic segmentation:** The system applies Liquid Glass **only to foreground layers containing large, simple shapes** — it **does not** automatically apply Liquid Glass to smaller or complex details such as **text** or **thin lines**. Supply an Icon Composer file for precise control.

### 3.4 Shape, Masking & Safe Alignment Rules
- **Always provide unmasked layers:** Supply full-bleed square layers (iOS/iPadOS/macOS/visionOS/watchOS) or rectangular layers (tvOS). Pre-rounding or pre-masking edges causes **jagged edges** and **breaks specular highlight effects**.
- **Center primary content:** Keep core artwork centered to avoid corner/circular truncation — especially critical for circular masks on **visionOS and watchOS**. Use the official grids in **Apple Design Resources** production templates.

### 3.5 Visual Design & Effects Best Practices
- **Embrace simplicity:** Minimal shapes over a simple solid/gradient background (no need to fill the full canvas). Fine details become noisy under dynamic shadows/highlights and illegible at small sizes.
- **Filled overlapping shapes over thin outlines:** Base foreground designs on **solid, overlapping filled shapes** (paired with translucency/blurring) rather than hollow thin-stroked outline rings.
- **Avoid baking static effects:** Let the system generate dynamic **specular highlights, inter-layer drop shadows, beveled edges, blurs, and glows**. Baked custom effects are static and conflict with dynamic Liquid Glass lighting. If used intentionally, test thoroughly in **Icon Composer**, **Device Hub** simulator, and physical devices.
- **Text restraint:** Avoid text unless essential to your brand (e.g., a single-letter mnemonic). Text lacks localization/accessibility, becomes unreadable at small sizes, and duplicates the app name below the icon. Never add instructional/ephemeral words ("Watch", "Play", "New", "For visionOS"). On **tvOS**, keep essential text on top of all other layers so parallax never crops it.
- **Illustrations over photos; no UI replicas:** Avoid photographs (poor legibility across appearances/layers), extremely thin line weights, sharp corners, screenshots, and replicated standard UI controls.
- **Copyright:** Never depict replicas of Apple hardware products.

### 3.6 Appearances & Alternate App Icons
- **6 Home Screen Appearances (iOS, iPadOS, macOS):**
  1. **Default**
  2. **Dark**
  3. **Clear Light**
  4. **Clear Dark**
  5. **Tinted Light**
  6. **Tinted Dark**
  - Any variant you do not explicitly design is auto-generated by the system.
- **Cross-Appearance Consistency:** Keep core visual elements **identical** across all 6 variants — never swap shapes in/out per mode (impairs recognition).
- **Visual Weight per Mode:** Preserve brand palette while making **Dark** icons more subdued than Default, and **Clear / Tinted** icons even more subdued, matching neighboring system icons and widgets.
- **Dark Icon Guidance:** Derive from your light icon using complementary colors; avoid overly bright elements; **colored backgrounds** typically deliver the best contrast in dark icons.
- **Alternate App Icons:**
  - Supported on **iOS, iPadOS, tvOS**, and **compatible apps running on visionOS** (configurable from app settings, e.g., sports team icons).
  - Must remain clearly tied to your app's content/brand and not resemble another app.
  - **Mandatory Requirement:** Alternate app icons on iOS and iPadOS **must include their own Dark, Clear, and Tinted variants**, and all alternate/variant icons are subject to **App Review Guidelines**.

### 3.7 Platform-Specific Icon Rules
- **iOS, iPadOS, macOS:** *No additional platform-specific exceptions beyond the specifications above.*
- **tvOS:** Maintain a **safe zone** around content so focus scaling/parallax never crops artwork. Safe zone width varies with image size, layer depth, and motion; **foreground layers are cropped more aggressively than background layers**.
- **visionOS:** **Avoid concave or hole-like shapes in the background layer** — system shadows and specular highlights invert the depth cue, making a hole appear to protrude rather than recede.
- **watchOS:** **Avoid pure black backgrounds** — lighten dark backgrounds so the circular icon does not disappear into the watch display background.

### 3.8 Videos & Change Log (`app-icons`)
- **WWDC Videos:**
  - *Say hello to the new look of app icons* (WWDC 2025, Session 220)
  - *Create icons with Icon Composer* (WWDC 2025, Session 361)
- **Change Log:**
  - `October 28, 2026`: Added guidance for app icon format options.
  - `June 8, 2026`: Refined guidance for Liquid Glass.
  - `June 9, 2025`: Updated guidance to reflect layered icons, consistency across platforms, and best practices for Liquid Glass.
  - `June 10, 2024`: Added guidance for creating dark and tinted app icon variants for iOS and iPadOS.
  - `January 31, 2024`: Clarified platform availability for alternate app icons.
  - `June 21, 2023`: Updated to include guidance for visionOS.
  - `September 14, 2022`: Added specifications for Apple Watch Ultra.

---

## 4. Images & Image Views (`images`, `image-views`)

> *Official Summaries:*
> - **Images:** To make sure your artwork looks great on all devices you support, learn how the system displays content and how to deliver art at the appropriate scale factors.
> - **Image views:** An image view displays a single image — or in some cases, an animated sequence of images — on a transparent or opaque background.

### 4.1 Coordinate System (Points) & Scale Factors

- **Points:**
  - **2D platforms (iOS, iPadOS, macOS, tvOS, watchOS):** A *point* is an abstract unit mapping to display pixels by scale factor: `@1x` = 1:1 (e.g., 10×10 px), `@2x` = 2:1 (e.g., 20×20 px), `@3x` = 3:1 (e.g., 30×30 px).
  - **visionOS:** A *point* is an **angular value**, causing content to scale dynamically with distance from the viewer; image pixels may not align 1:1 with display pixels when angled in 3D space.
- **Asset Naming:** Append `@1x`, `@2x`, or `@3x` to bitmap filenames in Xcode asset catalogs.
- **Raster Grid Alignment Tip:** Design at the **lowest resolution (`1x`)** with vector control points snapped to **whole numbers**, then scale up — because `2x` and `3x` are exact integer multiples of `1x`, edges remain crisp on all raster grids.

#### Required Scale Factors by Platform
| Platform | Required Scale Factors |
| :--- | :--- |
| **iPadOS, watchOS** | `@2x` |
| **iOS** | `@2x` and `@3x` |
| **visionOS** | `@2x` or higher *(prefer vector; see §4.5)* |
| **macOS, tvOS** | `@1x` and `@2x` |

### 4.2 Recommended File Formats

| Image Type | Recommended Format |
| :--- | :--- |
| **Bitmap or raster artwork** | **De-interlaced PNG** |
| **PNG graphics not requiring full 24-bit color** | **PNG with an 8-bit color palette** |
| **Photos** | **JPEG** (optimized as necessary) or **HEIC** |
| **Stereo or spatial photos** | **Stereo HEIC** |
| **Flat icons, interface icons, and flat artwork requiring high-resolution scaling** | **PDF or SVG** |

### 4.3 Color Profiles, Color Management & Device Testing
*(Cross-referenced with `Foundations/Color > Color management`)*
- **Always embed a color profile** in every image so devices interpret and reproduce colors accurately.
- **sRGB:** Produces accurate color across most displays (standard baseline).
- **Display P3 (Wide Color):** Supports richer, more saturated colors for lifelike photos/video and clearer visual data/status indicators on wide-color displays.
  - **Export spec for Wide Color:** Use the **Display P3** color profile at **16 bits per pixel (per channel)** and export in **PNG** format (design on a wide-color display).
  - **sRGB Fallback Variants:** Although P3 generally renders acceptably on sRGB displays, subtle P3 color pairs can merge and P3 gradients can clip on sRGB screens. Use Xcode's **asset catalog** to supply separate Display P3 and sRGB image/color variants when needed.
- **Physical Device Testing:** Always test images on real target hardware to catch pixelation, stretching, distortion, or compression artifacts.

### 4.4 Platform-Specific Image Guidance

#### tvOS — Layered Images & Parallax
- **Layer count:** **2 to 5 distinct layers** with transparency for depth; **background layer MUST be opaque** (non-opaque background triggers an error).
- **Requirement:** Mandatory for **tvOS app icons**; strongly encouraged (optional) for focusable images and **Top Shelf** artwork.
- **Focus & Parallax behavior:** On focus, standard views using system focus APIs (e.g., `FocusState`) automatically elevate the image, sway it, and illuminate its surface; after inactivity, out-of-focus items dim and the focused item expands.
- **Layer allocation:** Foreground = prominent subjects & text (keep text in foreground for clarity); Middle = secondary details & shadows; Background = opaque backdrop. Keep depth subtle (excessive 3D looks jarring). Maintain a **safe zone** around foreground layers to prevent focus-zoom clipping.
- **Delivery formats:**
  - Embedded in app bundle (asset catalog / image stack).
  - Downloaded from a server at runtime: **MUST use `.lcr` (runtime layered image)** generated from `.lsr` or Photoshop files via Xcode's `layerutil` CLI. **Never embed `.lcr` files inside the app bundle.**
- **Preview tools:** Xcode, **Parallax Previewer** (macOS), **Parallax Exporter** (Adobe Photoshop plug-in), and a physical Apple TV + television.

#### visionOS — Resolution, Spatial Photos & Spatial Scenes *(Updated Dec 16, 2025)*
- **Prefer vector art for 2D images:** Images are viewed across huge size ranges and dynamic scaling degrades fixed bitmaps (for Core Animation layers, see *Drawing sharp layer-based content in visionOS*).
- **Raster resolution vs. performance:** `@2x` suffices at standard viewing distances but can appear soft close up; higher resolutions sharpen close-up viewing at the cost of file size and runtime performance, **especially above `@6x`**. When using assets **above `@2x`**, apply high-quality image filtering (`CALayer.filters`).
- **Spatial Photos vs. Spatial Scenes (RealityKit `ImagePresentationComponent`):**
  - **Spatial photo:** Stereoscopic photo with spatial metadata (captured on iPhone 15 Pro or later, Apple Vision Pro, or compatible camera). Deliver as **Stereo HEIC** with spatial metadata so visionOS applies automatic stereo-comfort visual treatments.
  - **Spatial scene:** 3D parallax image generated from a 2D image that responds to head movement.
- **Overlaying text on spatial photos:** Use the **feathered glass background effect** (`GlassBackgroundEffect`) to add contrast and blur background detail, improving readability and reducing visual discomfort.
- **Visual comfort & layout rules:**
  - Tune spatial metadata (such as disparity adjustment) carefully when converting 2D content to avoid stereo discomfort across viewing angles.
  - **Standalone presentation:** Showcase spatial photos and spatial scenes in standalone views (sheet or window), **not inline** with other content. If inline stereoscopic display is unavoidable, provide **generous spacing** around the image so eyes can adapt to depth transitions.
  - **Spatial scene generation latency:** Generating a spatial scene from 2D can take **up to several seconds** — reserve for intentional moments (e.g., explicit user action in Photos), avoid displaying many simultaneously, and use scroll views, pagination, or explicit triggers.
  - **Immersive minimal UI:** Keep chrome minimal (e.g., Spatial Gallery: single image, small caption, single Back button, swipe navigation).
  - **Size & centering:** Display **larger spatial scenes centered in the user's field of view** to maximize the lateral head-movement parallax effect.

#### watchOS — Transparency & Autoscaling PDF Table
- **Transparency optimization:** Omit alpha/transparency on images always composited over a constant solid background color (reduces file size). Retain transparency for **complication images, menu icons, and template interface icons** where alpha controls tinting.
- **Autoscaling PDFs:** Design a single vector PDF sized for **40mm and 42mm screens at `@2x`**; WatchKit automatically scales it across watch sizes:

| Apple Watch Case Size | Automatic WatchKit PDF Image Scale |
| :--- | :--- |
| **38mm** | **90%** |
| **40mm** | **100%** *(baseline)* |
| **41mm** | **106%** |
| **42mm** | **100%** *(baseline)* |
| **44mm** | **110%** |
| **45mm** | **119%** |
| **49mm** *(Ultra)* | **119%** |

### 4.5 Image Views (`image-views`)
- **Capabilities:** Displays a single image (PNG, JPEG, PDF, etc.) or animated image sequence on a transparent or opaque background; supports stretching, scaling, sizing to fit, or pinning.
- **Non-interactive by design:** Use an image view strictly for display. To make an image interactive, configure a **system button** (or **image button** on macOS) rather than attaching tap/click handlers to an image view.
- **Icons vs. Image Views:** Use **SF Symbols** or **interface icons (glyphs/template images)** — not plain image views — for UI icons so they inherit user accent colors, rendering modes, and vector scaling.
- **Text Overlays / Scrims over Imagery:** Compositing text directly on photos harms both image clarity and text legibility. Ensure high contrast and separate the text using a **text shadow** or **background layer/scrim** (and on visionOS over spatial photos, use **feathered `GlassBackgroundEffect`**).
- **Animated Image Sequences:** Use a **consistent size and shape** across all frames, and prescale frames to the view dimensions to eliminate runtime scaling overhead.
- **Platform Considerations for Image Views:**
  - *iOS / iPadOS:* No additional considerations.
  - *macOS:* Use an **image well** for editable image containers (supports copy, paste, drag-and-drop, and Delete key to clear); use an **image button** for clickable images triggering immediate actions.
  - *tvOS:* Supports multi-layer transparent images with parallax.
  - *visionOS:* Windows support 2D, stereoscopic, and spatial photos inside image views; RealityKit (`ImagePresentationComponent`) displays any image type outside image views alongside 3D content or generates spatial scenes from 2D images.
  - *watchOS:* Prefer **SwiftUI** animations over WatchKit frame sequences (`WKImageAnimatable` only if necessary).
- **Developer APIs:** `Image` (SwiftUI), `UIImageView` (UIKit), `NSImageView` (AppKit), `WKImageAnimatable` (WatchKit), `ImagePresentationComponent` (RealityKit).
- **WWDC Videos:** *Support HDR images in your app* (WWDC 2023, Session 10181); *Add rich graphics to your SwiftUI app* (WWDC 2021, Session 10021).
- **Change Logs:**
  - `images`: `Dec 16, 2025` (visionOS spatial photos/scenes); `Dec 5, 2023` (visionOS raster resolution); `Jun 21, 2023` (visionOS); `Sep 14, 2022` (Apple Watch Ultra).
  - `image-views`: `Jun 21, 2023` (visionOS).

---

## 5. Data Visualization: Charting Data & Charts (`charting-data`, `charts`)

> *Official Summaries:*
> - **Charting data:** Presenting data in a chart can help you communicate information with clarity and appeal.
> - **Charts:** Organize data in a chart to communicate information with clarity and visual appeal.

### 5.1 When to Use (and Not Use) a Chart (`charting-data`)
- **Appropriate Data-Driven Tasks:**
  1. **Analyzing trends** from historical or predicted values.
  2. **Visualizing current state** of a time-varying process, system, or quantity.
  3. **Comparing data** across multiple categories or the same item across different times.
- **When NOT to chart:** If users only need raw data lookup without analytical synthesis or comparison, present a **scrollable, searchable, sortable list or table** instead.
- **Progressive Disclosure & Simplicity:** Never overload a single chart. Let users progressively reveal subsets or deeper detail (e.g., offering simple preview charts that open fuller interactive views, or staging chart complexity so users learn interactions gradually).
- **Familiar vs. Novel Visualizations:** Prefer familiar chart types (bar, line, point). If inventing a novel chart (e.g., Apple Watch **Activity Rings**), explicitly onboard/teach users how to read it (such as animating each ring individually during pairing to map Move, Exercise, and Stand).
- **Multi-Level Data Perspective:** Inspect datasets at **macro** (totals, averages), **mid** (meaningful subsets), and **micro** (individual data points) levels to surface valuable context.
- **Chart Sizing:** Size charts proportionally to detail density and interactivity — large enough for legible labels/annotations and comfortable scrubbing, or intentionally compact for glanceable previews/sparklines that drill down into larger views.
- **Visual Consistency & Dataset Continuity:**
  - Use a **consistent chart type and visual style** across charts serving similar purposes; deviate only to signal meaningful differences.
  - Maintain **strict visual continuity** (identical chart type, colors, marks, annotations, layout, and descriptive style) across multiple views of the **same dataset** (e.g., Health Trends small sparkline cards → expanded full chart view).

### 5.2 Chart Anatomy (`charts`)

| Component | Definition & Role |
| :--- | :--- |
| **Mark** | Visual representation of a single data value (bar, line, point, etc.) mapped from one or more data series. |
| **Plotting / Plot Area** | *Plotting* is depicting values via marks; the *plot area* is the bounded region containing the marks. |
| **Scale** | Maps domain values (numbers, dates, categories) to visual mark attributes (position, height, color, etc.). |
| **Axis** | Frame of reference along plot edges (typically one horizontal X axis and one vertical Y axis) representing a variable (time, quantity, category). |
| **Ticks** | Reference markers along an axis pinpointing key values (e.g., `0`, `50%`, `100%`). |
| **Grid Lines** | Lines extending from ticks across the plot area to help estimate values far from an axis. |
| **Labels & Annotations** | Visible text naming axes, ticks, grid lines, or marks, plus contextual **titles, subtitles, summaries, and annotations**. |
| **Legend** | Explains **non-positional visual encodings** (such as color or mark shape denoting different categories). |
| **Accessibility Labels** | Programmatic descriptions for VoiceOver and assistive technologies (distinct from visible labels). |

### 5.3 Core Mark Types & Combinations

| Mark Type | Best Use Cases | Official Examples & Notes |
| :--- | :--- | :--- |
| **Bar** | Comparing values across discrete categories, showing part-to-whole proportions, or visualizing time-series **sums** per interval. | Total daily steps over a month; Activity Ring hourly bars; stacked iPhone Storage bar. |
| **Line** | Continuous change over time for a connected data series; **slope** communicates rate/magnitude of change and overall trends. | Stock price performance over 1 day, 1 month, or 5 years. |
| **Point** | Depicting visually distinct individual measurements, showing relationships between **two variables**, and exposing **outliers and clusters**. | Daily heart rate (BPM) readings over 5.5 months; systolic/diastolic blood pressure readings. |
| **Combined Marks** | Overlay marks when it improves comprehension — e.g., **point marks on top of a line chart** to show both the overall trend and exact individual readings. | Trend + point emphasis. |

### 5.4 Axes, Ranges, Bounds, Ticks & Grid Lines

| Design Decision | Guideline | Examples |
| :--- | :--- | :--- |
| **Fixed Range** | Use when domain minimum and maximum are intrinsically meaningful for all possible data. | Battery charge: fixed **0% to 100%**. |
| **Dynamic Range** | Use when values vary widely across periods and marks should fill the plot area proportionally. | Health Steps Y-axis adjusts upper bound between Weekly and Monthly views. |
| **Lower Bound (Zero vs. Non-Zero)** | • **Use `0` for bar charts** so relative bar heights remain visually accurate.<br>• **Consider non-zero bounds** when meaningful variation sits far from zero (e.g., heart rate charts where a 0 BPM baseline would flatten resting vs. active differences). | Steps bar chart (0 baseline) vs. Heart Rate (focused physiological range). |
| **Tick & Grid Sequences** | Prefer **familiar numeric intervals** (`0, 5, 10...`) over awkward offsets (`1, 6, 11...`) so users parse step sizes instantly. | Standard base-5 / base-10 / calendar intervals. |
| **Grid Line & Label Density** | Balance estimation precision against visual clutter. When interactive inspection (scrubbing) is supported, use **fewer grid lines and lighter label colors** so the data stays dominant. | Interactive charts rely less on dense static grids. |

### 5.5 Descriptive Content, Visual Hierarchy, Layout & Interactivity
- **Upfront Purpose & Takeaway Summaries:** Write clear titles, subtitles, and plain-language headline summaries that convey the chart's purpose and key message **before** users examine marks (e.g., Weather: *"Chance of light rain in the next hour"*). Essential for glanceability, cognitive accessibility, and VoiceOver users deciding whether to drill in — though visible summaries **never replace** accessibility labels.
- **Visual Hierarchy:** Data marks must be the most prominent element; axes, grid lines, and descriptions stay visually subordinate.
- **Compact Layouts:**
  - Maximize plot area width.
  - Keep vertical (Y) axis labels as **short as possible** without losing clarity.
  - Move units into the chart title/header rather than repeating them on every tick.
  - Consider placing longer category/axis labels **inside the plot area** if they don't obscure marks.
- **Interface Alignment:**
  - Align the chart's **leading edge** cleanly with surrounding UI views.
  - Place labels for vertical grid lines on the **trailing side** of each line.
  - Consider moving the **Y axis to the trailing edge** so Y-axis tick labels do not protrude past the leading alignment edge.
  - Use a **tick mark** to anchor any label that might otherwise appear unattached.
- **Interactivity Rules:**
  - **Never require interaction to reveal critical information** (e.g., Stocks shows the full price curve immediately; dragging a vertical scrubber reveals point-in-time values on demand).
  - **Generous Hit Targets:** Individual marks are often too small for touch, pointer, or reduced motor control — expand the interactive target to the **entire plot area** so users can scrub smoothly across values.
  - **Keyboard, Full Keyboard Access & Switch Control:** Default linear traversal follows data-file order and can be unusable on large sets. Provide custom navigation via accessibility APIs (e.g., `accessibilityRespondsToUserInteraction(_:)`) to:
    1. Define a logical, predictable path (e.g., stepping sequentially along the X axis).
    2. Group very large datasets so focus steps across **subsets of values** rather than every individual point.
    *(Both improvements also enhance non-interactive VoiceOver navigation.)*
  - **Communicating Dynamic Changes:** Animate changes to marks or axes visually, **and** post accessibility change notifications (`UIAccessibility.Notification` in UIKit / `NSAccessibility.Notification` in AppKit) so VoiceOver users and users with Reduce Motion enabled are notified.

### 5.6 Color Distinction & Visual Separation
- **Never rely on color alone:** Pair color with redundant encodings such as **distinct mark shapes or patterns** for color-blind accessibility (e.g., Health Blood Pressure uses **red circles** for systolic values and **black/white diamonds** for diastolic values).
- **Separate contiguous colored regions:** In stacked bar charts where differently colored segments touch (e.g., iPhone Storage Settings), insert a **narrow strip of empty space / visual separator** between adjacent segments so each category remains distinct.

### 5.7 Accessibility & Audio Graphs (`charts#Enhancing-the-accessibility-of-a-chart`)
- **Swift Charts Built-In Support:** Automatically provides a default **Audio Graphs** implementation plus default accessibility elements describing each mark (or group of marks).
- **Audio Graphs:** Feeds chart data to VoiceOver to synthesize an **audible pitch/tone representation** of values and trends, plus a spoken chart title and descriptive summary.
  - *Fallback if not using Audio Graphs:* Manually provide a structural overview stating the **chart type** (bar, line, etc.), **what each axis represents**, and **upper/lower axis bounds**.
- **Accessibility Element Granularity:** Unlike a standard image (one accessibility label), choose granularity to match the chart's goal:
  - *Per-mark labels:* When individual readings matter (e.g., Health daily Steps bar chart).
  - *Grouped-region summaries:* When overall contour/range matters more than isolated points (e.g., Maps cycling route elevation chart summarizes distance and elevation change per ~1/5th segment).
  - *Single high-level label:* When a small preview chart acts purely as a button opening a full chart view.
- **5 Authoring Rules for Chart Accessibility Labels:**
  1. **Prioritize clarity and comprehensiveness:** Pair every value with concise context (date, location) without redundantly repeating axis names already provided by Audio Graphs or the chart overview; state context first, then element details.
  2. **Avoid subjective terms:** Never use interpretive words like *"rapidly"*, *"gradually"*, or *"almost"* — report actual numeric values so users form their own interpretations.
  3. **Avoid ambiguous formats and abbreviations:** Write `"June 6"` instead of `"6/6"`; spell out `"60 minutes"` or `"60 meters"` instead of `"60m"`.
  4. **Describe semantic meaning, not visual appearance:** Name what each data series represents — do **not** read out visual colors (e.g., "red" or "blue") that add noise.
  5. **Maintain consistent axis ordering:** Refer to axes in the same order app-wide (e.g., always mention X axis before Y axis).
- **Hide Visible Axis & Tick Labels from Assistive Technologies:** Because VoiceOver obtains values and trends through mark accessibility labels and Audio Graphs, hide decorative/visual axis and tick text labels from assistive technologies to prevent clutter and repetition.

### 5.8 Platform Considerations, Videos & Change Log (`charting-data`, `charts`)
- **iOS, iPadOS, macOS, tvOS, visionOS:** *No additional considerations.*
- **watchOS:** Avoid complex chart interactions. Prioritize **glanceable information** (e.g., Heart Rate showing today's chart) and simple interactions; offload multi-period exploration and mark-by-mark inspection to a companion iOS/iPadOS/macOS app (e.g., Health on iPhone).
- **Developer Documentation:** `Swift Charts`, `Creating a chart using Swift Charts`, `Audio graphs`.
- **WWDC Videos:**
  - *Bring Swift Charts to the third dimension* (WWDC 2025, Session 313 — `Chart3D`)
  - *Design app experiences with charts* (WWDC 2022, Session 110342)
  - *Design an effective chart* (WWDC 2022, Session 110340)
- **Change Log (`charting-data` & `charts`):** `September 23, 2022` — New pages.
