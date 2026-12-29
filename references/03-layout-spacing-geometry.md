# Apple Human Interface Guidelines — Reference Report 03: Layout, Spacing, Grids, Screen Geometry & Windowing

> **Scope & Provenance:** Synthesized directly from the **live Apple HIG DocC JSON API** (`developer.apple.com/tutorials/data/design/human-interface-guidelines/*.json`, audited December 2026) and cross-checked against the December 2026 Apple HIG Markdown mirror (`realmaitreal/Human-Interface-Guidelines`).
> - **Primary HIG pages fetched & audited verbatim:** `layout`, `spatial-layout`, `windows`, `split-views`, `scroll-views`, `going-full-screen`, `multitasking`.
> - **Cross-referenced live HIG pages (for exact hit targets, spacing, scale factors, concentricity, and foldable geometry):** `accessibility`, `buttons`, `designing-for-games`, `designing-for-iphone-duo`, `eyes`, `game-controls`, `images`, `materials`, `panels`, `sidebars`, `toolbars`, `boxes`, `lists-and-tables`, and platform `designing-for-*` guides.
> - **Clearly labeled supplements:** Where Apple retired static device tables on September 9, 2026, the last published Apple HIG Specifications revision (September 9, 2025) and WWDC25/SDK SwiftUI & UIKit layout/concentricity specifications are clearly badged as `[Historical HIG Spec — Sep 2025]` or `[Apple WWDC25 / SDK Spec]`.

---

## Table of Contents

1. [Visual Hierarchy, Grouping & Edge-to-Edge Content](#1-visual-hierarchy-grouping--edge-to-edge-content)
2. [Adaptability, Size Classes & Dynamic Type Reflow](#2-adaptability-size-classes--dynamic-type-reflow)
3. [Layout Guides, Safe Areas & Reserved Regions](#3-layout-guides-safe-areas--reserved-regions)
4. [Screen Geometry, Scale Factors & Device Dimension Specifications](#4-screen-geometry-scale-factors--device-dimension-specifications)
5. [Hit Target Dimensions & Control Spacing Across All Platforms](#5-hit-target-dimensions--control-spacing-across-all-platforms)
6. [Concentric Geometry, Corner Radius Math & Liquid Glass Spacing](#6-concentric-geometry-corner-radius-math--liquid-glass-spacing)
7. [Platform-Specific Layout & Grid Specifications](#7-platform-specific-layout--grid-specifications)
8. [Spatial Layout (visionOS)](#8-spatial-layout-visionos)
9. [Windows & Volumes (iPadOS, macOS, visionOS)](#9-windows--volumes-ipados-macos-visionos)
10. [Split Views, Sidebars & Inspectors](#10-split-views-sidebars--inspectors)
11. [Scroll Views, Scroll Edge Effects & Look to Scroll](#11-scroll-views-scroll-edge-effects--look-to-scroll)
12. [Going Full Screen](#12-going-full-screen)
13. [Multitasking & Multi-Window Workflows](#13-multitasking--multi-window-workflows)
14. [Authoritative Developer API & WWDC Video Index](#14-authoritative-developer-api--wwdc-video-index)

---

## 1. Visual Hierarchy, Grouping & Edge-to-Edge Content

*Source: HIG `layout` (Updated Sep 9, 2026), `materials`, `sidebars`, `toolbars`, `boxes`.*

### 1.1 Core Visual Hierarchy Rules (`layout`)
1. **Order content by relative importance:** People start viewing content in reading order — **top to bottom** and **leading to trailing** — so place the most important items near the top and leading side of the window or display. Prefer standard system components that automatically flip for Right-to-Left (RTL) languages (`right-to-left`).
2. **Align elements for scannability; indent for subordination:** Alignment makes an interface neat, organized, and trackable during scrolling/eye scanning. People assume aligned items are related and perceive **indented items as subordinate** to the item they follow.
3. **Group related items deliberately:** Use **negative space**, **container shapes** (e.g., `GroupBox` / `NSBox` / secondary & tertiary background fills), **materials**, or **separator lines** to distinguish related from unrelated elements.
   - *Boxes rule (`boxes`):* Keep boxes relatively small compared to their containing view; avoid nesting boxes inside boxes — instead use **padding and alignment** to communicate subgroups inside a box. On iOS/iPadOS, boxes use secondary and tertiary background colors by default; on macOS, titles appear above the box.
4. **Use progressive disclosure:** Reduce initial clutter and choice overload using disclosure triangles, menus, nested views, or horizontally/vertically scrollable sections (especially effective for media apps: video, music, books).

### 1.2 Differentiating Controls from Content (Liquid Glass & Edge-to-Edge Bleed)
- **Two-layer architecture (`layout`, `materials`):**
  - **Floating Control Layer (Liquid Glass):** Controls and navigation elements (toolbars, tab bars, sidebars) float above content using Liquid Glass. **Never apply Liquid Glass to the content layer** (exception: transient interactive controls like sliders and toggles when actively engaged). Use **standard materials** (`ultraThin`, `thin`, `regular`, `thick` via `UIBlurEffect` / `UIVibrancyEffect` / `NSVisualEffectView`) to structure content beneath Liquid Glass.
  - **Liquid Glass Variants (`materials`):**
    - `regular` (default): Blurs and adjusts background luminosity for legibility; use for alerts, sidebars, popovers, or text-heavy controls.
    - `clear`: Highly translucent; **only** use over visually rich media (photos/videos). If underlying media is bright, add a **dark dimming layer at 35% opacity** (not needed over dark media or with standard `AVKit` playback controls).
- **No solid/semi-opaque bar backplates:** Instead of placing solid or semi-opaque background colors beneath floating controls, use a **scroll edge effect** (`ScrollEdgeEffectStyle`) to visually elevate controls over scrolling content.
- **Edge-to-edge full-screen bleed:** Extend full-screen background content **underneath sidebars, toolbars, and tab bars** to fill the entire screen or window.
- **Background Extension Effect (`layout`, `sidebars`):**
  - When scaling a full-bleed background image to the window edge causes a sidebar or inspector to obscure important image subjects, apply a **background extension effect** — SwiftUI `backgroundExtensionEffect()` / UIKit `UIBackgroundExtensionView` — which **flips (mirrors) and blurs** the image beneath adjacent components so it extends seamlessly to the screen edge.
  - *HIG Do / Don't (`sidebars`):*
    - **Don't:** Stop a hero/header image abruptly at the trailing edge of the sidebar.
    - **Do:** Apply `backgroundExtensionEffect()` so the photo flips, blurs, and extends cleanly beneath the floating Liquid Glass sidebar to the leading window edge.

---

## 2. Adaptability, Size Classes & Dynamic Type Reflow

*Source: HIG `layout` (Updated Sep 9, 2026), `accessibility`, `designing-for-iphone-duo`.*

### 2.1 Environment Characteristics Every App Must Handle (`layout`)
Use SwiftUI or Auto Layout to adapt to:
1. Regular and compact horizontal and vertical **size classes**.
2. Different **device screen sizes**.
3. Different **device orientations and aspect ratios** (even orientation-locked apps like landscape-only games must still resize gracefully across devices and window sizes).
4. **System hardware features** (e.g., Dynamic Island, Mac camera housing, rounded display corners, iPhone Duo hinge/cameras).
5. **External display support, Display Zoom, and resizable windows** on iPad and Mac (and iPhone Mirroring on macOS).
6. **Text-size changes** (Dynamic Type).
7. **Locale-based internationalization** (LTR/RTL layout direction, date/time/number formats, font variation, text length expansion).

### 2.2 Size Classes (iOS & iPadOS)
Size classes indicate available horizontal and vertical layout space independent of device model or physical orientation:
- **Horizontal size class:** `compact` (narrow) or `regular` (wide).
- **Vertical size class:** `compact` (short) or `regular` (tall).
- **All four combinations can occur in iOS and iPadOS** depending on device type, window configuration, multitasking state (full screen, windowed, Slide Over, Split View), or iPhone Mirroring on macOS:

| Horizontal Size Class | Vertical Size Class | Visual Footprint (HIG Illustrations) | Typical Runtime Contexts |
| :--- | :--- | :--- | :--- |
| **Compact** | **Compact** | Narrow & short (~¼ iPad screen) | Small iPhone/standard iPhone in landscape; compact quarter-screen iPad window; resized iPhone Mirroring window |
| **Compact** | **Regular** | Narrow & tall (~½ iPad screen) | All slab iPhones in portrait; iPhone Duo outer display; Slide Over / narrow tall iPad window; narrow iPad Split View pane |
| **Regular** | **Compact** | Wide & short (~½ iPad screen) | Plus / Pro Max iPhones in landscape; wide short iPad window |
| **Regular** | **Regular** | Wide & tall (most/full iPad screen) | All iPads in full screen (portrait & landscape); large iPad windows; iPhone Duo inner display (open) |

#### Mandatory Size-Class Rules (`layout`)
- **Determine layout from size classes, never device type (*idiom*) or orientation:** Device idiom and orientation do not tell your app how much space it actually has (e.g., freeform resizable windows on iPadOS, iPhone Mirroring on macOS, iPhone apps running on macOS, iPhone Duo folds).
- **Design for all four combinations in both aspect ratios:** Never assume `regular width + compact height` only means iPhone landscape, or `compact width + regular height` only means iPhone portrait.
- **Keep functionality identical across size classes:** Never remove features in smaller spaces. Instead, adjust *how much* is simultaneously visible onscreen — e.g., convert a **tab bar ↔ sidebar** (`TabViewStyle.sidebarAdaptable`), or move secondary actions into a system overflow menu.
- **Preserve platform idiom:** Even as size classes change during resizing, the app's device idiom stays recognizable and familiar to its platform.
- **APIs:** SwiftUI `UserInterfaceSizeClass` (`@Environment(\.horizontalSizeClass)` / `\.verticalSizeClass`); UIKit `UITraitChangeObservable`.

### 2.3 Dynamic Type & Text-Size Reflow (`layout`, `accessibility`)
- System-level Dynamic Type enlargement must be supported — ideally allowing text enlargement of **at least 200%** (or **140% in watchOS**).
- **Required layout adaptations at larger text sizes:**
  - Reflow horizontally adjacent views into **vertical stacks** to give text full width.
  - Allow table rows and containers to **grow in height** dynamically (never clip or overlap).
  - Allow single-line rows to **wrap across multiple lines**.
- **Unity games:** Use Apple's Accessibility Unity plug-in for Dynamic Type support.

### 2.4 Background Artwork Scaling & Testing (`layout`)
- **Background artwork:** Never distort aspect ratio when display proportions change (including very wide-and-short or tall-and-narrow windows). Scale artwork to fill completely (aspect-fill) and extend bleed beyond standard display ratios so cropping, letterboxing, or pillarboxing is avoided.
- **Testing strategy:** Test the **largest and smallest layouts first**, across size classes, localizations, and text sizes. Use **Xcode Device Hub** to simulate resized iPad windows, iPhone Mirroring on Mac, and iPhone Duo poses.

---

## 3. Layout Guides, Safe Areas & Reserved Regions

*Source: HIG `layout`, `windows`, `going-full-screen`, `designing-for-iphone-duo`, `game-controls`.*

### 3.1 Layout Guides
- A **layout guide** defines a rectangular region used to position, align, and space content (`UILayoutGuide` in UIKit; `NSLayoutGuide` in AppKit).
- System-predefined guides include:
  - **`layoutMarginsGuide`** `[Apple SDK Spec]`: Applies standard container inner margins from view/screen edges.
  - **`readableContentGuide`** `[Apple SDK Spec]`: Constrains horizontal measure of text blocks to an optimal readable line length on wide screens (iPad, Mac) so lines don't span edge-to-edge.
- Custom layout guides can be defined for bespoke grid/alignment relationships.

### 3.2 Safe Areas (Cross-Platform)
A **safe area** defines the region within a window unobstructed by hardware features or system/overlay UI (`SafeAreaRegions` in SwiftUI; `safeAreaLayoutGuide` / `safeAreaInsets` in UIKit).

| Platform | Hardware & System Obstructions Covered by Safe Area / Layout Rules | Key HIG Rules & APIs |
| :--- | :--- | :--- |
| **iOS** | Dynamic Island / sensor housing, status bar, rounded display corners, Home indicator, virtual keyboard, top/bottom toolbars & tab bars, Camera Control bezel overlay (iPhone 16+) | Respect safe areas for interactive controls and primary content; extend backgrounds edge-to-edge behind bars. Virtual game buttons must not overlap Home indicator or Dynamic Island (`game-controls`). |
| **iPadOS** | Status bar, rounded display corners, Home indicator, Dock, **window controls at leading edge of toolbar** (when windowed), Stage Manager / multitasking chrome | When windowed, move leading-edge toolbar items inward so system window controls do not overlap them (`windows`). |
| **macOS** | **Top-center camera housing (notch)** on MacBook models, menu bar, window titlebar/frame controls, bottom screen edge risk | Never display content behind the top camera housing (`NSPrefersDisplaySafeAreaCompatibilityMode`); use system full-screen support (`toggleFullScreen(_:)`) to handle it automatically. **Avoid placing controls or critical info at the bottom of a window**, since users frequently drag windows partly below the bottom of the screen. |
| **tvOS** | TV overscan cropping & display compatibility variance | **Explicit Safe Area Inset:** **60 pt** top and bottom, **80 pt** left and right (`layout`). |
| **watchOS** | Curved/rounded display corners, system time/title in top-trailing corner, corner toolbar buttons, Digital Crown scroll/page indicator | Use system toolbar placements (`topBarLeading`, `topBarTrailing`, `bottomBar`) so the system automatically shifts time/title. |
| **visionOS** | Window frame/ornaments, bottom window bar & close button, slightly thicker trailing/bottom scroll indicator | Increase tight margins if needed so the visionOS scroll indicator does not overlap content (`scroll-views`). Inset inline 3D content so it doesn't collide with window edges (`layout`). |

### 3.3 Reserved Regions & Foldable Geometry — iPhone Duo (`designing-for-iphone-duo`, Sep 9, 2026)
On foldable **iPhone Duo**, available space is additionally shaped by **reserved regions** (`ReservedRegion` in SwiftUI; `UIView.ReservedRegion` in UIKit):
1. **Outer front-facing camera:** Always present in the corner; expands into the Dynamic Island for Live Activities. Vertically aligned with side-mounted controls.
2. **Inner front-facing camera:** Hidden behind the display when inactive; when active, UI shifts aside to reveal it.
3. **Folding region (center hinge):** Conditional when partially folded; divides the inner display into multiple usable regions, excluding the center hinge band.
   - Standard components (alerts, sheets, context menus, split views) adapt automatically.
   - In grid layouts, **prefer an even number of columns** so content splits cleanly across the hinge.
   - Avoid dramatic layout jumps while folding; displace only what is required.
4. **Arrangement Views (`ArrangementView` / `UIArrangementViewController`):** Container for a primary + secondary view:
   - *Split arrangement:* Splits horizontally when wider than tall, vertically when taller than wide.
   - *Overlay arrangement:* Layers primary over secondary when flat; moves them side-by-side when partially folded.
   - Always keep navigation containers (`NavigationSplitView`, `TabView`) *outside* arrangement views.
5. **Vertical Controls Axis (iPhone Duo):** On the outer display and inner landscape display, Dynamic Island, status bar, toolbar, and tab bar sit along the **vertical side edge** (preserving vertical content height; staying hardware-aligned even in RTL). In inner Split View multitasking, each app places its vertical controls on its **outer edge**. Only the inner portrait pose reverts to standard horizontal top/bottom bars.

---

## 4. Screen Geometry, Scale Factors & Device Dimension Specifications

### 4.1 Critical Live HIG Policy Change (September 9, 2026)
> **Important Finding:** In the **September 9, 2026** update to `layout` (*"Updated guidance to reflect current best practices"*), Apple **removed the hardcoded device-by-device screen resolution tables** from the live `layout` page. Apple's official policy is now **size-class-first, fluid-resizing design** tested in **Xcode Device Hub**, because resizable iPadOS windows, iPhone Mirroring on macOS, Display Zoom, and dual-screen iPhone Duo mean an app's viewport is no longer tied 1:1 to a device screen.

Below are:
1. The **live HIG Scale Factors & watchOS PDF Autoscaling tables** (verbatim from live `images`).
2. The **last published Apple HIG Device Screen Dimensions & Size Classes Reference Tables** (from the September 9, 2025 HIG `layout` update, verified against Apple's technical specifications).

### 4.2 Official Scale Factors Table (Live HIG `images`)
A **point (`pt`)** is an abstract unit mapping to pixels by scale factor on 2D displays (`@1x` = 1:1, `@2x` = 2:1, `@3x` = 3:1), and to an **angular measurement** on visionOS.

| Platform | Required Bitmap Asset Scale Factors | Notes (`images`) |
| :--- | :--- | :--- |
| **iPadOS, watchOS** | `@2x` | Design vectors at 1x whole-unit coordinates so 2x/3x align cleanly to raster grids. |
| **iOS** | `@2x` and `@3x` | All modern Super Retina / OLED iPhones render at `@3x`. |
| **visionOS** | `@2x` or higher | Prefer vector artwork; rasterized assets >`@2x` improve close-up sharpness, but resolutions **above `@6x`** may impact runtime performance. Use high-quality image filtering (`CALayer.filters`). |
| **macOS, tvOS** | `@1x` and `@2x` | macOS supports non-Retina (`@1x`) and Retina (`@2x`); tvOS supports 1080p HD (`@1x`) and 4K UHD (`@2x`). |

### 4.3 watchOS Autoscaling PDF Table (Live HIG `images`)
Design a single vector PDF asset for 40mm / 42mm screens at `@2x`; WatchKit scales automatically:

| Apple Watch Case Size | Image Scale |
| :--- | :--- |
| **38mm** | 90% |
| **40mm** | 100% |
| **41mm** | 106% |
| **42mm** (Series 3 / legacy baseline) | 100% |
| **44mm** | 110% |
| **45mm** | 119% |
| **49mm** | 119% |

### 4.4 Device Screen Sizes, Rendered Pixels & Size Classes `[Historical HIG Spec — Sep 2025 + Verified Apple Hardware Specs]`

#### iOS (iPhone) Device Specifications

| Device Model(s) | Diagonal | Logical Viewport (`pt`, Portrait) | Native Rendered (`px`, Portrait) | Scale Factor | Portrait Size Classes (W × H) | Landscape Size Classes (W × H) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **iPhone 17 Pro Max / 16 Pro Max** | 6.9″ | `440 × 956 pt` | `1320 × 2868 px` | `@3x` | Compact × Regular | **Regular × Compact** |
| **iPhone 16 Plus / 15 Pro Max / 15 Plus / 14 Pro Max** | 6.7″ | `430 × 932 pt` | `1290 × 2796 px` | `@3x` | Compact × Regular | **Regular × Compact** |
| **iPhone Air** | 6.5″ | `420 × 912 pt` | `1260 × 2736 px` | `@3x` | Compact × Regular | Compact × Compact |
| **iPhone 17 / 17 Pro / 16 Pro** | 6.3″ | `402 × 874 pt` | `1206 × 2622 px` | `@3x` | Compact × Regular | Compact × Compact |
| **iPhone 16 / 15 Pro / 15 / 14 Pro** | 6.1″ | `393 × 852 pt` | `1179 × 2556 px` | `@3x` | Compact × Regular | Compact × Compact |
| **iPhone 16e / 14 / 13 / 13 Pro / 12 / 12 Pro** | 6.1″ | `390 × 844 pt` | `1170 × 2532 px` | `@3x` | Compact × Regular | Compact × Compact |
| **iPhone 13 mini / 12 mini** | 5.4″ | `375 × 812 pt` | `1080 × 2340 px` *(rendered 1125×2436 downsampled)* | `@3x` | Compact × Regular | Compact × Compact |
| **iPhone SE (2nd & 3rd gen)** | 4.7″ | `375 × 667 pt` | `750 × 1334 px` | `@2x` | Compact × Regular | Compact × Compact |

> **Display Zoom Note:** When users enable *Display Zoom* (Larger Text), larger iPhones report the logical viewport of the next smaller screen tier (e.g., 430 pt → 375 pt or 402 pt → 375 pt). Never hardcode device-width breakpoints.

#### iPadOS (iPad) Device Specifications

| Device Model(s) | Logical Viewport (`pt`, Portrait) | Native Rendered (`px`, Portrait) | Scale Factor | Full-Screen Portrait (W × H) | Full-Screen Landscape (W × H) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **iPad Pro 13-inch (M4 / M5)** | `1032 × 1376 pt` | `2064 × 2752 px` | `@2x` | Regular × Regular | Regular × Regular |
| **iPad Air 13-inch / iPad Pro 12.9-inch (1st–6th gen)** | `1024 × 1366 pt` | `2048 × 2732 px` | `@2x` | Regular × Regular | Regular × Regular |
| **iPad Pro 11-inch (M4 / M5)** | `834 × 1210 pt` | `1668 × 2420 px` | `@2x` | Regular × Regular | Regular × Regular |
| **iPad Pro 11-inch (1st–4th gen)** | `834 × 1194 pt` | `1668 × 2388 px` | `@2x` | Regular × Regular | Regular × Regular |
| **iPad Air 11-inch / iPad Air (4th–5th gen 10.9″) / iPad (10th–11th gen)** | `820 × 1180 pt` | `1640 × 2360 px` | `@2x` | Regular × Regular | Regular × Regular |
| **iPad mini (6th / 7th gen, 8.3″)** | `744 × 1133 pt` | `1488 × 2266 px` | `@2x` | Regular × Regular | Regular × Regular |

> **iPad Multitasking / Windowed Size Classes:** Although all iPads report `Regular × Regular` when full screen, **any** iPad app window resized in iPadOS Windowed mode, Stage Manager, Split View, or Slide Over can dynamically transition into `Compact × Regular`, `Regular × Compact`, or `Compact × Compact` depending on its current window dimensions.

#### watchOS (Apple Watch) Device Specifications

| Device Model(s) | Case Size | Logical Viewport (`pt`) | Native Rendered (`px`) | Scale Factor |
| :--- | :--- | :--- | :--- | :--- |
| **Apple Watch Ultra 3** | 49mm | `211 × 257 pt` | `422 × 514 px` | `@2x` |
| **Apple Watch Ultra / Ultra 2** | 49mm | `205 × 251 pt` | `410 × 502 px` | `@2x` |
| **Apple Watch Series 11 / Series 10** | 46mm | `208 × 248 pt` | `416 × 496 px` | `@2x` |
| **Apple Watch Series 7 / 8 / 9** | 45mm | `198 × 242 pt` | `396 × 484 px` | `@2x` |
| **Apple Watch Series 11 / Series 10** | 42mm | `187 × 223 pt` | `374 × 446 px` | `@2x` |
| **Apple Watch SE 3 / SE (2nd gen) / Series 4–6** | 44mm | `184 × 224 pt` | `368 × 448 px` | `@2x` |
| **Apple Watch Series 7 / 8 / 9** | 41mm | `176 × 215 pt` | `352 × 430 px` | `@2x` |
| **Apple Watch SE 3 / SE (2nd gen) / Series 4–6** | 40mm | `162 × 197 pt` | `324 × 394 px` | `@2x` |

#### tvOS & visionOS Reference Geometry

| Platform | Logical Canvas / Default Size | Rendered Resolution / Scaling | Safe Area / Spatial Metrics |
| :--- | :--- | :--- | :--- |
| **tvOS** | `1920 × 1080 pt` (16:9) | `1920 × 1080 px` (`@1x`) / `3840 × 2160 px` (`@2x` 4K) | **60 pt** top & bottom; **80 pt** left & right (live `layout`) |
| **visionOS** | Default window: **`1280 × 720 pt`** (live `windows`) | Angular points; dynamic scaling by default | Opens **~2 m** in front of viewer (~**3 m** apparent width); comfortable reading distance **≥ 1 m** (live `windows`, `eyes`) |

---

## 5. Hit Target Dimensions & Control Spacing Across All Platforms

*Source: Live HIG `accessibility` (Mobility), `buttons`, `designing-for-games`, `eyes`, `game-controls`, `layout`, `spatial-layout`.*

### 5.1 Official Platform Hit Target Matrix (Verbatim from `accessibility` & `designing-for-games`)

| Platform | Default Control / Hit Target Size | Absolute Minimum Control Size | Primary Input Ergonomics |
| :--- | :--- | :--- | :--- |
| **iOS, iPadOS** | **`44 × 44 pt`** | **`28 × 28 pt`** | Touch fingertip (44×44 pt mandatory for frequent/primary controls; 28×28 pt only for less important controls like secondary game menus per `game-controls`) |
| **macOS** | **`28 × 28 pt`** | **`20 × 20 pt`** | Mouse / trackpad pointer; on touch-display Macs, support larger tap targets / controls that expand on touch without altering pointer-optimized resting density (`designing-for-macos`) |
| **tvOS** | **`66 × 66 pt`** | **`56 × 56 pt`** | Siri Remote / focus engine (~8+ ft viewing distance) |
| **visionOS** | **`60 × 60 pt`** | **`28 × 28 pt`** | Eye gaze + indirect tap (note: standard visual button sizes can be 44 pt if hit target & center-to-center spacing reach 60 pt) |
| **watchOS** | **`44 × 44 pt`** | **`28 × 28 pt`** | Fingertip touch on wrist (~1 ft distance); prefer full-width buttons |

### 5.2 Control Spacing & Padding Rules
- **General Cross-Platform Spacing (`accessibility > Mobility`):**
  - **Elements with a visible bezel:** Add **~12 pt** of padding around elements.
  - **Elements without a bezel (borderless):** Add **~24 pt** of padding around the element's visible edges.
- **macOS Image Buttons (`buttons > macOS`):**
  - Include **~10 px** of padding between the edges of the image and the clickable button edges.
- **visionOS Eye-Tracking Spacing (`spatial-layout`, `eyes`, `buttons > visionOS`, `layout > visionOS`):**
  - Place interactive controls so their **centers are at least 60 pt apart** (leaving **≥ 16 pt** of open space/margin around the bounds of regular 44 pt buttons).
  - If buttons themselves measure **60 pt or larger**, add at least **4 pt of padding** around them so the system hover effect does not overlap adjacent elements.
  - **Never overlap** interactive controls or views.
  - **Avoid** placing `mini` (28 pt) or `small` (32 pt) buttons in a vertical stack or horizontal row in visionOS.
  - Prefer **circular or capsule** shapes (rounded corners prevent eyes from being drawn away from center; use rounded-rectangle in vertical stacks of text buttons and capsule in horizontal rows or standalone buttons).
- **visionOS Standard Button Sizes Matrix (Verbatim from `buttons > visionOS`):**

| Button Shape | Mini (`28 pt`) | Small (`32 pt`) | Regular (`44 pt`) | Large (`52 pt`) | Extra Large (`64 pt`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Circular** | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Capsule (text only)** | — | ✓ | ✓ | ✓ | — |
| **Capsule (text and icon)** | — | — | ✓ | ✓ | — |
| **Rounded rectangle** | — | ✓ | ✓ | ✓ | — |

- **watchOS Horizontal Button Density (`layout > watchOS`, `buttons > watchOS`):**
  - Display **no more than 3 glyph buttons** or **no more than 2 text buttons** side by side in a row.
  - Two side-by-side short-text buttons work well only on **non-scrolling screens**; otherwise prefer full-width capsule buttons.
  - Use **identical button heights** for side-by-side pairs and vertical stacks of 1- and 2-line text buttons.

### 5.3 Minimum Legible Text Sizes Reference (`accessibility` & `designing-for-games`)
*(Included here because typography drives minimum row heights, control sizing, and Dynamic Type reflow.)*

| Platform | Default Text Size | Minimum Text Size |
| :--- | :--- | :--- |
| **iOS, iPadOS** | `17 pt` | `11 pt` |
| **macOS** | `13 pt` | `10 pt` |
| **tvOS** | `29 pt` | `23 pt` |
| **visionOS** | `17 pt` | `12 pt` |
| **watchOS** | `16 pt` | `12 pt` |

---

## 6. Concentric Geometry, Corner Radius Math & Liquid Glass Spacing

*Sources: Live HIG `toolbars`, `materials` + `[Apple WWDC25 / SDK Spec]` (`ConcentricRectangle`, `containerShape(_:)`, `GlassEffectContainer`, `safeAreaPadding`).*

### 6.1 HIG Concentricity Rule (`toolbars`)
- **Prefer standard components inside bars and containers:** Standard buttons, text fields, headers, and footers automatically adopt corner radii **concentric** with their parent bar or container corners.
- **Custom components must match concentricity:** Any custom element nested inside a rounded bar, card, sheet, or window must compute a corner radius concentric with its enclosing container.

### 6.2 Concentric Corner Radius Math `[Apple WWDC25 / SDK Spec]`
Two nested rounded shapes are **concentric** when their corner arcs share the exact same geometric center point, maintaining uniform visual wall thickness around the curve:

$$R_{\text{inner}} = \max\!\left(R_{\text{minimum}},\; R_{\text{container}} - d_{\text{inset/padding}}\right)$$

Where:
- $R_{\text{container}}$ = Corner radius of the nearest ancestor container shape (defaults to the hardware display bezel radius at the root level, or the sheet/popover/window corner radius, or an explicit `.containerShape(_:)`).
- $d_{\text{inset/padding}}$ = Distance (padding/inset) from the container's edge to the inner view's edge.
- **Zero-radius / minimum fallback:** If $d_{\text{inset}} \ge R_{\text{container}}$, the mathematical concentric radius collapses to `0` (sharp corner). Use `.concentric(minimum:)` to enforce a floor radius (e.g., `12 pt`).

#### SwiftUI Concentricity & Liquid Glass Layout APIs `[Apple WWDC25 / SDK Spec]`
- **`ConcentricRectangle()`** — Shape that automatically computes corner radii concentric with its ancestor container shape.
- **`.clipShape(.rect(corners: .concentric))`** / **`.clipShape(.rect(corners: .concentric(minimum: 12)))`** — Applies concentric clipping with an optional minimum fallback radius.
- **`.containerShape(_:)`** — Explicitly establishes the parent container boundary for descendant concentric shapes (e.g., `.containerShape(.rect(cornerRadius: 32))`).
- **`GlassEffectContainer(spacing:)`** — Groups multiple `.glassEffect(_:in:)` controls so they share a unified rendering pass and **fluidly blend/morph** when within the configured `spacing` threshold.
- **`.safeAreaPadding(_:_:)`** — Injects additional padding directly into the view's safe area insets so scroll views and descendant views inset cleanly from system/hardware boundaries while still bleeding backgrounds edge-to-edge.

---

## 7. Platform-Specific Layout & Grid Specifications

*Source: Live HIG `layout` (including all 8 `tabNavigator` tvOS grid tables).*

### 7.1 tvOS Grid Layouts (Verbatim — All 8 Live HIG Tables)
- **Screen safe area:** `60 pt` top/bottom; `80 pt` left/right.
- **Focus expansion padding:** Because focused elements enlarge in tvOS (`UICollectionViewFlowLayout` + Focus APIs), maintain generous spacing between unfocused rows and columns so focused items never overlap neighboring items or titles.
- **Titled rows:** Add extra vertical space both between the bottom of the previous unfocused row and the title's center, and between the bottom of the title and the top of the row's unfocused items.
- **Symmetrical edge peeks:** Keep partially visible offscreen content the **exact same width on both left and right edges** of the screen to focus attention on fully visible items.
- **Consistent rhythm:** Never vary spacing inconsistently within a grid.

| Grid Layout | Unfocused Content Width | Horizontal Spacing | Minimum Vertical Spacing |
| :--- | :---: | :---: | :---: |
| **Two-column grid** | `860 pt` | `40 pt` | `100 pt` |
| **Three-column grid** | `560 pt` | `40 pt` | `100 pt` |
| **Four-column grid** | `410 pt` | `40 pt` | `100 pt` |
| **Five-column grid** | `320 pt` | `40 pt` | `100 pt` |
| **Six-column grid** | `260 pt` | `40 pt` | `100 pt` |
| **Seven-column grid** | `217 pt` | `40 pt` | `100 pt` |
| **Eight-column grid** | `184 pt` | `40 pt` | `100 pt` |
| **Nine-column grid** | `160 pt` | `40 pt` | `100 pt` |

*(Mathematical verification on `1920 pt` width with `80 pt` side margins = `1760 pt` inner safe width: e.g., $2 \times 860 + 1 \times 40 = 1760$; $3 \times 560 + 2 \times 40 = 1760$; $4 \times 410 + 3 \times 40 = 1760$; $5 \times 320 + 4 \times 40 = 1760$; $6 \times 260 + 5 \times 40 = 1760$; $7 \times 217 + 6 \times 40 = 1759$; $8 \times 184 + 7 \times 40 = 1752$; $9 \times 160 + 8 \times 40 = 1760$.)*

### 7.2 macOS Layout Specifics (`layout`, `designing-for-macos`)
- Never place controls or critical information at the **bottom edge** of a window (users routinely move windows partially below the bottom of the display).
- Never render content behind the **top-center camera housing** (`NSPrefersDisplaySafeAreaCompatibilityMode`).
- Leverage large displays to flatten navigation depth and reduce modality while maintaining comfortable information density.
- On Macs with touch displays (Oct 2026 HIG update), use larger tap targets and controls that expand on touch without degrading pointer-optimized control size and density.

### 7.3 watchOS Layout Specifics (`layout`, `designing-for-watchos`, `lists-and-tables`)
- Max **3 glyph buttons** or **2 short-text buttons** horizontally; prefer full-width buttons.
- Support **autorotation** (`WKExtension.isAutorotating`) for views meant to be shown to others (images, QR codes) when the wearer flips their wrist away.
- Prefer glanceable, single-screen interactions and vertical Digital Crown navigation; constrain detail view length if supporting vertical page-based navigation.

### 7.4 visionOS Window Layout Specifics (`layout > visionOS`)
- **Support resizing** for windows and volumes; at very large window sizes, keep content **horizontally centered**.
- **Set min & max sizes** for windows, volumes, and attached ornaments (e.g., Safari caps its custom nav-bar ornament max width even when the browser window widens) — never use min/max to disable resizing entirely.
- **Use inline 3D content sparingly** in 2D windows and **inset it** from edges so it doesn't collide with controls or protrude unpredictably outside the window frame. Use a volume or immersive space for primarily-3D models.
- **Place supplemental content in an adjacent window** (`defaultWindowPlacement(_:)`) — **not** in an ornament (reserve ornaments for interactive controls like toolbars and playback bars).
- Keep controls well-spaced (centers ≥ `60 pt` apart).

---

## 8. Spatial Layout (visionOS)

*Source: Live HIG `spatial-layout` (Updated Mar 29, 2024), `eyes`, `windows > visionOS`, `designing-for-visionos`.*

### 8.1 Field of View (FOV) & Viewing Angles
- **Field of view:** The space visible without moving the head; varies per wearer based on Light Seal fit and peripheral acuity.
  - **System constraint (Important):** visionOS **does not expose** an individual wearer's FOV dimensions to apps.
  - **Reference FOV zones (HIG diagram):** Concentric `30°`, `60°`, and `90°` FOV overlays centered on the window.
- **Center important content within FOV:** visionOS automatically launches apps centered in front of the wearer — whether **sitting upright** (vertical plane facing wearer) or **reclining/angled** (raised in the air and tilted toward the wearer's gaze axis). Avoid distracting motion or bright high-contrast visuals in peripheral vision.
- **Never anchor content to the wearer's head:** Head-locked content causes confinement, claustrophobia, reduced passthrough stability, and breaks assistive features like Pointer Control (`accessibility > visionOS`). Anchor content in world/room space instead.
- **Comfortable viewing distance (`eyes`):** Place reading or sustained-engagement content at least **1 meter away** (default windows launch at **~2 meters**). Only place objects closer for brief inspection.
- **Prefer horizontal layouts over tall vertical layouts** (`accessibility > visionOS`) to prevent neck strain; avoid forcing rapid gaze shifts across distant regions or multiple depth planes.

### 8.2 Depth Hierarchy
- System automatically renders distance, occlusion, color temperature, specular reflections, and shadows. SwiftUI views in 2D windows receive subtle automatic depth cues.
- **Provide accurate depth cues:** Missing or conflicting depth cues cause visual discomfort.
- **Communicate hierarchy via Z-axis shifts:** E.g., when a sheet opens over a window, the parent window **recedes along the z-axis** while the sheet moves forward.
- **Avoid adding depth to text:** Floating text above its background impairs readability and causes eye fatigue.
- **Use depth sparingly and purposefully:** Great for separating large structural elements (tab bars, toolbars, ornaments from windows); avoid adding depth to small details (like lifting a button glyph off its background). Minimize distinct depth layers because eyes must refocus for each plane.
- **Spatial photos (`images`):** Display spatial photos/scenes in standalone views (window/sheet), not inline; if inline is unavoidable, add generous spacing. Use **feathered glass background effect** (`GlassBackgroundEffect`) for text over spatial photos.

### 8.3 Scale & Angular Points
- **Angular points:** Unlike 2D screens (pixels per point), visionOS defines a **point as an angular measurement**, maintaining constant apparent angular size at any distance under dynamic scaling.
- **Dynamic scale (default for windows):** Window physically grows as it moves farther away and shrinks as it moves closer so legibility and interactivity stay constant.
- **Fixed scale (default for volumes):** Object keeps constant physical world dimensions (shrinks visually with distance like a real-world object). Reserve fixed scale for non-interactive real-world-size objects (e.g., life-size retail products); prefer **dynamic scale** for interactive content and most volumes.

### 8.4 Ergonomics, Input & Space Placement
- **Avoid opening too many windows:** Too many windows obscure passthrough, feel constricting, and make relocating an app tedious.
- **Prioritize indirect gestures:** Users can look at any object at any distance and pinch with hands resting comfortably in their lap. Direct touch requires raising hands into FOV and causes arm fatigue, especially at or above eye level — reserve direct gestures for nearby objects inspected briefly.
- **Digital Crown recentering:** Users press the Digital Crown to recenter windows; apps need zero custom code for this.
- **Stationary usability:** Let users operate your app with minimal or no physical walking unless essential.
- **Floor alignment:** Anchor large floor-standing immersive experiences to a **flat horizontal plane** aligned with the real floor.
- **Interactive spacing:** Centers **≥ 60 pt apart**, **≥ 16 pt** margin between regular buttons, **≥ 4 pt** padding around buttons ≥ 60 pt, **zero overlap**.

---

## 9. Windows & Volumes (iPadOS, macOS, visionOS)

*Source: Live HIG `windows` (Updated Jun 9, 2025), `panels`.*

*Supported in iPadOS, macOS, visionOS. Not supported in iOS, tvOS, or watchOS.*

### 9.1 Window Taxonomy & Universal Best Practices
- **Primary window:** Presents main app navigation, primary content, and associated actions.
- **Auxiliary window:** Dedicated to a single task/area (e.g., Mail Compose); does not provide navigation to other app areas; typically includes a close button.
- **Best practices:**
  1. Adapt fluidly to arbitrary window sizes for multitasking and multi-window workflows.
  2. Open new windows selectively (when multitasking or context preservation genuinely benefits); avoid spawning excessive windows by default.
  3. Offer optional "Open in New Window" via **context menus** or **File menu** (`OpenWindowAction`).
  4. **Never build custom window chrome/frames/controls** — system frames ensure consistent recognition and behavior.
  5. Always say **"window"** in user-facing UI/docs — never expose developer terms like *"scene"*.

### 9.2 iPadOS Windows
Two user-selected modes in *Settings > Multitasking & Gestures*:
1. **Full screen:** App fills the display with no visible window border; switch via App Switcher.
2. **Windowed:** Freeform resizable, repositionable, overlapping windows sitting over Home Screen + Dock; system remembers window size and placement even after app close.

- **Avoid toolbar overlap with window controls:** Windowed apps display system window controls at the **leading edge of the toolbar**. Shift leading-edge app toolbar buttons **inward** whenever window controls appear.
- **Gesture-based window creation:** Support gestures (e.g., pinch-out to expand an item into a new window) via `collectionView(_:sceneActivationConfigurationForItemAt:point:)` or `UIWindowScene.ActivationInteraction`.
- **Single-file preview tip:** Use `QLPreviewSceneActivationConfiguration` to preview a single file in a separate window without managing custom window scenes (requires multi-window support enabled).

### 9.3 macOS Windows & Panels
- **Anatomy:** **Frame** (top area holding window controls + toolbar; rare optional **bottom bar** below body) + **Body** area. Drag frame to move; drag edges to resize.
- **Three Window States:**
  1. **Main:** Frontmost window of an app (max 1 per app).
  2. **Key (Active):** Accepts keyboard/user input (max 1 onscreen system-wide). Shows **colored** close/minimize/zoom controls and active vibrancy. Clicking an app's Dock icon brings all its windows forward, making only the most recently accessed window key. (Floating panels like Colors/Fonts become key only when clicking their title bar or a text field.)
  3. **Inactive:** Background window; uses **gray** title bar buttons and **no vibrancy**, making it appear visually subdued and recessed.
- **Custom windows:** Must replicate system Main/Key/Inactive visual state transitions if not using standard system components.
- **Bottom bars (Status bars):** Avoid placing critical info or actions here (bottom edge is often pushed off-screen). Limit to brief contextual status (e.g., Finder item count, selection count, free disk space). For richer details, use an **inspector** on the trailing side of a split view.
- **Floating Panels & HUDs (`panels`):**
  - macOS panels (`NSPanel`) float above open windows for selection-reactive controls or inspectors (unlike an *Info* window, which stays fixed to one item and uses a regular window).
  - Show all open panels when app activates; hide all when app deactivates; omit from Window menu documents list; omit minimize button; prefer sliders/steppers over typing.
  - **HUD panels (`hudWindow`):** Dark translucent style — use *only* in media apps (photos/movies/slides), when standard panels would obscure essential content, and when standard controls aren't needed (except disclosure triangles). Keep HUDs small, low-color, and style-consistent across full-screen/windowed transitions.

### 9.4 visionOS Windows & Volumes
Three window styles:
1. **Default Window (`DefaultWindowStyle`):** Upright 2D plane with unmodifiable adaptive **glass** background, close button, window bar, resize controls, optional Share button, tab bar, toolbar, and ornaments. Uses **dynamic scaling** by default.
   - **Default initial dimensions:** **`1280 × 720 pt`**, placed **~2 meters** in front of the viewer (**~3 meters** apparent width).
   - **Right-size initial shape to content:** Minimize empty space so windows don't waste passthrough (e.g., wide for Keynote slides, tall for Safari web pages / tower-building games).
   - **Retain glass material:** Removing glass hurts legibility and cohesion; opaque backgrounds feel heavy and constricting.
   - **Set minimum & maximum window sizes** (`Positioning and sizing windows`) to prevent overlap when shrunk and unwieldiness when enlarged.
   - **Minimize inline 3D depth:** System clips 3D content extending too far out of a 2D window plane; use a volume for deep 3D.
2. **Plain Window (`PlainWindowStyle`):** Upright plane without the default glass background.
3. **Volume (`VolumetricWindowStyle`):** Bounded 3D container without a visible frame, viewable from any angle. Close button and window bar **rotate to face the viewer** as they walk around it.
   - **Scaling:** Defaults to **fixed scale** (best for life-size real-world objects), but HIG recommends **dynamic scaling** in general for legibility and interactivity at varying distances.
   - **2D content in volumes:** Pin 2D labels/UI to 3D areas using **attachments** so perspective shifts stay coherent.
   - **Baseplate glow (visionOS 2+):** System shows a subtle glow around the volume's horizontal floor (*baseplate*) when looked at so edges and resize handles stay discoverable. Suppress if content is full-bleed or uses a custom baseplate.
   - **Volume ornaments (visionOS 2+):** Volumes can attach ornaments (`ornament(visibility:attachmentAnchor:contentAlignment:ornament:)`, e.g., `topBack`, `bottomFront`) that stay viewer-relative as the person moves around. Never place an ornament on the same edge as a toolbar or tab bar; prefer **at most one** additional ornament.
   - **Baseplate alignment:** *Parallel to floor* (best for passive/low-interaction objects) vs. *Tilted toward viewer's gaze* (best for interactive volumes, including when reclining).

---

## 10. Split Views, Sidebars & Inspectors

*Source: Live HIG `split-views` (Updated Jun 9, 2025), `sidebars` (Updated Jun 8, 2026), `windows`, `panels`.*

### 10.1 Split View Architecture & Universal Rules (`split-views`)
- Displays multiple adjacent panes (typically **2-column**: Primary → Secondary, or **3-column**: Primary sidebar → Secondary content list → Tertiary detail view, plus optional trailing **inspector** pane as in Keynote or WWDC25 `UISplitViewController` inspector column support).
- **Persistently highlight selection** in every pane leading to the detail view to keep users oriented.
- **Support drag and drop** between panes for moving items across hierarchy levels.

### 10.2 Platform Considerations for Split Views

| Platform | Column / Pane Configurations & Behavior | Specific HIG Rules & APIs |
| :--- | :--- | :--- |
| **iOS** | Single-pane collapse in compact; multi-pane only in regular width | **Prefer split views only in regular width, never compact** (e.g., avoid multi-pane on portrait iPhone where content wraps/truncates). On iPhone Duo, expands on inner display and adapts column widths/margins to the folding reserved region automatically. |
| **iPadOS** | **2 vertical panes** (e.g., Mail) or **3 vertical panes** (e.g., Keynote) + optional inspector | Design for **narrow, compact, and intermediate window widths** as windows resize fluidly (`NavigationSplitView`, `UISplitViewController` with interactive column resizing & inspector columns). |
| **macOS** | **Vertical**, **Horizontal**, or **Multiple (combined)** panes with draggable dividers (`VSplitView`, `HSplitView`, `NSSplitViewController`) | • **Prefer thin divider (`1 pt` wide)** (`NSSplitView.DividerStyle`); use thicker dividers only when strong table row lines on both sides obscure a 1 pt divider.<br>• Set **min & max pane sizes** so dividers never disappear.<br>• Allow **hiding panes** (e.g., navigator/notes when editing) and provide **multiple reveal paths** (toolbar button + menu command + keyboard shortcut). |
| **tvOS** | 2-pane filter layout (Primary categories → Secondary results) | • Default ratio: **1/3 primary, 2/3 secondary**; **1/2–1/2** also supported.<br>• Display a **single overall title** above the split view (never per-pane titles).<br>• Title alignment: **centered in window** when secondary pane is a collection; **above primary pane** when secondary pane is a single main view. |
| **visionOS** | Multi-pane inside single window | **Prefer a split view over opening a new window** for supplementary info (preserves spatial context). Use a **sheet** for brief tasks/inputs before returning to main work. |
| **watchOS** | Full-screen list OR full-screen detail view (never side-by-side) | • **Auto-open the most relevant detail view** on launch (by time, location, or recent activity).<br>• Place multiple detail pages in a **vertical `TabView`** navigable via Digital Crown with the system page indicator beside the Crown. |

### 10.3 Sidebars & Inspectors (`sidebars`, `windows`, `panels`)
- **Sidebar hierarchy limit:** Maximum **2 levels of hierarchy** inside a sidebar (use disclosure controls to collapse groups). For deeper hierarchies, add a middle content-list column in a 3-column split view.
- **Adaptable Tab Bar ↔ Sidebar (iOS/iPadOS):** Prefer `TabViewStyle.sidebarAdaptable` so users can toggle between tab bar and sidebar and the control adapts automatically on rotation/resizing. Consider starting with a tab bar first for maximum content space; use sidebar when exposing more destinations.
- **Liquid Glass bleed under sidebars:** Always extend rich content horizontally or via `backgroundExtensionEffect()` beneath floating Liquid Glass sidebars.
- **Sidebar hiding:** Support native show/hide (iPadOS edge swipe; macOS toolbar button + View menu Show/Hide Sidebar + automatic collapse on window shrink). Don't hide by default (hurts discoverability). In visionOS, windows expand to accommodate sidebars so hiding is rarely needed; a sidebar may live *inside* a tab (ensure sidebar selection doesn't switch active tabs).
- **macOS sidebar row sizing:** Adapts to Small / Medium / Large system sidebar icon sizes (General settings); never place critical controls at the bottom of a macOS sidebar.
- **Sidebar icon colors (Jun 2026 update):** Follow app/system accent color by default; reserve fixed colors sparingly for high-value semantic highlights (e.g., yellow VIP star in Mail).
- **Inspectors:** Present rich selection-reactive metadata on the **trailing pane of a split view** (preferred over cramped macOS bottom bars) or in a floating macOS panel.

---

## 11. Scroll Views, Scroll Edge Effects & Look to Scroll

*Source: Live HIG `scroll-views` (Updated Jun 8, 2026).*

### 11.1 Core Scroll View Rules
- Scroll views themselves have no visible chrome; translucent **scroll indicators** appear during scrolling to show position (beginning, middle, end) and content length.
- **Support system gestures, keyboard shortcuts, and elastic (rubber-banding) indicator behavior** in any custom scrolling implementation.
- **Signal scrollability visually:** Because indicators auto-hide, **let partial content peek at the edge** of the viewport to indicate more content exists.
- **Never nest same-orientation scroll views** (unpredictable control). **Orthogonal nesting is allowed** (horizontal scroll view inside a vertical scroll view, or vice versa).
- **Page-by-page scrolling (`PagingScrollTargetBehavior`):** Page size typically equals view width/height; optionally subtract a small **unit of overlap** (a line of text, row of glyphs, or edge of an image) to preserve context across pages.
- **Automatic scrolling (4 valid triggers — scroll *only as much as necessary*):**
  1. App selects content or places insertion point off-screen (e.g., Find result).
  2. User begins typing while insertion point is scrolled out of view.
  3. Pointer drags past the view edge during a selection.
  4. User acts on an existing selection after scrolling away from it.
- **Zooming:** Always set sensible minimum and maximum zoom scale limits.

### 11.2 Scroll Edge Effects (iOS, iPadOS, macOS — Updated Jun 8, 2026)
A **scroll edge effect** visually separates floating interface chrome (like toolbars) from scrolling content behind them without acting as a solid or darkening overlay (`ScrollEdgeEffectStyle`, `UIScrollEdgeEffect.Style`, `NSScrollEdgeEffectStyle`):

| Style | Visual Appearance & Behavior | When to Use |
| :--- | :--- | :--- |
| **`automatic`** *(Preferred default)* | Provides more opaque visual separation automatically where needed | **Default choice** — ideal for dense top toolbars, text outside Liquid Glass controls, and pinned table headers. |
| **`hard`** | More opaque blur with a crisp, defined bottom edge | Custom bars or layouts requiring strict boundary clarity. |
| **`soft`** | Variable blur fading smoothly toward the bottom of the bar | Visual lightness over imagery — **must test thoroughly** to verify control legibility across all scroll backgrounds. |

- **Strict usage rules:**
  1. **Only** apply when a scroll view passes behind floating interface elements — never as decoration.
  2. **One scroll edge effect per view.** In iPad/Mac split views, each pane may have its own effect, and **their heights must stay aligned** across panes.

### 11.3 Platform-Specific Scroll View Behaviors
- **iOS & iPadOS:** In page-by-page mode, consider showing a **page control**; if shown, **hide the scroll indicator on that same axis** to avoid redundant controls.
- **macOS:** Indicators are called **scroll bars**. Small or mini scroll bars may be used in tight panels coexisting with other windows, provided **all controls in the panel share the same size**.
- **tvOS:** No scroll views with visible scroll indicators — system auto-scrolls automatically to keep focused elements onscreen.
- **visionOS:**
  - **Fixed-size indicator:** Always centered vertically on the **trailing edge** (vertical scroll) or centered horizontally on the **bottom edge** (horizontal scroll). Slightly thicker than iOS — widen tight margins if needed to prevent overlap.
  - **Jog bar acceleration:** Looking at the scroll indicator and dragging turns it into a **jog bar with tick marks** that controls scroll *velocity/acceleration* rather than absolute position.
  - **Look to Scroll (`ScrollInputKind.look`, Added Mar 24, 2026):** Hands-free eye-driven scrolling triggered by looking near scroll boundaries (top/bottom for vertical, sides for horizontal), working alongside gestures. Opt-in per scroll view:
    1. Enable for **reading and browsing** views.
    2. **Do not enable** for secondary/dense UI-control views requiring quick, precise scrolling (e.g., Notes enables it in the note body, not the notes list).
    3. Keep support **consistent across all similar views** in your app.
    4. Make Look to Scroll views **full window width or height** where possible (or give inset views unmistakable boundaries).
    5. **Remove custom scroll-position effects/animations** (e.g., parallax) before enabling Look to Scroll, as they cause erratic behavior.
- **watchOS:**
  - **Prefer vertical scrolling** driven by the Digital Crown.
  - Use **vertical `TabView`** for paged full-screen scrolling (system shows a page indicator beside the Crown that expands into a scroll indicator on tall pages).
  - Prefer limiting each page to **a single screen height**; use variable-height pages sparingly and place them **after** fixed-height pages.

---

## 12. Going Full Screen

*Source: Live HIG `going-full-screen` (Updated Jun 9, 2025).*

*Supported in iOS, iPadOS, and macOS. Not supported in tvOS or watchOS (apps already fill the screen by default) or visionOS (users expand windows or dial the Digital Crown for immersive spaces).*

### 12.1 Universal Rules
1. **Offer full screen where immersion matters:** Games, video/photo slideshows, and focused in-depth tasks.
2. **Subtle layout adjustment only — never programmatically resize the window:** Keep essential content prominent and proportions consistent without jarring transitions.
3. **Keep essential task controls accessible** inside full screen (persistently visible or trivially revealable, e.g., media playback controls).
4. **Preserve Dock access (iPadOS & macOS) — except in games:** Non-game apps must let users reveal the Dock. Full-screen games may defer the bottom-edge swipe in iPadOS (`preferredScreenEdgesDeferringSystemGestures`) or hide the Dock in macOS (`NSApplication.PresentationOptions.hideDock`).
5. **Pause on switch-away, resume seamlessly** (games, slideshows).
6. **Always let users control entry and exit:** Never auto-exit full screen when a video/game ends or when switching apps.
7. **Temporarily hide toolbars & navigation chrome** for reading/photo focus only if restorable via familiar gestures (tap, swipe down, cursor to top of screen).

### 12.2 Platform Considerations
- **iOS & iPadOS:** The Home Screen indicator auto-hides shortly after entering an app/game and reappears on bottom interaction for a 1-swipe exit. Retain this default unless accidental exits occur; if needed, defer system gestures (`preferredScreenEdgesDeferringSystemGestures`) to require **two swipes** to exit.
- **macOS:**
  - Use system full-screen support (`NSWindow.toggleFullScreen(_:)`) so hardware features like the **top-center camera housing** are automatically accommodated.
  - **Games must never change the user's display mode** upon entering full screen.
  - Support standard entry points: green window **Enter Full Screen** button, **View menu** item, and **`Control-Command-F`** shortcut (never create custom window-mode menus; games may offer a full-screen toggle).

---

## 13. Multitasking & Multi-Window Workflows

*Source: Live HIG `multitasking` (Updated Jun 9, 2025), `windows`, `designing-for-iphone-duo`.*

*Supported on iOS, iPadOS, macOS, tvOS, visionOS. Not supported in watchOS.*

### 13.1 Core Multitasking Rules
- Every app (except rare games and visionOS Full Space experiences) must support multitasking and save/restore user context at any time.
- **Pause active-attention tasks** (games, media playback) when switched away; resume cleanly on return.
- **Audio interruption etiquette:**
  - *Primary interruptions* (phone calls, Siri music, podcasts, audiobooks): **Pause audio indefinitely**.
  - *Short/transient interruptions* (GPS turn-by-turn): **Duck (lower volume) or pause temporarily**, then restore volume/playback afterward.
- **Finish user-initiated background work** (asset downloads, video processing) before suspending.
- **Notify sparingly:** Send completion notifications only for important/time-sensitive background tasks, never routine ones.

### 13.2 Platform Multitasking Architecture
- **iOS:** App Switcher + **Picture in Picture (PiP)** for video and FaceTime calls over other apps. *(On iPhone Duo inner display, Split View multitasking is also supported, placing each app's vertical controls on its outer display edge.)*
- **iPadOS (Updated Jun 9, 2025 — Windowed Multitasking Era):**
  - Users choose **Full screen** (App Switcher grid) or **Windowed** mode (freely resizable, overlapping windows with macOS-like window controls for tiling, full screen, minimize, and close).
  - **Active window visual cues:** Colored window controls + drop shadow cast over windows behind it.
  - Single apps can host **multiple open windows** simultaneously.
  - **PiP** works above both full-screen and windowed apps.
  - **Important system boundary:** Apps **cannot control** multitasking configurations and **do not receive explicit notification** of which multitasking mode (full screen, windowed, tiling, Slide Over/Stage Manager) the user selected — layouts must respond purely to **window geometry and size classes**.
- **macOS:** Multi-window multitasking by default; macOS renders layered desktop drop shadows and Main/Key/Inactive window states.
- **tvOS:** Picture in Picture (where supported) alongside browsing/playing.
- **visionOS (Shared Space):**
  - Multiple app windows and volumes coexist in Shared Space, but **only one window is active at a time**.
  - Looking away from a window makes it **more translucent**, **recede along the z-axis**, and receive a **system feathered mask** around its edges — **never customize window edges** or interfere with this feedback.
  - Closing a window moves the app to background without quitting (exception: closing the **Now Playing** app's window pauses audio; resumable in Control Center).
  - **Keep video playing when looked away from** (just like macOS).
  - Expect non-Now-Playing app audio to **duck** when the user looks at another app.

---

## 14. Authoritative Developer API & WWDC Video Index

### SwiftUI, UIKit & AppKit Layout APIs Referenced by Live HIG
- **Adaptability & Size Classes:** `UserInterfaceSizeClass`, `UITraitChangeObservable`, `Layout` protocol, `Grid`, `ArrangementView` / `UIArrangementViewController` (iPhone Duo)
- **Safe Areas, Guides & Reserved Regions:** `SafeAreaRegions`, `safeAreaInsets`, `safeAreaPadding(_:_:)`, `UILayoutGuide`, `NSLayoutGuide`, `layoutMarginsGuide`, `readableContentGuide`, `ReservedRegion` / `UIView.ReservedRegion` (iPhone Duo), `NSPrefersDisplaySafeAreaCompatibilityMode` (macOS notch)
- **Liquid Glass, Concentricity & Bleed:** `ConcentricRectangle`, `.clipShape(.rect(corners: .concentric))`, `.containerShape(_:)`, `glassEffect(_:in:)`, `GlassEffectContainer`, `Glass.regular` / `Glass.clear`, `backgroundExtensionEffect()`, `UIBackgroundExtensionView`, `GlassBackgroundEffect` (visionOS)
- **Windows & Full Screen:** `WindowGroup`, `OpenWindowAction`, `UIWindow`, `NSWindow`, `NSPanel`, `hudWindow`, `DefaultWindowStyle`, `PlainWindowStyle`, `VolumetricWindowStyle`, `defaultWindowPlacement(_:)`, `ornament(visibility:attachmentAnchor:contentAlignment:ornament:)`, `UIWindowScene.ActivationInteraction`, `QLPreviewSceneActivationConfiguration`, `fullScreenCover(item:onDismiss:content:)`, `preferredScreenEdgesDeferringSystemGestures`, `NSApplication.PresentationOptions.hideDock`, `NSWindow.toggleFullScreen(_:)`
- **Split Views & Sidebars:** `NavigationSplitView`, `UISplitViewController`, `NSSplitViewController`, `VSplitView`, `HSplitView`, `NSSplitView.DividerStyle`, `TabViewStyle.sidebarAdaptable`, `ListStyle.sidebar`, `UICollectionLayoutListConfiguration.Appearance.sidebar`, `GroupBox`, `NSBox`
- **Scroll Views & Edge Effects:** `ScrollView`, `UIScrollView`, `NSScrollView`, `PagingScrollTargetBehavior`, `ScrollEdgeEffectStyle` (`automatic`, `hard`, `soft`), `UIScrollEdgeEffect.Style`, `NSScrollEdgeEffectStyle`, `ScrollInputKind.look` (visionOS Look to Scroll), `WKPageOrientation`, `WKExtension.isAutorotating`
- **tvOS Grids:** `UICollectionViewFlowLayout`, `FocusState`

### Official WWDC & Tech Talk Sessions Linked Directly in HIG Pages
- **WWDC25 356:** *Get to know the new design system* (`layout`, `materials`, `toolbars`)
- **WWDC25 219:** *Meet Liquid Glass* (`materials`, `designing-for-ios/ipados/macos`)
- **WWDC25 208:** *Elevate the design of your iPad app* (`windows`, `multitasking`, `going-full-screen`, `sidebars`)
- **WWDC25 282:** *Make your UIKit app more flexible* (`split-views`, `multitasking`)
- **WWDC25 273:** *Meet SwiftUI spatial layout* (`spatial-layout`)
- **WWDC25 303:** *Design hover interactions for visionOS* (`eyes` — covers Look to Scroll & hover effects)
- **WWDC25 310:** *Build an AppKit app with the new design* (`designing-for-macos`)
- **WWDC25 334:** *What's new in watchOS 26* (`designing-for-watchos`)
- **WWDC22 10056:** *Compose custom layouts with SwiftUI* (`layout`)
- **WWDC23 10072 / 10076 / 10073 / 10078:** *Principles of spatial design* / *Design for spatial user interfaces* / *Design for spatial input* / *Design considerations for vision and motion* (`spatial-layout`, `eyes`)
- **Tech Talks 111466 / 111462 / 111463 (2026):** *Design for iPhone Duo* / *Raise the bar with iPhone Duo* / *Strike a pose with adaptive layouts on iPhone Duo* (`designing-for-iphone-duo`)
