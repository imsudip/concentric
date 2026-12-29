# Apple Human Interface Guidelines — Exhaustive Technical Reference
## Domain 06: Navigation, Chrome, Menus, Toolbars & Action Controls

> **Source Authority:** Live Apple Developer Human Interface Guidelines DocC JSON API (`developer.apple.com/tutorials/data/design/human-interface-guidelines/<slug>.json`) cross-verified against the December 2026 HIG Markdown mirror (`Apple HIG Markdown mirror/Components/`). Reflects all **Liquid Glass** (2025–2026), **iPadOS Menu Bar** (June 2025), **Toolbar/Navigation Bar unification** (June 2025), **Search as a Tab** (June 2026), and **Sidebar/Menu Icon** (June 2026) updates.

---

## Table of Contents

1. [Cross-Platform Support Matrix & Hard Quantitative Specifications](#1-cross-platform-support-matrix--hard-quantitative-specifications)
2. [Liquid Glass & Spatial Chrome Architecture](#2-liquid-glass--spatial-chrome-architecture)
3. [Component Selection Decision Trees](#3-component-selection-decision-trees)
4. [Tab Bars (`tab-bars`)](#4-tab-bars-tab-bars)
5. [Sidebars (`sidebars`)](#5-sidebars-sidebars)
6. [Toolbars & Navigation Bars (`toolbars`)](#6-toolbars--navigation-bars-toolbars)
7. [Search Fields, Scope Bars & Tokens (`search-fields`)](#7-search-fields-scope-bars--tokens-search-fields)
8. [The Menu Bar (`the-menu-bar`)](#8-the-menu-bar-the-menu-bar)
9. [Menus (`menus`)](#9-menus-menus)
10. [Context Menus (`context-menus`)](#10-context-menus-context-menus)
11. [Edit Menus (`edit-menus`)](#11-edit-menus-edit-menus)
12. [Buttons (`buttons`)](#12-buttons-buttons)
13. [Pop-Up Buttons (`pop-up-buttons`)](#13-pop-up-buttons-pop-up-buttons)
14. [Pull-Down Buttons (`pull-down-buttons`)](#14-pull-down-buttons-pull-down-buttons)
15. [Ornaments (`ornaments`)](#15-ornaments-ornaments)
16. [Status Bars (`status-bars`)](#16-status-bars-status-bars)
17. [Path Controls (`path-controls`)](#17-path-controls-path-controls)
18. [Tab Views (`tab-views`)](#18-tab-views-tab-views)
19. [Page Controls (`page-controls`)](#19-page-controls-page-controls)
20. [Master Anti-Patterns & Visual Do/Don't Index](#20-master-anti-patterns--visual-dodont-index)

---

## 1. Cross-Platform Support Matrix & Hard Quantitative Specifications

### 1.1 Platform Availability Matrix

| # | Component (`slug`) | iOS | iPadOS | macOS | visionOS | watchOS | tvOS | Latest HIG Update |
| :- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| 1 | **Tab bars** (`tab-bars`) | ✅ Bottom Liquid Glass | ✅ Top / Sidebar-adaptable | ✅ (no extra notes) | ✅ Vertical leading ornament | ❌ Not supported | ✅ Top (68 pt) | Jun 8, 2026 |
| 2 | **Sidebars** (`sidebars`) | ✅ Adaptable / SplitView | ✅ Leading Liquid Glass | ✅ Leading Liquid Glass (S/M/L) | ✅ Secondary nav inside tab | ❌ Not supported | ✅ (no extra notes) | Jun 8, 2026 |
| 3 | **Toolbars** (`toolbars`) | ✅ Top (nav bar) & Bottom | ✅ Top (coexists w/ tab bar) | ✅ Window frame top / inline | ✅ Bottom ornament (z-front) | ✅ Top/Bottom corners & scroll | ✅ (no extra notes) | Dec 16, 2025 |
| 4 | **Search fields** (`search-fields`) | ✅ Tab / Bottom / Top / Inline | ✅ Toolbar / Sidebar / Tab | ✅ Toolbar / Sidebar / Tab | ✅ (no extra notes) | ✅ Full-screen text input | ✅ Specialized keyboard screen | Jun 8, 2026 |
| 5 | **The menu bar** (`the-menu-bar`) | ❌ Not supported | ✅ Top hidden-until-revealed | ✅ Top always visible (24 pt) | ❌ Not supported | ❌ Not supported | ❌ Not supported | Jun 9, 2025 |
| 6 | **Menus** (`menus`) | ✅ Small / Med / Large | ✅ Small / Med / Large | ✅ Standard list | ✅ Small / Large + Breakthrough | ✅ (no extra notes) | ✅ (no extra notes) | Jun 8, 2026 |
| 7 | **Context menus** (`context-menus`) | ✅ Long-press + Preview | ✅ Long-press / Secondary click + Preview | ✅ Ctrl-click / Secondary click | ✅ Pinch-and-hold | ❌ Not supported | ✅ (no extra notes) | Dec 5, 2023 |
| 8 | **Edit menus** (`edit-menus`) | ✅ Horizontal bar → chevron to context | ✅ Horizontal (touch) / Vertical context (kbd/ptr) | ✅ Context menu + Edit menu bar | ✅ Horizontal bar / Context menu | ❌ Not supported | ❌ Not supported | Jun 21, 2023 |
| 9 | **Buttons** (`buttons`) | ✅ + Activity indicator | ✅ + Activity indicator | ✅ Push, Flex, Square, Help, Image | ✅ 3 shapes, 5 sizes, 4 states | ✅ Full-width capsule + Glass toolbar | ✅ (no extra notes) | Dec 16, 2025 |
| 10 | **Pop-up buttons** (`pop-up-buttons`) | ✅ | ✅ Preferred in popovers/modals | ✅ `NSPopUpButton` | ✅ | ❌ Not supported | ❌ Not supported | Oct 24, 2023 |
| 11 | **Pull-down buttons** (`pull-down-buttons`) | ✅ + Long-press + More | ✅ + Long-press + More | ✅ `pullsDown` | ✅ (avoid in bottom toolbar) | ❌ Not supported | ❌ Not supported | Sep 14, 2022 |
| 12 | **Ornaments** (`ornaments`) | ❌ Not supported | ❌ Not supported | ❌ Not supported | ✅ Only (any window edge) | ❌ Not supported | ❌ Not supported | Feb 2, 2024 |
| 13 | **Status bars** (`status-bars`) | ✅ Top edge | ✅ Top edge | ❌ Not supported | ❌ Not supported | ❌ Not supported | ❌ Not supported | — |
| 14 | **Path controls** (`path-controls`) | ❌ Not supported | ❌ Not supported | ✅ Only (Standard / Pop up) | ❌ Not supported | ❌ Not supported | ❌ Not supported | — |
| 15 | **Tab views** (`tab-views`) | ❌ (use Segmented control) | ❌ (use Segmented control) | ✅ `NSTabView` | ❌ Not supported | ✅ Via Page controls | ❌ Not supported | Jun 5, 2023 |
| 16 | **Page controls** (`page-controls`) | ✅ Bottom + Scrubbing | ✅ Bottom + Scrubbing + Pointer | ❌ Not supported | ✅ Non-interactive indicator | ✅ Horizontal / Vertical (Crown) | ✅ Full-screen peers only | Jun 21, 2023 |

> **Structural Note:** `navigation-bars` is no longer a standalone HIG page (returns HTTP 404). On **June 9, 2025**, Apple officially merged navigation bar guidance directly into `toolbars` ("In iOS, a navigation-specific toolbar is sometimes called a navigation bar").

---

### 1.2 Master Table of Quantitative Specs & Hard Limits

| Component | Metric / Constraint | Exact Official Value / Limit | Platform |
| :--- | :--- | :--- | :--- |
| **Buttons** | Minimum hit region (general) | **≥ 44 × 44 pt** | iOS, iPadOS, macOS, tvOS, watchOS |
| **Buttons** | Minimum hit region (spatial) | **≥ 60 × 60 pt** | visionOS |
| **Buttons** | Minimum center-to-center spacing | **≥ 60 pt** between button centers | visionOS |
| **Buttons** | Padding for large buttons (≥ 60 pt) | **+4 pt padding** around buttons to prevent hover overlap | visionOS |
| **Buttons** | Standard visionOS sizes | **Mini 28 pt**, **Small 32 pt**, **Regular 44 pt**, **Large 52 pt**, **Extra large 64 pt** | visionOS |
| **Buttons** | Prominent buttons per view | **1–2 maximum** per view | All |
| **Buttons** | macOS Help buttons per window | **≤ 1** per window | macOS |
| **Buttons** | macOS Image button internal padding | **~10 px** between image edges and button edges | macOS |
| **Tab bars** | Customizable default tab count | **≤ 5** default tabs (preserves compact ↔ regular continuity) | iPadOS / iOS |
| **Tab bars** | tvOS tab bar height | **68 pt** (fixed, cannot be changed) | tvOS |
| **Tab bars** | tvOS top offset from screen edge | **46 pt** (fixed, cannot be changed) | tvOS |
| **Sidebars** | Maximum hierarchy depth | **≤ 2 levels** (deeper → use 3-column split view w/ content list) | All |
| **Toolbars** | Window / view title length | **< 15 characters** | All |
| **Toolbars** | Prominent primary actions | **Exactly 1** (trailing edge, `.prominent` style) | All |
| **Toolbars** | Maximum visual control groups | **≤ 3 groups** | All |
| **The menu bar** | Menu bar height (for menu bar extras) | **24 pt** | macOS |
| **The menu bar** | Short app name in `About` / `Hide` / `Quit` | **≤ 16 characters** (no version number) | macOS / iPadOS |
| **The menu bar** | Modifier keys for dynamic menu items | **1 modifier key** only (Control, Option, Shift, or Command) | macOS / iPadOS |
| **Menus** | Small layout top row | **4 items** (symbol/icon only, no label) above list | iOS, iPadOS, visionOS |
| **Menus** | Medium layout top row | **3 items** (symbol/icon above short label) above list | iOS, iPadOS |
| **Menus** | Submenu creation threshold | Consider when same term repeats in **> 2 items** in same group | All |
| **Menus** | Maximum submenu depth | **1 level** | All |
| **Menus** | Maximum submenu item count | **~5 items** (if > ~5, create a new menu) | All |
| **Context menus** | Maximum separator groups | **~3 groups** | All |
| **Context menus** | Maximum submenu depth | **1 level** | All |
| **Context menus** | Maximum height in spatial window | **≤ window height** (must not obscure window controls / Share menu) | visionOS |
| **Pull-down buttons** | Minimum items in menu | **≥ 3 items** (for 1–2 items, use buttons or toggles instead) | All |
| **Ornaments** | Maximum ornament width | **≤ associated window width** (avoid interfering with side tab bar) | visionOS |
| **Tab views** | Maximum tabs | **≤ 6 tabs** (≥ 6 → use pop-up button or alternative) | macOS |
| **Page controls** | Recommended max dots | **≤ ~10 dots** (> 10 → use grid or non-sequential layout) | All |
| **Page controls** | Max distinct indicator images | **≤ 2 different images** (default dot + at most 1 special symbol) | All |
| **Page controls** | Overflow shrinking pattern (example) | 5 center dots at 100%, adjacent dots at ~50%, outer dots at ~25% | iOS, iPadOS |

---

## 2. Liquid Glass & Spatial Chrome Architecture

Apple's 2025–2026 design system establishes a clear architectural separation between the **content layer** and the floating **Liquid Glass control/navigation layer**:

1. **Floating Liquid Glass Controls (iOS, iPadOS, macOS, watchOS):**
   - **Tab bars (iOS):** Float above content at the bottom of the screen on a Liquid Glass capsule/background that lets content beneath peek through. Support scroll-triggered minimization (`TabBarMinimizeBehavior` / `UITabBarController.MinimizeBehavior`) and attached bottom accessories (e.g., MiniPlayer) that collapse inline.
   - **Sidebars (iOS, iPadOS, macOS):** Float above content in the Liquid Glass layer. Visually rich content must extend beneath the sidebar via horizontal scrolling or `backgroundExtensionEffect()` (which mirrors, flips, blurs, and stretches adjacent content to the window edge).
   - **Toolbars (iOS, iPadOS, macOS, watchOS):** Items sit in grouped Liquid Glass containers without custom opaque bar backgrounds. Let the content layer inform toolbar appearance; use `ScrollEdgeEffectStyle` / `UIScrollEdgeEffect` when separation from scrolling content is needed. On watchOS, system toolbar buttons automatically receive the Liquid Glass appearance in top/bottom corners.
   - **Status bars (iOS, iPadOS):** Transparent by default; obscure scrolling content beneath using `ScrollEdgeEffectStyle` / `UIScrollEdgeEffect` (blurred view) so status info stays legible and underlying controls do not look interactive.
2. **Liquid Glass Color & Monochromaticity Rule (Tab bars, Toolbars, Buttons):**
   - **Never apply a similar color to control labels and content-layer backgrounds.**
   - When the content layer is already bright and colorful, prefer the **default monochromatic appearance** for tab bars, toolbars, and button labels, or pick an accent color with high visual differentiation.
   - Reserve tinting for **focal points** (e.g., one `.prominent` primary toolbar action like Done/Submit, or 1–2 prominent buttons per view) and semantic roles (destructive red).
3. **Concentricity Rule (Toolbars):**
   - Standard toolbar buttons, text fields, headers, and footers automatically adopt **concentric corner radii** matching bar/container corners. Custom toolbar components MUST match concentric bar corner radii.
4. **visionOS Spatial Layering & Materials:**
   - **Ornaments (Toolbars, Tab bars, custom):** Float parallel to the window, slightly in front along the **z-axis**, moving with the window and staying fixed while content scrolls. Default background is **glass material**.
   - **Variable blur (visionOS Toolbars):** Anchors the bottom toolbar above scrolling content while keeping the window's glass material uniform and undivided.
   - **Button materials (visionOS):** On top of a glass window → **`thin` material** background; floating in space → **`glass` material** background; inside toolbar/context menu/alert/ornament → borderless is acceptable because the parent container provides contrast.
   - **Breakthrough effects (visionOS Menus):** `presentationBreakthroughEffect(_:)` ensures menus presented from 3D content remain visible when occluded: `.automatic` defaults to **`.subtle`** (preferred); **`.prominent`** disrupts scene depth and may cause discomfort; **`.none`** allows full 3D occlusion (e.g., puzzle games).

---

## 3. Component Selection Decision Trees

### 3.1 Navigation Containers

| Need | Recommended Component | Why / Notes |
| :--- | :--- | :--- |
| Top-level app sections (flat hierarchy, ≤ 5 primary areas) | **Tab bar** (`TabView`) | Preserves per-section navigation stack; compact; always visible except under modals. |
| Complex app hierarchy on iPadOS needing both compact & expanded views | **Sidebar-adaptable Tab bar** (`.sidebarAdaptable`) | Opens as tab bar or sidebar with user toggle; auto-adapts to rotation & window width. |
| Always-sidebar navigation (no tab bar toggle) or > 2 levels (with content column) | **Sidebar** in `NavigationSplitView` / `UISplitViewController` / `NSSplitViewController` | Primary pane in 2-column (≤ 2 hierarchy levels) or 3-column (> 2 levels) split view. |
| Commands/actions on current view + hierarchical back/forward + title + search | **Toolbar** (`Toolbars` / `UIToolbar` / `NSToolbar`) | Never use a tab bar for actions. |
| Mutually exclusive closely related panes inside a single macOS window body | **Tab view** (`NSTabView`, ≤ 6 tabs) | On iOS/iPadOS use a **Segmented control** instead; on watchOS renders via **Page controls**. |
| Sequential flat list of peer pages (≤ ~10 pages) | **Page control** (`UIPageControl` / `PageTabViewStyle`) | Never for hierarchical/nonsequential navigation; > 10 peers → grid. |
| File system hierarchy display in macOS window body | **Path control** (`NSPathControl`) | Standard breadcrumb bar or pop-up style; body only, never window frame. |
| Persistent spatial controls outside visionOS window bounds | **Ornament** (`.ornament(...)`) | Use system `Toolbars` and `TabView` first; custom ornaments only for custom controls (e.g., Now Playing). |

### 3.2 Menus & Menu-Presenting Buttons

| Need | Recommended Component | Key Behavioral Distinction |
| :--- | :--- | :--- |
| Flat list of **mutually exclusive options/states** (single choice, updates button label) | **Pop-up button** (`MenuPickerStyle`, `changesSelectionAsPrimaryAction`, `NSPopUpButton`) | Button updates to display active selection; no submenus, no multi-select, no action lists. |
| List of **commands/actions** related to button, **multi-select**, or **submenus** | **Pull-down button** (`showsMenuAsPrimaryAction`, `pullsDown`, ≥ 3 items) | Performs chosen action and closes; destructive items show red text + confirmation sheet/popover. |
| Frequently used actions directly tied to a **selected object** (hidden by default) | **Context menu** (`.contextMenu`, `UIContextMenuInteraction`) | **Hides** unavailable items (except macOS Cut/Copy/Paste); never shows keyboard shortcuts; optional graphical preview on iOS/iPadOS. |
| Commands on **selected content** (Copy, Select, Translate, Look Up, data-detector actions) | **Edit menu** (`UIEditMenuInteraction`) | Horizontal bar on touch (chevron expands to context menu); vertical context menu on pointer/keyboard. **Never provide both Edit menu and Context menu on the same item.** |
| Exhaustive, discoverable app command catalog + keyboard shortcuts (macOS & iPadOS) | **The menu bar** (`CommandMenu`) | **Dims** unavailable items (never hides); always shows consistent item set; every toolbar & context menu command must exist here on macOS. |

---

## 4. Tab Bars (`tab-bars`)

> *A tab bar lets people navigate between top-level sections of your app.*

### 4.1 Core Purpose & Anatomy
- Enables rapid switching between top-level app sections while **preserving the current navigation state within each section**.
- **Anatomy:**
  - **Tab bar icon** (SF Symbol or custom icon; filled symbols preferred for platform consistency).
  - **Tab label** (single word whenever possible).
  - **Optional badge:** Red oval containing white text with either a **number** or an **exclamation point (`!`)**.
  - **Optional trailing dedicated Search tab** (iOS / iPadOS).
  - **Optional attached bottom accessory** (iOS, e.g., Music MiniPlayer).
- **Adaptive Orientation Layout (iOS):**
  - **Compact views (e.g., iPhone portrait):** Icon **above** label.
  - **Regular views (e.g., iPhone landscape):** Icon on **leading edge** side-by-side with label on **trailing edge**.
  - SF Symbols automatically adapt between compact and regular contexts.

### 4.2 Best Practices & Rules
1. **Navigation only, NEVER actions:** Tab bars navigate between app sections (e.g., Clock: Alarm, Stopwatch, Timer). Controls acting on current view elements belong in a **toolbar**.
2. **Keep visible during section navigation:** Hiding the tab bar causes disorientation. **Only exception:** when a temporary, self-contained **modal view** covers it.
3. **Appropriate tab count:** Weigh additional tab complexity against frequent-access needs; fewer tabs are easier to navigate. For complex hierarchies, use a **sidebar** or **sidebar-adaptable tab bar**.
4. **Avoid overflow ("More" tab):** When horizontal space is too narrow in iOS/iPadOS, the trailing tab automatically becomes a **More** tab revealing hidden items in a list. Limit scenarios where overflow occurs because hidden tabs are harder to notice and reach.
5. **Never disable or hide tab bar buttons when content is unavailable:** Makes the UI feel unstable/unpredictable. Instead, let people select the tab and **explain why the section is empty**.
6. **Always include concise tab labels:** Prefer **single words**; clearly describe content/functionality.
7. **Prefer filled SF Symbols:** Automatically scale and adapt across compact/regular states. For custom icons, match Apple Design Resources dimensions.
8. **Reserve badges for critical information:** Red oval + white number or `!` signals new/updated info requiring attention. Overuse dilutes impact.
9. **Liquid Glass color discipline:** Avoid applying a color similar to bright/colorful content-layer backgrounds to tab labels. Prefer monochromatic tab bars or an accent color with clear visual differentiation.

### 4.3 Platform-Specific Specifications

| Platform | Placement & Visuals | Behavior & Controls | Exact Rules / Constraints |
| :--- | :--- | :--- | :--- |
| **iOS** | **Bottom of screen**, floating above content on a **Liquid Glass** background letting content peek through. | **Minimize on scroll** (with attached accessory like MiniPlayer): scrolling down collapses the tab bar into the active tab at bottom-leading, places the accessory inline at bottom-center, and keeps the Search tab at bottom-trailing. Exit minimized state by **tapping a tab** or **scrolling to the top**. | Supports trailing **dedicated Search tab**. APIs: `TabBarMinimizeBehavior`, `UITabBarController.MinimizeBehavior`, `TabViewBottomAccessoryPlacement`. |
| **iPadOS** | **Near the top of the screen**. Can coexist horizontally with a toolbar. | Two modes: fixed (`tabBarOnly`) or convertible to sidebar via toggle button (`sidebarAdaptable`). Supports **user customization** (adding/removing frequent sections like favorite playlists). | Prefer tab bar first; add sidebar conversion for complex apps. If customizable, aim for a **default list of ≤ 5 tabs** to preserve compact ↔ regular continuity. For sidebar-only (no tab bar toggle), use `NavigationSplitView`. APIs: `TabViewCustomization`, `UITab.Placement`. |
| **macOS** | No additional considerations. | — | — |
| **tvOS** | **Top of screen**, translucent by default (only selected tab is opaque; focused selected tab gets a **drop shadow**). | Highly customizable: custom background tint/color/image, custom fonts (incl. distinct selected font), selected/unselected tints, button icons (settings/search). Overflow truncates rightmost item with **right fade** (and **left fade** once scrolled). Scrolls offscreen in single-view tabs; stays **pinned** in split views (e.g., Library, Settings). Pressing **Menu** on remote always returns focus to tab bar. | Fixed **height: 68 pt**, fixed **top offset: 46 pt** (immutable). Live-viewing app required tab order: **1. Live content → 2. Cloud DVR / recorded content → 3. Other content**. |
| **visionOS** | **Always vertical**, floating in a fixed position along the **leading side** of the window (rendered as a system ornament). | **Auto-expands on gaze:** Collapsed shows symbols only; looking at it reveals text labels (hover effect on gazed tab) and may temporarily obscure content behind it; tap to open. | **Must supply both symbol and short text label** for every tab. Deep hierarchies may nest a **sidebar inside a tab**, provided sidebar selections **never change which tab is open**. |
| **watchOS** | ❌ Not supported. | — | Use `TabView` (page-based tab view via Page controls). |

### 4.4 Developer APIs
- **SwiftUI:** `TabView`, `TabBarMinimizeBehavior`, `TabViewBottomAccessoryPlacement`, `TabViewStyle.tabBarOnly`, `TabViewStyle.sidebarAdaptable`, `TabViewCustomization`
- **UIKit:** `UITabBar`, `UITabBarController.MinimizeBehavior`, `UITab.Placement`

---

## 5. Sidebars (`sidebars`)

> *A sidebar appears on the leading side of a view and lets people navigate between areas of your app or top-level collections of content, like folders and playlists.*

### 5.1 Core Purpose & Liquid Glass Behavior
- Occupies significant vertical and horizontal space on the **leading side** of a view. When space is tight or content needs maximum screen real estate, prefer a **tab bar** or **sidebar-adaptable tab bar**.
- **Liquid Glass Floating Layer (iOS, iPadOS, macOS):** Sidebars float above content in the Liquid Glass layer.
- **Extend Visually Rich Content Beneath the Sidebar:**
  - Reinforce layer separation either by allowing content to **horizontally scroll** underneath or by applying **`backgroundExtensionEffect()`**.
  - `backgroundExtensionEffect()` **mirrors/flips, blurs, and extends** adjacent content underneath the sidebar to the window edge.
  - **Don't:** Let an upper hero/banner image terminate sharply at the trailing edge of the sidebar.
  - **Do:** Extend, mirror, and blur the image underneath the sidebar to the leading edge of the window.

### 5.2 Best Practices & Hierarchy Rules
1. **Maximum 2 levels of hierarchy:** In general, never show more than **two levels** inside a sidebar. For deeper hierarchies (> 2 levels), use a **3-column split view** with a middle content list between the sidebar and detail view.
2. **Succinct group titles:** When using two levels, title each group with short, descriptive labels omitting unnecessary words.
3. **Disclosure controls for dense content:** Group hierarchical sections with disclosure controls to keep vertical height manageable.
4. **User customization:** When possible, allow users to reorder and customize which important areas appear in the sidebar.
5. **SF Symbols & Custom Symbols:** Prefer SF Symbols; if custom artwork is needed, create a **custom symbol** rather than a bitmap image.
6. **Icon colors (Updated June 8, 2026):**
   - By default, sidebar icons use the **app accent color**.
   - On **macOS**, users can change the **system accent color** globally — respect their chosen color for sidebar icons.
   - **Fixed colors** may be used **sparingly** only when serving a clear semantic purpose (e.g., yellow VIP star icon in Mail to signal importance).
7. **Hiding & showing the sidebar:**
   - Allow hiding to expand detail space or reduce distraction, using platform-standard interactions:
     - **iPadOS:** Built-in edge swipe gesture.
     - **macOS:** Show/hide toolbar button and `View > Show Sidebar` / `Hide Sidebar` menu commands.
     - **visionOS:** Windows typically expand to fit a sidebar, so hiding is rarely needed.
   - **Never hide the sidebar by default** — keep it discoverable on launch.

### 5.3 Platform-Specific Specifications

| Platform | Specifications & Rules |
| :--- | :--- |
| **iOS & iPadOS** | - **Adaptable (`sidebarAdaptable`):** Choose initial presentation (tab bar or sidebar) on launch; both include a toggle button; auto-adapts across platforms, rotation, and window resizing.<br>- **Sidebar-only:** Use `NavigationSplitView` (SwiftUI) or `UISplitViewController` (UIKit).<br>- **Prefer a tab bar first:** Gives more room for content; use convertible sidebar to expose less-frequent areas.<br>- **UIKit appearance:** Apply `UICollectionLayoutListConfiguration.Appearance.sidebar`. |
| **macOS** | - **Dynamic sizing:** Row height, text, and glyph size depend on overall sidebar size (**Small, Medium, Large**). Can be set programmatically, and respects user's **General settings → Sidebar icon size**.<br>- **Auto-collapse on window resize:** Consider automatically hiding/revealing the sidebar as the container window narrows/widens (e.g., Mail viewer window).<br>- **No bottom critical controls:** Avoid placing critical info or actions at the bottom of a sidebar, because users often move windows partly below the bottom edge of the screen. |
| **visionOS** | - **Secondary navigation within a tab:** For deep hierarchies, place a sidebar inside a tab-bar tab (e.g., Music library sidebar + playlist grid).<br>- **Strict invariant:** Selections in the sidebar must **never** change which tab is currently open. |
| **tvOS** | No additional considerations. |
| **watchOS** | ❌ Not supported. |

### 5.4 Developer APIs
- **SwiftUI:** `TabViewStyle.sidebarAdaptable`, `NavigationSplitView`, `ListStyle.sidebar`, `View.backgroundExtensionEffect()`
- **UIKit:** `UISplitViewController`, `UICollectionLayoutListConfiguration`, `UICollectionLayoutListConfiguration.Appearance.sidebar`
- **AppKit:** `NSSplitViewController`

---

## 6. Toolbars & Navigation Bars (`toolbars`)

> *A toolbar provides convenient access to frequently used commands, controls, navigation, and search.*
> *(Incorporates Navigation Bar guidance as of June 9, 2025; updated for Liquid Glass Dec 16, 2025.)*

### 6.1 Anatomy & Three Content Types
A toolbar arranges one or more logical groups of controls horizontally along the **top or bottom edge** of a view and contains three content types:
1. **View / window title**
2. **Navigation controls** (Back, Forward, Sidebar toggle) and **Search fields**
3. **Actions / bar items** (Buttons, Menus)

*(In iOS, a navigation-specific top toolbar is also referred to as a **navigation bar**.)*

### 6.2 Three-Zone Placement & Grouping Architecture

| Zone | Typical Contents | Customization & Overflow Behavior |
| :--- | :--- | :--- |
| **Leading edge** | Back/previous document control, Show/Hide Sidebar toggle, followed by view title and optional **Document menu** (Duplicate, Rename, Move, Export). | **Not customizable** — pinned so navigation/orientation stays always available. |
| **Center area** | Common, useful controls; view title (if not on leading edge). | **Customizable** on iPadOS & macOS (add/remove/rearrange). **Automatically collapses into system-managed overflow menu** when window narrows. |
| **Trailing edge** | Essential always-available actions, inspector toggles, optional search field, **More menu** (additional actions + toolbar customization), and **one primary `.prominent` action** (e.g., Done). | **Remains visible at all window sizes** (pinned). |

### 6.3 Grouping, Spacing & Density Rules
1. **Maximum of 3 control groups:** Too many groups clutter the toolbar even on iPad/Mac; aim for **≤ 3 groups**.
2. **Group logically by function & frequency:** E.g., Keynote separates presentation-level, playback, and object-insertion groups.
3. **Isolate navigation & critical actions:** Place Back/Forward on the leading edge and critical actions (Done, Close, Save) in dedicated, visually distinct sections — **never** lump Back/Forward together with tool actions on the trailing edge.
4. **Never group text-labeled buttons with symbol buttons or other text buttons in the same pill/section:**
   - Text next to a symbol looks like one combined icon+label button.
   - Adjacent text buttons appear to run together.
   - **Fix:** Separate them into distinct sections using **fixed space** (`UIBarButtonItem.SystemItem.fixedSpace`).
5. **Cross-platform consistency:** Keep groupings and placement consistent across iOS, iPadOS, and macOS.
6. **System-managed overflow vs. More menu:**
   - **Never add an overflow menu manually** on macOS/iPadOS — the system automatically creates one when center items don't fit (and moves items, including the More button, into it as width narrows). Avoid layouts that overflow by default.
   - Add a **More menu** only if needed for lower-priority actions that cannot fit cleanly in the toolbar.
7. **Toolbar customization (iPadOS & macOS):** Recommended for feature-rich, long-session apps with editing workflows so users can tailor their bar.

### 6.4 Titles, Navigation Controls, Symbols & Liquid Glass Styling
- **Titles:**
  - Provide a useful title confirming location and distinguishing multiple windows; leave empty if redundant in a single window (e.g., Notes omits title in single-window view, titles detached windows with the first line of content).
  - **Never title a window with your app's name.**
  - Keep titles concise: **under 15 characters** to leave room for controls.
  - **iOS Large Titles (`prefersLargeTitles`):** Use large titles for orientation; automatically transitions to standard inline title on scroll and back to large at scroll top.
- **Navigation (Back & Close):**
  - Always use **standard circular Back and Close symbol buttons**.
  - **Never add text labels saying "Back" or "Close"** alongside the symbol (e.g., avoid capsule `[< Back]`; use circular `[<]`).
  - Any custom version must look identical, behave identically, and be applied consistently app-wide.
- **Action Icons & Borders:**
  - Prefer **simple, recognizable SF Symbols** over text labels (except for concepts without clear symbols, like *Edit*).
  - **Never use bordered/circle-outlined symbols** (e.g., `line.3.horizontal.decrease.circle` or `ellipsis.circle`) inside toolbar pills — the Liquid Glass section already provides the container, hover, and selection states. Use borderless glyphs (`line.3.horizontal.decrease`, `ellipsis`).
- **Prominent Primary Action:**
  - Apply **`.prominent`** style to **at most one** key completion action (e.g., Done, Submit).
  - Separates and tints the button as a clear focal point; always place on the **trailing side**.
- **Liquid Glass Backgrounds, Color & Concentricity:**
  - **Avoid custom toolbar backgrounds and excessive tinting** — they interfere with system Liquid Glass effects. Let the content layer inform toolbar appearance; use **`ScrollEdgeEffectStyle`** when separation from scrolling content is needed.
  - **Avoid matching label color to bright content-layer backgrounds** — default to monochromatic toolbar appearance.
  - **Concentric corner radii:** Standard components automatically match bar corner radii; custom toolbar components must also use concentric corner radii.
- **Distraction-free hiding:** Temporarily hide toolbars contextually (e.g., full screen / immersive media) with a reliable way to restore them.

### 6.5 Platform-Specific Specifications

| Platform | Specifications & Rules |
| :--- | :--- |
| **iOS** | - Extremely limited width: prioritize only essential actions in main toolbar; put secondary items in a **More menu**.<br>- Use **large titles** (`prefersLargeTitles`) transitioning smoothly to inline titles during scroll. |
| **iPadOS** | - A toolbar and **tab bar can coexist in the same horizontal space** at the top of the view, preserving full window width for content.<br>- Supports user customization and automatic overflow menu. |
| **macOS** | - Resides in the top **window frame**, either below or integrated with the title bar. Window titles can display **inline** with controls; toolbar items **do not include a bezel**.<br>- **Mandatory Parity Rule:** **Every toolbar item MUST also exist as a menu bar command** (because users can customize or hide toolbars). Conversely, do *not* put every menu bar item in the toolbar. |
| **visionOS** | - Appears along the **bottom edge** of the window, above window-management controls, in a parallel plane slightly in front along the **z-axis** (system ornament).<br>- Uses **variable blur** in background to preserve legibility over scrolling content while keeping window glass uniform/undivided.<br>- Supply symbol or text label; gazing at a symbol reveals its text label.<br>- **Prefer system-provided toolbar** (optimized for eye/hand input & positioning).<br>- **Never create a vertical toolbar** (conflicts with vertical visionOS tab bars).<br>- **Prevent resizing windows narrower than the toolbar** (visionOS has no menu bar fallback).<br>- Swap in contextually relevant toolbar controls during **modal editing states**, and restore standard controls upon exit.<br>- **Avoid pull-down menus in visionOS toolbars** (poor discoverability, clutter, and may obscure standard window controls below the bottom edge). |
| **watchOS** | - Toolbar buttons sit in **top corners** (`topBarLeading`, `topBarTrailing`) or along the **bottom** (`bottomBar`), staying pinned above scrolling content with **Liquid Glass** styling.<br>- **Scrolling toolbar button (`primaryAction`):** Hidden at top of scroll view until user scrolls up to reveal it. Use for important actions closely related to, but not the primary purpose of, the view (e.g., New Message above Mail Inbox). |
| **tvOS** | No additional considerations. |

### 6.6 Developer APIs
- **SwiftUI:** `Toolbars`, `ScrollEdgeEffectStyle`, `ToolbarItemPlacement` (`.topBarLeading`, `.topBarTrailing`, `.bottomBar`, `.primaryAction`)
- **UIKit:** `UIToolbar`, `UIBarButtonItem.SystemItem.fixedSpace`, `UINavigationBar.prefersLargeTitles`
- **AppKit:** `NSToolbar`

---

## 7. Search Fields, Scope Bars & Tokens (`search-fields`)

> *A search field lets people search a collection of content for specific terms they enter.*

### 7.1 Anatomy & Core Best Practices
- **Anatomy:** Editable text field containing a **Search icon**, **placeholder text**, **Clear button**, optional dictation icon, plus optional **scope bar** and **search tokens**.
- **Best Practices:**
  1. **Descriptive placeholder text:** Clarifies scope and educates users on what content is searchable.
  2. **Search-as-you-type:** Start searching immediately as users type to continuously refine results.
  3. **Search suggestions:** Show recent searches before typing begins and predictive suggestions while typing.
  4. **Simplified, prioritized results:** Put most relevant results first to minimize scrolling; categorize results when helpful.
  5. **Result filtering:** Offer a scope bar in the results area to narrow results quickly.

### 7.2 Scope Bars & Search Tokens
- **Scope Bar:** Control for filtering/adjusting search scope across clearly defined categories (e.g., Mail: *All Mailboxes* vs. *Current Mailbox*).
  - **Rule:** Always **default to the broader scope** first so users see full context before narrowing.
  - Developer API: *Scoping a search operation* (SwiftUI).
- **Search Tokens:** Encapsulated visual pills representing a structured search term or attribute filter that can be selected and edited as a single unit (e.g., specific contact in Mail, photos filter in Messages).
  - **Rule:** **Pair tokens with search suggestions** so users discover which tokens exist.
  - Related macOS component: `Token fields`.

### 7.3 Platform-Specific Placement & Behavior

#### iOS — Three Entry-Point Patterns (Liquid Glass / June 2026 Update)
1. **Search as a Tab (in Tab Bar)** — keeps search always visible across app sections. Two styles:
   - **Standard tab:** Appears uniformly inside the tab bar. Tapping navigates to a dedicated **search landing page** with a search field at the top. **Use when:** promoting discovery, rich categories, genres, and suggestions before typing (e.g., Apple TV).
   - **Button appearance:** Appears as a **separate trailing button** detached on the trailing edge of the floating tab bar. Tapping **immediately focuses the search field and opens the keyboard** above it; exiting search returns directly to the previous tab. **Use when:** fast, transient lookup is the goal.
2. **Search in a Toolbar (Bottom or Top):**
   - **Bottom toolbar (preferred when space permits):** Appears as an **expanded search field** (either alone, as in Settings, or isolated between controls like Filter and Compose in Mail/Notes) or as a toolbar button. Tapping animates it into an active search field **above the keyboard**. Keeps search easy to reach with one thumb.
   - **Top toolbar (navigation bar):** Appears as a toolbar button; tapping animates into a search field above the keyboard (or at top if no bottom space). **Use when:** deferring to critical content at the bottom of the screen (e.g., stacked event passes in Wallet) or when there is no bottom toolbar.
3. **Search as an Inline Field:**
   - Placed directly alongside the content it filters to clarify **local (single-view) scope** vs. global search (e.g., Music library song/album filter when global search is a tab).
   - When at the top of a list, position above the list and consider **pinning it to the top toolbar during scroll**.

#### iPadOS & macOS — Unified Placement Rules
Keep search placement and behavior consistent across iPad and Mac:
1. **Trailing side of top toolbar (default for most apps):** Ideal for split views searching across columns (Mail, Notes, Voice Memos) so users browse results while keeping the detail view visible, or filtering a detail canvas (Freeform). Suggestions drop down beneath the field.
2. **Top of sidebar:** Use when filtering sidebar navigation/multi-level sections while keeping a distinct separation from a rich detail view (e.g., Settings).
3. **Dedicated item in sidebar or tab bar:** Use when search is a discovery hub paired with categories/rich suggestions (e.g., Music, TV). On iPad top tab bar, Search sits at the trailing end with a distinct visual treatment.
   - **Auto-focus rule:** Immediately focus the field upon entering a dedicated search area — **EXCEPT on iPad when only a virtual keyboard is available** (leave unfocused so the software keyboard doesn't unexpectedly obscure the view).
4. **Responsive resizing:** Fluidly resizes with the window on both iPad and Mac. In **compact iPad views**, relocate search where contextually useful (e.g., Notes and Mail move search above the content list column).

#### tvOS, watchOS, visionOS
- **tvOS:** Specialized full-screen keyboard search screen (`UISearchController`) with keyboard input at top, scope bar, and customizable results grid below. Always provide popular, context-specific, and recent suggestions to minimize typing.
- **watchOS:** Tapping the search field opens a **full-screen text-input control**; returns only after tapping Cancel or Search.
- **visionOS:** No additional considerations.

### 7.4 Developer APIs
- **SwiftUI:** `searchable(text:placement:prompt:)`, *Adding a search interface to your app*, *Scoping a search operation*
- **UIKit:** `UISearchBar`, `UISearchTextField`, `UISearchController`
- **AppKit:** `NSSearchField`

---

## 8. The Menu Bar (`the-menu-bar`)

> *On a Mac or an iPad, the menu bar at the top of the screen displays the top-level menus in your app or game.*
> *(Supported on macOS and iPadOS; not supported on iOS, tvOS, visionOS, or watchOS.)*

### 8.1 Canonical Top-Level Menu Bar Ordering (Exact)
1. *(macOS only)* **Apple menu (``)** — system-controlled, immutable, always leading.
2. ***YourAppName*** (bold short app name)
3. **File**
4. **Edit**
5. **Format**
6. **View**
7. **App-specific menus** (optional; reflect app hierarchy, ordered general/common → specialized)
8. **Window**
9. **Help**
10. *(macOS only)* **Menu bar extras** (trailing side)

### 8.2 Global Menu Bar Best Practices
- **Respect standard menus and exact ordering** — leverage system-implemented items automatically.
- **Always show the exact same set of items:** **Disable (dim)** unavailable commands; **never hide** them (users rely on the menu bar to learn app capabilities).
- **Use standard system icons** consistently (Copy, Share, Delete, etc.).
- **Support all standard keyboard shortcuts** (identical conventions on macOS and iPadOS); define custom shortcuts only when needed.
- **Short, one-word menu titles** (title-style capitalization if multi-word) to avoid truncation under constrained widths.

### 8.3 Exact Standard Menu Contents & Ordering

#### 1. App Menu (`YourAppName`, displayed in bold)
| Order | Menu Item | Behavior / Alternate (Option) | Rules & Notes |
| :-: | :--- | :--- | :--- |
| 1 | **About *YourAppName*** | Opens About window (copyright & version). | **Must be first, followed by a separator** (isolated group). Short app name **≤ 16 chars**; **no version number**. *(Not on iPadOS.)* |
| 2 | **Settings…** | Opens app Settings window (macOS) or app's page in iPadOS Settings. | App-level settings only (document-specific settings go in File). On iPadOS, reserve strictly for iPadOS Settings; place internal app preferences as a separate item below Settings in the same group. |
| 3 | *Optional app-specific items* | Custom app-wide config actions. | Same group after Settings…. |
| 4 | **Services** *(macOS only)* | Submenu of contextual system/app services. | Not on iPadOS. |
| 5 | **Hide *YourAppName*** *(macOS only)* | Hides app & all windows; activates previous app. | Same short app name. Not on iPadOS. |
| 6 | **Hide Others** *(macOS only)* | Hides all other open apps/windows. | Not on iPadOS. |
| 7 | **Show All** *(macOS only)* | Reveals all other apps behind current app. | Not on iPadOS. |
| 8 | **Quit *YourAppName*** | Quits app. **+Option → `Quit and Keep Windows`**. | Same short app name. |

#### 2. File Menu *(rename or omit if app handles no files/documents)*
| Order | Menu Item | Behavior / Alternate (Option) | Rules & Notes |
| :-: | :--- | :--- | :--- |
| 1 | **New *Item*** | Creates new document/file/window. | Name the created object (e.g., *New Event*, *New Calendar*). |
| 2 | **Open** / **Open…** | Opens selected item or file picker. | Include ellipsis (`…`) if separate selection UI is required. |
| 3 | **Open Recent** | Submenu of recent files + **Clear Menu**. | Recognizable filenames only (**never file paths**), ordered most-recent first. |
| 4 | **Close** | Closes current window/doc. **+Option → `Close All`**. | Replaced by `Close Tab` in tab-based windows (optionally add `Close Window`). |
| 5 | **Close Tab** | Closes active tab. **+Option → `Close Other Tabs`**. | Tab-based windows. |
| 6 | **Close File** | Closes file and all associated windows. | Use if app supports multiple views of one file. |
| 7 | **Save** | Saves current document/file. | Auto-save periodically; prompt new docs for name/location; use a pop-up menu in Save sheet for multi-format saves. |
| 8 | **Save All** | Saves all open documents. | — |
| 9 | **Duplicate** | Duplicates document (both stay open). **+Option → `Save As`**. | **Prefer `Duplicate`** over `Save As`, `Export`, `Copy To`, `Save To` to clarify original vs. copy relationship. |
| 10 | **Rename…** | Renames current document. | — |
| 11 | **Move To…** | Prompts for new document location. | — |
| 12 | **Export As…** | Prompts for name, location, export format. | Reserve for formats app doesn't natively handle; current doc stays open, exported file does not open. |
| 13 | **Revert To** | Submenu of recent versions + version browser (when autosave enabled). | Chosen version replaces current document. |
| 14 | **Page Setup…** | Document-specific print params (paper size, orientation). | Global/frequent print params (printer, copy count) belong in Print panel. |
| 15 | **Print…** | Standard Print panel (print, fax, save as PDF). | — |

#### 3. Edit Menu *(useful even in non-document apps)*
| Order | Menu Item | Action / Standard Submenu Contents | Rules & Notes |
| :-: | :--- | :--- | :--- |
| 1 | **Undo** | Reverses previous operation. | Append specific target (e.g., *Undo Typing*, *Undo Paste and Match Style*). |
| 2 | **Redo** | Reverses previous Undo. | Append specific target (e.g., *Redo Typing*, *Redo Paste and Match Style*). |
| 3 | **Cut** | Removes selection → Clipboard (replaces clipboard). | — |
| 4 | **Copy** | Duplicates selection → Clipboard. | — |
| 5 | **Paste** | Inserts Clipboard at insertion point (keeps Clipboard intact for repeated Paste). | — |
| 6 | **Paste and Match Style** | Inserts Clipboard matching surrounding text style. | — |
| 7 | **Delete** | Removes selection without copying to Clipboard. | **Always name `Delete`**, never `Erase` or `Clear` (matches Delete key). |
| 8 | **Select All** | Selects all selectable content in document/container. | — |
| 9 | **Find** | Submenu: *Find, Find and Replace, Find Next, Find Previous, Use Selection for Find, Jump to Selection*. | If searching files/objects rather than document content, Find may belong in **File** menu instead. |
| 10 | **Spelling and Grammar** | Submenu: *Show Spelling and Grammar, Check Document Now, Check Spelling While Typing, Check Grammar With Spelling, Correct Spelling Automatically*. | — |
| 11 | **Substitutions** | Submenu: *Show Substitutions, Smart Copy/Paste, Smart Quotes, Smart Dashes, Smart Links, Data Detectors, Text Replacement*. | — |
| 12 | **Transformations** | Submenu: *Make Uppercase, Make Lowercase, Capitalize*. | — |
| 13 | **Speech** | Submenu: *Start Speaking, Stop Speaking*. | — |
| 14 | **Start Dictation** | System-injected automatically at bottom of Edit menu. | — |
| 15 | **Emoji & Symbols** | Character Viewer; system-injected automatically at bottom of Edit menu. | — |

#### 4. Format Menu *(exclude if app does not support formatted text)*
| Order | Menu Item | Standard Submenu Contents |
| :-: | :--- | :--- |
| 1 | **Font** | *Show Fonts, Bold, Italic, Underline, Bigger, Smaller, Show Colors, Copy Style, Paste Style* |
| 2 | **Text** | *Align Left, Align Center, Justify, Align Right, Writing Direction, Show Ruler, Copy Ruler, Paste Ruler* |

#### 5. View Menu *(appearance customization for all windows — never window management/navigation)*
- Provide even if only a subset (e.g., Full Screen only) is supported.
- Toggle labels MUST reflect current state (`Show Toolbar` when hidden ↔ `Hide Toolbar` when visible).
- On **iPadOS** apps with tab navigation, consider listing each tab in the View menu with keyboard shortcuts.

| Order | Menu Item | Action |
| :-: | :--- | :--- |
| 1 | **Show/Hide Tab Bar** | Toggles tab bar visibility in a tab-based window. |
| 2 | **Show All Tabs / Exit Tab Overview** | Enters/exits Mission Control–style overview of open tabs. |
| 3 | **Show/Hide Toolbar** | Toggles toolbar visibility. |
| 4 | **Customize Toolbar** | Opens toolbar customization view. |
| 5 | **Show/Hide Sidebar** | Toggles sidebar visibility. |
| 6 | **Enter/Exit Full Screen** | Opens/exits full-screen mode in a new space. |

#### 6. App-Specific Menus *(between View and Window)*
- List **all custom commands** (even advanced/infrequent ones) for discoverability, keyboard shortcuts, and **Full Keyboard Access**.
- Reflect object hierarchy (e.g., Mail: *Mailbox → Message → Format*).
- Order from **most general / commonly used** to **more specialized** *(note: HIG phrasing mentions aiming from most to least general/commonly used, while noting people tend to expect leading menus to follow logical hierarchy)*.

#### 7. Window Menu *(window navigation/management — never appearance customization or Close)*
- Provide **even for single-window apps** (include `Minimize` and `Zoom` for Full Keyboard Access).
- May include panel show/hide toggles (skip Font/Color panels — already in Format).

| Order | Menu Item | Action / Alternate (Option) | Rules & Notes |
| :-: | :--- | :--- | :--- |
| 1 | **Minimize** | Minimizes active window to Dock. **+Option → `Minimize All`**. | — |
| 2 | **Zoom** | Toggles between content-fit size and user size. **+Option → `Zoom All`**. | Never use Zoom for full-screen mode (that's View menu). |
| 3 | **Show Previous Tab** | Switches to previous tab. | Tab-based windows. |
| 4 | **Show Next Tab** | Switches to next tab. | Tab-based windows. |
| 5 | **Move Tab to New Window** | Detaches current tab into its own window. | Tab-based windows. |
| 6 | **Merge All Windows** | Combines all open windows into one tabbed window. | — |
| 7 | **Enter/Exit Full Screen** | Full-screen space toggle. | **Only include here if app has NO View menu** (still keep Minimize & Zoom). |
| 8 | **Bring All to Front** | Raises all app windows keeping layout/z-order. **+Option → `Arrange in Front`** (neatly tiled). | Same effect as clicking Dock icon. |
| 9 | ***Open window names*** | Brings selected window to front. | **Alphabetical order**; **never list panels or modal views**. |

#### 8. Help Menu *(trailing end)*
- Using Apple's **Help Book** format automatically adds a search field at the top of the Help menu on macOS (`NSHelpManager`).
- Order: `Send YourAppName Feedback to Apple` → `YourAppName Help` → *(separator)* → minimal additional items (e.g., registration, release notes; keep count small or link inside help docs).

### 8.4 Dynamic Menu Items
- Items that change label/behavior while holding a **single modifier key** (Control, Option, Shift, or Command; `isAlternate`).
- **Never** make a dynamic item the sole way to perform a task.
- Use **primarily in menu bar menus** (avoid in context or Dock menus where discoverability is poor).
- Require **only 1 modifier key** (multiple modifiers are physically awkward).
- macOS automatically sizes menu width to accommodate the widest item, including alternate dynamic titles.

### 8.5 iPadOS vs. macOS Menu Bar Comparison

| Attribute | iPadOS | macOS |
| :--- | :--- | :--- |
| **Visibility** | Hidden until revealed (pointer to top edge or swipe down); shares vertical space with **Status bar** | Visible by default (auto-hides in full-screen until pointer moves to top) |
| **Horizontal alignment** | **Centered** | **Leading side** |
| **Menu bar extras** | Not available | System default + custom (trailing side) |
| **Window controls** | In the menu bar when app is full screen | Never in the menu bar |
| **Apple menu (``)** | Not available | Always available (leading) |
| **App menu items** | `About`, `Services`, and visibility items (`Hide`/`Hide Others`/`Show All`) **not available** | Always available |
| **UI fallback requirement** | **All functions MUST remain accessible in app UI** (especially dynamic items, which require a hardware keyboard); never use menu bar as a catch-all | Menu bar is the exhaustive command catalog |
| **Submenu grouping** | Group into submenus **more frequently** (taller touch-friendly rows + smaller displays) | Keep submenus sparse |

### 8.6 macOS Menu Bar Extras (`MenuBarExtra` / `NSStatusBar`)
- Trailing-side icons exposing background/persistent app functionality even when app is not frontmost.
- **Exact height:** **24 pt**. Use SF Symbols or custom black-and-clear template icons so macOS adapts color for light/dark/selected states.
- **Display a menu — NOT a popover** (unless functionality is genuinely too complex for a menu).
- **Opt-in by user:** Let users choose whether to enable a menu bar extra via Settings (optionally offer during onboarding/setup).
- **Never rely on visibility:** macOS dynamically hides menu bar extras when space is tight to prioritize app menus. Expose functionality elsewhere too (e.g., **Dock menu**).

---

## 9. Menus (`menus`)

> *A menu reveals its options when people interact with it, making it a space-efficient way to present commands in your app or game.*
> *(Universal rules governing all menu types: menu bar, pop-up, pull-down, context, edit, and in-game menus.)*

### 9.1 Labels & Copy Rules
- **Verbs / verb phrases** for actions (*View*, *Close*, *Select*); clear & succinct.
- **Title-style capitalization** (capitalize every word except articles, coordinating conjunctions, short prepositions; always capitalize last word).
- **Strip English articles** (*a*, *an*, *the*) — e.g., `View Settings`, never `View the Settings`.
- **Trailing ellipsis (`…`)** whenever completing the action requires additional user input or choices (typically in another view/sheet).
- **Unavailable items:** Appear **dimmed** and non-interactive (note: context menus hide instead of dimming). Even if **all** items in a menu or submenu are unavailable, **the menu/submenu itself must stay openable** so users can inspect its commands.
- **Keyboard commands:** Displayed in apps where applicable; **rarely displayed in games** (diverse input devices / custom keybindings).

### 9.2 Icons in Menus (Updated July 2025 & June 8, 2026)
- **Use standard system icons** consistently (Share, Print, Search, etc.).
- **Use sparingly and purposefully:** Use for top/common actions, key features, file system locations, connected devices, visual operations (rotate/flip), and user content (folders/documents).
- **Don't force arbitrary icons:** If no icon clearly represents an item, show **no icon** (HIG visual Don't: assigning random symbols to days of the week; Do: days of the week with no icons).
- **Uniform group treatment (strict visual rule):** Within any single separator-delimited menu group, provide icons for **ALL items in that group, or NONE of them** (mixed icons/text in one group is prohibited; different groups in the same menu may independently be all-icon or no-icon).

### 9.3 Organization, Grouping & Length
- **Top-down priority:** List the most important or frequently used items **first** (users scan from top).
- **Logical grouping with separators:** Group related commands (e.g., Cut/Copy/Paste/Paste and Match Style) using a **separator** (horizontal rule or short background gap depending on platform/menu). Keep all logically related commands in the same group **even if their frequency differs** (e.g., Paste and Match Style stays with Paste).
- **Control length:** Long menus slow scanning; split into separate menus or use submenus. **Exception:** User-defined or dynamically generated menus (e.g., Safari History/Bookmarks) may be long and scrollable.

### 9.4 Submenus
- Indicated by a trailing **chevron** symbol.
- **Use sparingly** (hides items and adds interaction depth). Consider creating a submenu when the **same prefix/term repeats in > 2 items** in a group (e.g., *Sort by Date/Score/Time* → *Sort by › Date / Score / Time*).
- **Strict limits:** **≤ 1 level deep**; **≤ ~5 items** (more than ~5 → make a separate menu).
- **Keep openable** even when all child items are unavailable.
- **Never indent menu items** to simulate hierarchy — always use a true submenu.

### 9.5 Toggled Menu Items
Three approved patterns:
1. **Changeable state label:** Single item toggling label based on state (*Show Map* ↔ *Hide Map*). Add an explicit **verb** if ambiguous (*Turn HDR On* / *Turn HDR Off* instead of *HDR On* / *HDR Off*).
2. **Paired items:** Show both items when seeing both states simultaneously helps, disabling the inactive one (e.g., *Take Account Online* / *Take Account Offline*).
3. **Leading checkmark (`✓`):** For active attributes (e.g., `Format > Font` styles). When multiple attributes can be toggled on simultaneously, provide a single **reset item** (e.g., *Plain*) to clear all at once.

### 9.6 In-Game Menus
- Support the **platform's default interaction methods** (touch on iOS/iPadOS, direct & indirect gestures on visionOS).
- Ensure **fonts and tap targets remain legible and easy to hit** when scaling down to mobile screens; resize targets or redesign layout if scaled game menus become cramped.

### 9.7 Platform Layouts (iOS, iPadOS, visionOS)

| Layout (`preferredElementSize`) | Structure | Label Rules | Ideal Use Case | Platforms |
| :--- | :--- | :--- | :--- | :--- |
| **Small** | Top horizontal row of **4 items** above standard vertical list | **Symbol/icon ONLY (no text label)** | Closely related, universally recognizable 4-item action sets (e.g., Bold, Italic, Underline, Strikethrough). | iOS, iPadOS, visionOS |
| **Medium** | Top horizontal row of **3 items** above standard vertical list | **Symbol/icon above short label** | 3 high-frequency key actions (e.g., Notes: Scan, Lock, Pin). | iOS, iPadOS *(not visionOS)* |
| **Large (default)** | Standard vertical list for all items | Full text labels (+ optional icons/shortcuts) | General menus. | iOS, iPadOS, visionOS, macOS |

- **visionOS Specifics:**
  - Supports **Small** and **Large** layouts only.
  - Can open outside window boundaries (like macOS) and be presented from **3D content** via SwiftUI.
  - Place menus **near the content they control** (gaze-before-tap means distant effects get missed).
  - **Breakthrough effects (`presentationBreakthroughEffect(_:)`):** `.automatic` resolves to **`.subtle`** (recommended default — preserves depth/context while staying legible). Reserve **`.prominent`** for critical full-scene visibility (can cause discomfort); use **`.none`** only when full 3D occlusion is intentional (e.g., obstacle puzzle games).

### 9.8 Developer APIs
- **SwiftUI:** `Menu`, `View.presentationBreakthroughEffect(_:)`, `BreakthroughEffect` (`.automatic`, `.subtle`, `.prominent`, `.none`)
- **UIKit:** `UIMenu.preferredElementSize`, *Menus and shortcuts*
- **AppKit:** *Menus*

---

## 10. Context Menus (`context-menus`)

> *A context menu provides access to functionality that’s directly related to an item, without cluttering the interface.*

### 10.1 Activation Gestures
- **iOS / iPadOS:** Touch and hold (long press); iPadOS also supports Control-click and Magic Trackpad secondary click.
- **macOS:** Control-click or Magic Trackpad / mouse secondary click (also called a *contextual menu*).
- **visionOS:** Pinch and hold.
- **watchOS:** ❌ Not supported.

### 10.2 Best Practices & Strict Rules
1. **Hyper-relevant commands only:** Include only commands likely needed for the **specific selected item** (e.g., Mail inbox item: Reply, Move — NOT edit message content, manage mailboxes, or filter).
2. **Short & scannable:** Keep item count small; avoid scrolling.
3. **Consistent support app-wide:** If some items have context menus and similar ones don't, users assume something is broken.
4. **Never context-menu-only:** Because context menus are hidden by default, **every command in a context menu MUST also be accessible in the main UI** (iOS/iPadOS toolbars; macOS menu bar).
5. **Submenus:** Maximum **1 level deep**, with intuitive titles that predict contents.
6. **HIDE unavailable items — do NOT dim them:** Unlike menu bar menus, context menus show *only* applicable commands.
   - **Sole macOS exception:** `Cut`, `Copy`, and `Paste` may appear dimmed/unavailable when inapplicable.
7. **Proximity-based ordering (top or bottom):** Users scan starting nearest their finger/pointer. If the menu opens **above** the target rather than below, reverse item order so most frequent items stay closest to the trigger point.
8. **NEVER display keyboard shortcuts** in context menus (shortcuts belong in main menus; context menus are already shortcuts).
9. **Separators:** Aim for **≤ ~3 groups**.
10. **Destructive items (iOS, iPadOS, visionOS):** Place at the **very end** of the menu and mark with **`.destructive`** (`UIMenuElement.Attributes.destructive`) so the system renders them in **red text**.
11. **Titles:** Seldom used. Include a title **only** if it clarifies scope/effect (e.g., multi-select Mail Mark button showing count of selected messages).
12. **Icons:** Use standard system icons consistently (Copy, Share, Delete, etc.).

### 10.3 Platform-Specific Rules
- **iOS & iPadOS:**
  - **Mutually exclusive with Edit menus:** Provide **either a context menu OR an edit menu** on an item — **never both** (confuses users and gesture disambiguation).
  - **iPadOS object creation:** Consider supporting context menus on empty space between items to create new objects (e.g., Files creating a new folder via long-press / secondary-click in empty area).
  - **Graphical previews:** Context menus can show a condensed preview of the target content (tappable to open or draggable). Always **adjust the preview's clipping path** (`UIContextMenuInteractionDelegate`) to match the preview's exact rounded-corner contours so shape doesn't jump during the emerge/dim animation.
- **visionOS:**
  - Consider a context menu **instead of a panel or inspector window** to keep spatial environments uncluttered.
  - **Height limit:** Never let a context menu exceed the **height of its window** (avoids obscuring top Share menu or bottom window-management controls). Tailor length to task profile (specialist tools vs. quick actions).

### 10.4 Developer APIs
- **SwiftUI:** `View.contextMenu(menuItems:)`
- **UIKit:** `UIContextMenuInteraction`, `UIContextMenuInteractionDelegate`, `UIMenuElement.Attributes.destructive`
- **AppKit:** `NSMenu.popUpContextMenu(_:with:for:)`

---

## 11. Edit Menus (`edit-menus`)

> *An edit menu lets people make changes to selected content in the current view, in addition to offering related commands like Copy, Select, Translate, and Look Up.*

### 11.1 Scope & Automatic Data Detection
- Applies to text, images, files, contact cards, charts, map locations, and other selectable objects.
- On **iOS, iPadOS, and visionOS**, the system **automatically detects data types** and injects contextual actions (e.g., selecting an address adds *Get directions*).

### 11.2 Platform Presentation & Interaction Styles

| Platform | Activation | Visual Presentation |
| :--- | :--- | :--- |
| **iOS** | Touch and hold, or double-tap selection | Compact **horizontal bar** with trailing **chevron** that expands into a vertical **context menu**. |
| **iPadOS** | Touch vs. Keyboard/Pointer | **Adaptive:** Compact **horizontal bar** for Multi-Touch; opens directly as a **vertical context menu** when triggered via keyboard or pointing device. |
| **macOS** | Secondary click / Control-click or Menu Bar | Editing commands in a **context menu** during editing tasks + standard **`Edit` menu** in the menu bar. |
| **visionOS** | Pinch and hold | Compact **horizontal bar** or **context menu**. |
| **tvOS / watchOS** | ❌ Not supported | Editing is rare; no system edit menu. |

### 11.3 Best Practices & Rules
1. **Prefer system-provided edit menu** (`UIResponderStandardEditActions`); never rebuild redundant custom edit menus.
2. **Respect standard reveal gestures** — never force custom gestures for standard editing tasks.
3. **Contextual relevance:** Remove or dim inapplicable items (no Copy/Cut without selection; no Paste when pasteboard is empty).
4. **Custom command placement & labeling:** Place custom commands **adjacent to related system commands** (e.g., custom formatting after system format commands). Keep custom commands few and use short verb/verb-phrase labels.
5. **Allow copying noneditable content text:** Let users select and copy static content (captions, status text), **but NOT control labels**.
6. **Support Undo and Redo:** Edit menus execute immediately without confirmation dialogs, so undo/redo is essential for recovery.
7. **Avoid redundant UI controls** duplicating edit menu actions / keyboard shortcuts.
8. **Distinguish deletion semantics:** `Delete` removes without touching the pasteboard (Delete key equivalent); `Cut` copies to pasteboard before deleting.
9. **iOS / iPadOS dual-style & positioning:**
   - Ensure menu works cleanly in both horizontal (touch) and vertical (pointer/keyboard) styles.
   - Default placement is above or below the insertion point/selection with a **visual pointer indicator** (shape/pointer cannot be customized, **but position can be adjusted** to avoid covering important UI/content).

### 11.4 Developer APIs
- **UIKit:** `UIEditMenuInteraction`, `UIResponderStandardEditActions`
- **AppKit:** `NSMenu`

---

## 12. Buttons (`buttons`)

> *A button initiates an instantaneous action.*

### 12.1 Three Core Attributes
1. **Style:** Visual hierarchy via size, color, and shape.
2. **Content:** Symbol/icon, text label, or both.
3. **Role:** Semantic meaning affecting appearance and keyboard confirmation.

### 12.2 Universal Ergonomics, Style, Content & Role Rules
- **Hit Region Minimums:**
  - General platforms: **≥ 44 × 44 pt**.
  - **visionOS:** **≥ 60 × 60 pt** (centers **≥ 60 pt** apart; if button ≥ 60 pt, add **4 pt padding** around it to prevent hover-effect overlap).
- **Press state:** Custom buttons **must always** include a press state.
- **Visual Hierarchy (Prominent Style):**
  - Use a prominent (accent-tinted background) button style for the **most likely action** in a view.
  - Limit to **1–2 prominent buttons per view** (more increases cognitive load).
  - **Use style — NOT size — to distinguish the preferred choice** among sibling options; keep peer buttons the **same size** to show they form a coherent choice set.
- **Liquid Glass Color Rule:** If content layer is bright/colorful, prefer **default monochromatic button labels** rather than matching background colors.
- **Content & Labeling:**
  - Use familiar SF Symbols for standard actions (e.g., `square.and.arrow.up` for Share).
  - Use **short text labels** when clearer than an icon: **title-style capitalization**, starting with a **verb** (e.g., *Add to Cart*).
  - **Tooltips (macOS & visionOS):** System displays a tooltip on hover/gaze dwell. Text-labeled buttons generally don't need tooltips on visionOS.
- **Four System Roles:**

| Role | Semantic Meaning | Visual & Keyboard Behavior | Strict Rules |
| :--- | :--- | :--- | :--- |
| **Normal** | Standard action, no special meaning | Default button style | — |
| **Primary** | Default / most likely choice | App **accent color**; responds to **Return key**; auto-closes temporary views (sheets, editable views, alerts) on Return | **NEVER assign Primary role to a destructive action**, even if it is the most likely choice (users reflexively press Return / tap prominent buttons without reading). |
| **Cancel** | Aborts current action | Standard / secondary styling | — |
| **Destructive** | Action that can destroy data | **System red** color | Never combine with Primary role. |

### 12.3 Platform-Specific Specifications

#### iOS & iPadOS
- **Inline Activity Indicator:** Configure buttons to show an activity indicator for non-instantaneous actions to save space. Optionally swap to a progressive label (e.g., *Checkout* → `[spinner] Checking out…`). When active, the system displays the spinner on the leading side of the label and **hides the button's image** if present.

#### macOS — Four Unique Native Button Types
1. **Push Buttons (Standard):**
   - Supports text, symbol, icon, image, or text+image; supports tinting and default-button (Return) behavior.
   - **Flexible-height push button (`NSButton.BezelStyle.flexiblePush`):** Use **only** for multi-line (2-line) text or tall icons; matches standard corner radius and content padding.
   - **Trailing ellipsis (`…`):** Append whenever a push button opens another window, view, or app (e.g., `Edit…`).
   - **Spring loading:** Consider supporting Magic Trackpad force-click activation while dragging selected items over the button without dropping them.
2. **Square Buttons / Gradient Buttons (`NSButton.BezelStyle.smallSquare`):**
   - View-adjacent actions (e.g., `+`/`-` row controls beneath a table).
   - **Symbols/icons ONLY — NO text**; can act as push, toggle, or pop-up buttons.
   - **Placement:** Inside or beneath the associated view in the **window body ONLY — NEVER in toolbars or status bars** (use toolbar items there).
   - Prefer SF Symbols; **never add introductory labels**.
3. **Help Buttons:**
   - Circular, fixed-size system `?` button opening context-specific help topic (or top-level help if none applies).
   - **Strict limit:** **≤ 1 help button per window**.
   - **Placement:** **Window body ONLY — NEVER in toolbars or status bars**; **never add introductory text**.
   - **Exact Expected Positions:**

| macOS View Style | Help Button Location |
| :--- | :--- |
| Dialog **with** dismissal buttons (OK / Cancel) | **Lower corner opposite** the dismissal buttons, **vertically aligned** with them |
| Dialog **without** dismissal buttons | Lower-left or lower-right corner |
| Settings window or pane | Lower-left or lower-right corner |

4. **Image Buttons:**
   - Displays image/symbol/icon in window body; configurable as push, toggle, or pop-up button.
   - **Placement:** Window body ONLY — never in toolbars/status bars.
   - **Padding:** Include **~10 px of padding** between image edges and button edges (clickable hit area); generally omit system border (`isBordered = false`).
   - If a label is needed, position it **below** the image button.

#### visionOS — Shapes, Sizes, States, Materials & Audio
- **Three Standard Shapes:**
  - **Icon-only:** `circle`
  - **Text-only:** `roundedRectangle` (preferred in **vertical stacks**) or `capsule` (preferred in **horizontal rows** and **standalone buttons**)
  - **Icon + text:** `capsule`
  - *Eye-tracking rationale:* Prefer **circular or capsule** shapes in general because sharp corners draw the eyes away from the center.
- **Exact Size Availability Matrix:**

| Shape | Mini (28 pt) | Small (32 pt) | Regular (44 pt) | Large (52 pt) | Extra Large (64 pt) |
| :--- | :-: | :-: | :-: | :-: | :-: |
| **Circular** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Capsule (text only)** | ❌ | ✅ | ✅ | ✅ | ❌ |
| **Capsule (text and icon)** | ❌ | ❌ | ✅ | ✅ | ❌ |
| **Rounded rectangle** | ❌ | ✅ | ✅ | ✅ | ❌ |

  *(Avoid displaying Small or Mini buttons in vertical stacks or horizontal rows.)*

- **Four Built-In Interaction States:**
  1. **Idle:** Dark background, light/white icon.
  2. **Hover:** Medium-dark brightened background, white icon (system gaze hover — **custom hover effects are NOT supported** on visionOS buttons).
  3. **Selected (Toggled):** **White background fill + black text/icon.** (**Strict rule:** Never use white fill + black ink for a non-toggled custom button — reserved exclusively for toggled/selected state.)
  4. **Unavailable:** Very dark dimmed background, muted outline.
- **Background Material Rules:**
  - On top of a **glass window** → **`thin` material** (`Material.thin`).
  - **Floating in space** → **`glass` material**.
  - Inside a toolbar, context menu, alert, or ornament → borderless / transparent background allowed because the parent container gives contrast.
- **Audible feedback:** Always use standard controls to inherit system sound feedback (**visionOS has no haptics**).

#### watchOS
- **Inline buttons:** Always rendered as **`capsule`** shape with automatic contrasting material effect.
- **Full-width primary actions:** Prefer full-width buttons for primary actions; if two buttons share a horizontal row, give them **equal height** and use icons or short titles.
- **Vertical stack uniformity:** Use **identical heights** for vertical stacks mixing 1-line and 2-line text buttons.
- **Toolbar corner buttons:** Placed via toolbar in top/bottom corners; system auto-shifts time/title and applies **Liquid Glass** styling. Use for related navigation or contextual secondary actions.

### 12.4 Developer APIs
- **SwiftUI:** `Button`, `ButtonBorderShape` (`.circle`, `.capsule`, `.roundedRectangle`), `Material.thin`
- **UIKit:** `UIButton`
- **AppKit:** `NSButton`, `NSButton.BezelStyle.flexiblePush`, `NSButton.BezelStyle.smallSquare`, `NSButton.isBordered`

---

## 13. Pop-Up Buttons (`pop-up-buttons`)

> *A pop-up button displays a menu of mutually exclusive options.*

### 13.1 Behavior & Best Practices
- Choosing an item closes the menu and **updates the button's content to reflect the current selection**.
- **Strict Scope:** Use for a **flat list of mutually exclusive options or states**.
- **Switch to a Pull-Down Button instead if you need:**
  - A list of commands/actions
  - Multiple simultaneous selections
  - Submenus
- **Useful default:** Specify the most likely option as the default selection before user interaction.
- **Predictability:** Pair with an introductory label or descriptive button label so users can predict options without opening it.
- **Space efficiency:** Ideal when space is constrained and all options don't need simultaneous visibility.
- **`Custom` option:** Include a `Custom` item to avoid cluttering the main UI with rarely used controls; optional explanatory text may appear below the list.

### 13.2 Platform Considerations & APIs
- **iPadOS:** Inside a **popover or modal view**, prefer a pop-up button over a disclosure indicator for selecting among a small, well-defined set of options (avoids extra push navigation to a detail view).
- **iOS, macOS, visionOS:** Supported (no additional platform rules).
- **tvOS, watchOS:** ❌ Not supported.
- **APIs:** `MenuPickerStyle` (SwiftUI), `UIButton.changesSelectionAsPrimaryAction` (UIKit), `NSPopUpButton` (AppKit).

---

## 14. Pull-Down Buttons (`pull-down-buttons`)

> *A pull-down button displays a menu of items or actions that directly relate to the button’s purpose.*

### 14.1 Behavior & Best Practices
- Choosing an item closes the menu and **immediately executes the action** (button label does not become a selected state).
- **Typical patterns:**
  - *Add* button → menu choosing what item type to add.
  - *Sort* button → menu choosing sort attribute.
  - *Back* button → menu jumping to a specific history entry.
- **Never hide all primary view actions inside one pull-down button:** Primary actions must stay directly discoverable.
- **Minimum & Maximum Item Count:**
  - **Minimum: ≥ 3 items** so opening the menu feels worthwhile. For **1–2 items**, use direct buttons or toggles/switches instead.
  - Avoid overly long menus that slow scanning.
- **Menu title:** Omit unless it adds necessary meaning (button label + item labels usually suffice).
- **Destructive actions:** Highlight in **red text** and **require confirmation** — choosing a destructive item presents an **action sheet (iOS)** or **popover (iPadOS)** in a separate screen location requiring deliberate confirmation/cancellation.
- **Item icons:** Display trailing SF Symbols/icons after item labels when they clarify meaning (aligns cleanly at all Dynamic Type scales).

### 14.2 Platform Considerations & APIs
- **iOS & iPadOS:**
  - **Gesture-triggered pull-down:** Can attach a pull-down menu to a gesture (e.g., long-press on Safari Tabs button → *New Tab*, *Close All Tabs*).
  - **`More` (`…`) pull-down button:** Useful in constrained toolbars for secondary items, but weighs compact size against lower discoverability (ellipsis does not predict contents).
- **visionOS:** Supported, **but AVOID placing pull-down buttons in a visionOS bottom toolbar** (can obscure bottom window-management controls and reduces discoverability).
- **macOS:** Supported (`pullsDown`).
- **tvOS, watchOS:** ❌ Not supported.
- **APIs:** `MenuPickerStyle` (SwiftUI), `UIControl.showsMenuAsPrimaryAction` (UIKit), `NSPopUpButton.pullsDown` (AppKit).

---

## 15. Ornaments (`ornaments`)

> *In visionOS, an ornament presents controls and information related to a window, without crowding or obscuring the window’s contents.*
> *(visionOS ONLY; not supported on iOS, iPadOS, macOS, tvOS, or watchOS.)*

### 15.1 Spatial Mechanics
- Floats in a plane **parallel to its associated window** and **slightly in front along the z-axis**.
- **Window-locked:** Moves automatically with the window keeping relative offset; remains stationary while window contents scroll.
- Can attach to **any edge** of a window and host buttons, segmented controls, or custom views.
- System automatically renders visionOS **toolbars**, **tab bars**, and video playback controls as ornaments.

### 15.2 Best Practices & Constraints
1. **Use system toolbars and tab bars first:** Never rebuild standard toolbars or tab bars using custom ornaments (`Toolbars` and `TabView` automatically create them). Reserve custom ornaments for custom persistent controls (e.g., Music Now Playing bar).
2. **Keep visible by default:** Only hide contextually when users immerse in media (watching video, viewing photos).
3. **Visual balance with multiple ornaments:** Constrain the total number of ornaments so windows don't feel visually heavy or complicated; relocate excess controls into the main window.
4. **Width constraint:** Keep ornament width **≤ associated window width** so it never collides with a vertical tab bar or side content.
5. **Borderless buttons:** Because an ornament's default background is **glass material**, buttons placed directly on it can be **borderless**; visionOS automatically applies the gaze hover effect.

### 15.3 Developer API
- **SwiftUI:** `View.ornament(visibility:attachmentAnchor:contentAlignment:ornament:)`

---

## 16. Status Bars (`status-bars`)

> *A status bar appears along the upper edge of the screen and displays information about the device’s current state, like the time, cellular carrier, and battery level.*
> *(iOS and iPadOS ONLY; not supported on macOS, tvOS, visionOS, or watchOS.)*

### 16.1 Best Practices
1. **Obscure content under the status bar:**
   - Default status bar background is **transparent**. Letting unblurred content/controls show through harms legibility and falsely implies underlying controls are tappable.
   - **Recommended solution:** Apply a **scroll edge effect** (`ScrollEdgeEffectStyle` / `UIScrollEdgeEffect`) to place a blurred backdrop behind the status bar.
2. **Temporary hiding for full-screen media:** Hide status bar (and chrome) when viewing full-screen photos/media (e.g., Photos app) for immersion.
3. **NEVER permanently hide the status bar:** Forces users to leave the app to check time, battery, or Wi-Fi. Always provide a simple, discoverable gesture to bring it back (e.g., single tap in Photos).

### 16.2 Developer APIs
- **SwiftUI:** `ScrollEdgeEffectStyle`
- **UIKit:** `UIScrollEdgeEffect`, `UIStatusBarStyle`, `UIViewController.preferredStatusBarStyle`

---

## 17. Path Controls (`path-controls`)

> *A path control shows the file system path of a selected file or folder.*
> *(macOS ONLY; not supported on iOS, iPadOS, tvOS, visionOS, or watchOS.)*

### 17.1 Two Styles (`NSPathControl`)
1. **Standard (Linear Breadcrumb Bar):**
   - Displays root disk → parent folders → selected item (or current folder if nothing is selected), each with icon + name (e.g., Finder `View > Show Path Bar`).
   - **Overflow truncation:** If too long to fit, automatically hides names of intermediate items between the first and last entries.
   - **Editable mode:** Supports **drag-and-drop** of an item onto the control to select it and display its path.
2. **Pop up:**
   - Resembles a pop-up button displaying only the icon + name of the selected item.
   - Clicking opens a menu listing root disk → parent folders → selected item.
   - **Editable mode:** Adds a **`Choose`** command to the menu and also accepts drag-and-drop.

### 17.2 Placement Rule
- **Window body ONLY — NEVER in the window frame** (never inside toolbars or status bars). Even in Finder, the path bar lives at the bottom of the **window body**, not in the status bar.

---

## 18. Tab Views (`tab-views`)

> *A tab view presents multiple mutually exclusive panes of content in the same area, which people can switch between using a tabbed control.*
> *(macOS `NSTabView` and watchOS `TabView`; NOT supported in iOS, iPadOS, tvOS, or visionOS — use a **Segmented control** on iOS/iPadOS.)*

### 18.1 Anatomy & Best Practices (macOS)
- **Anatomy:** Tabbed control centered along the **top edge** of the content area. Can optionally be hidden for programmatic pane switching — when hidden, the pane can be **borderless** (solid or transparent), **bezeled**, or **line-bordered**.
- **Inset margins:** In general, **inset the tab view** with window-body margin on all sides (clean layout + room for non-tab controls; edge-to-edge extension is unusual).
- **Closely related panes only:** Strong visual enclosure implies tabs hold related content.
- **Strict pane isolation:** Controls inside a pane must affect **only content within that same pane**.
- **Tab labels:** Predictable nouns / short noun phrases (or verbs where fitting) in **title-style capitalization**.
- **Maximum 6 tabs:** **Avoid > 6 tabs** (overwhelming & causes layout issues). If ≥ 6 panes are required, consider a **pop-up button** menu or different layout.
- **Prefer tabs over pop-up buttons (when ≤ 6):** Tabs take **1 click** and keep all choices visible simultaneously; pop-up buttons require **2 clicks** and hide options.

### 18.2 watchOS Behavior
- watchOS renders `TabView` using **Page controls** (e.g., vertical page dots beside the Digital Crown, where the enlarged active dot indicates scrolling both within a page and across pages).

### 18.3 Developer APIs
- **SwiftUI:** `TabView` (watchOS)
- **AppKit:** `NSTabView` (macOS)

---

## 19. Page Controls (`page-controls`)

> *A page control displays a row of indicator images, each of which represents a page in a flat list.*
> *(Supported on iOS, iPadOS, tvOS, visionOS, watchOS; NOT supported on macOS.)*

### 19.1 Anatomy & Best Practices
- Displays equidistant indicator dots (solid dot = current page; clipped if overflowing).
- **Flat, ordered lists ONLY:** Never use for hierarchical or nonsequential navigation (use sidebar or split view instead).
- **Placement:** **Horizontally centered near the bottom** of the view/window (except watchOS vertical pagination).
- **Dot count cap:** While technically unbounded, **avoid > ~10 dots** (hard to count at a glance). For > 10 peer pages, switch to a **grid** or non-sequential layout.

### 19.2 Indicator Customization Rules
- APIs: `preferredIndicatorImage` (default for all pages), `setIndicatorImage(_:forPage:)` (specific page).
- **Simple, bold shapes only:** No complex shapes, negative space, text, or inner lines (turn muddy at tiny dot size). Prefer solid SF Symbols (e.g., `location.fill`, `bookmark.fill`).
- **Custom default image:** Only when every page shares that clear concept (e.g., all pages are bookmarks → `bookmark.fill`).
- **Strict limit of ≤ 2 distinct indicator images:** E.g., Weather uses `location.fill` for current location + standard dots for all other cities. **Never** use multiple weather-condition icons (sun/cloud/rain) — looks messy and forces memorization.
- **NEVER apply custom colors to indicator images:** Breaks contrast differentiating the active dot and reduces legibility across backgrounds; let the system color indicators automatically.

### 19.3 Platform-Specific Rules

| Platform | Interaction & Visual Specifications |
| :--- | :--- |
| **iOS & iPadOS** | - **Overflow shrinking:** When pages exceed width, outer indicators progressively shrink (~50%, ~25%) on both ends to signal more pages exist.<br>- **Two interaction modes (`UIPageControl.InteractionState`):**<br>  1. **Tapping (*discrete*):** Tap leading/trailing of active dot for prev/next page (iPadOS pointer can target any specific dot). **Use animated scroll transition.**<br>  2. **Scrubbing (*continuous*):** Touch & drag left/right (drag past ends to jump rapidly to first/last page). **NEVER animate scroll transitions during scrubbing** (causes lag & distracting visual flashes).<br>- **Three Background Styles (`backgroundStyle`):**<br>  - **`automatic`:** Translucent rounded-rect pill appears **only during interaction** (use when page control is secondary nav).<br>  - **`prominent`:** Pill **always visible** (use ONLY when page control is the primary nav control).<br>  - **`minimal`:** **Never shows background** (pure position indicator). **Do NOT enable scrubbing with `minimal`** (no visual scrubbing feedback). |
| **tvOS** | - Use **only on collections of full-screen peer pages**. Avoid extra controls on screen (interferes with focus movement between pages). |
| **visionOS** | - **Display-only (non-interactive):** Shows available pages and active page, but users cannot tap/scrub it. |
| **watchOS** | - **Vertical pagination (preferred over horizontal or deep hierarchies):** Page control sits **next to the Digital Crown**; transitions smoothly between scrolling inside a page and scrolling across pages.<br>- **Horizontal pagination:** Page control sits at the bottom of the screen.<br>- **Single-screen height rule:** Prefer limiting each page to a **single screen height** for glanceability; place variable-height pages judiciously and **after** fixed-height pages. |
| **macOS** | ❌ Not supported. |

### 19.4 Developer APIs
- **SwiftUI:** `PageTabViewStyle`
- **UIKit:** `UIPageControl`, `UIPageControl.InteractionState`, `UIPageControl.backgroundStyle`, `preferredIndicatorImage`, `setIndicatorImage(_:forPage:)`

---

## 20. Master Anti-Patterns & Visual Do/Don't Index

Every explicit prohibition and official HIG visual ❌ Don't / ✅ Do pair across all 16 components:

| Component | ❌ Anti-Pattern (NEVER DO) | ✅ Correct HIG Pattern (DO) |
| :--- | :--- | :--- |
| **Tab bars** | Using a tab bar to trigger actions on the current view | Use a **toolbar** for actions; tab bars are strictly for section navigation |
| **Tab bars** | Hiding the tab bar during normal push navigation | Keep tab bar visible (only modals may cover it) |
| **Tab bars** | Disabling or hiding a tab when its content is empty | Keep tab enabled; display an empty-state explanation inside |
| **Tab bars** | Letting default tabs spill into a `More` overflow tab | Keep ≤ 5 default tabs or adopt `.sidebarAdaptable` |
| **Tab bars** | Coloring tab labels similarly to bright content backgrounds | Use monochromatic tab bar or high-contrast accent color |
| **Sidebars** | Stopping hero/banner imagery abruptly at the sidebar's edge *(Visual ❌)* | Mirror, blur & extend content under the Liquid Glass sidebar via `backgroundExtensionEffect()` *(Visual ✅)* |
| **Sidebars** | Nesting > 2 hierarchy levels inside a sidebar | Add a middle content-list column (3-column split view) |
| **Sidebars** | Hiding the sidebar by default on launch | Keep visible by default; allow user hiding via platform gesture/menu |
| **Sidebars** | Putting critical info/actions at the bottom of a macOS sidebar | Keep critical items near top (bottom edges get pushed offscreen) |
| **Sidebars** | Letting a visionOS sidebar inside a tab switch active tabs | Sidebar selections navigate only within the currently active tab |
| **Toolbars** | Putting text label "Back" or "Close" inside Back/Close button (`[< Back]`) *(Visual ❌)* | Use standard circular symbol-only Back (`[<]`) / Close buttons *(Visual ✅)* |
| **Toolbars** | Using text labels for Filter, Delete, New toolbar actions *(Visual ❌)* | Use recognizable SF Symbols (reserve text for concepts like *Edit*) *(Visual ✅)* |
| **Toolbars** | Using circle-outlined/bordered SF Symbols inside toolbar groups *(Visual ❌)* | Use borderless SF Symbols (Liquid Glass container provides outline/hover) *(Visual ✅)* |
| **Toolbars** | Grouping Back/Forward with tools on the trailing edge *(Visual ❌)* | Separate navigation (leading edge) from tools/More (trailing edge) *(Visual ✅)* |
| **Toolbars** | Grouping a text-labeled button (`Edit`) in the same pill as a symbol button (`Share`) *(Visual ❌)* | Separate them into distinct sections using `fixedSpace` *(Visual ✅)* |
| **Toolbars** | Adding > 3 toolbar groups, > 1 `.prominent` action, or manual overflow menus | ≤ 3 groups, max 1 trailing `.prominent` action, rely on system overflow |
| **Toolbars** | Titling a window with the app's name or > 15-character title | Concise < 15-char view title (or omit if redundant in single window) |
| **Toolbars** | Exposing a macOS toolbar command that is missing from the menu bar | Mirror every toolbar item in the menu bar |
| **Toolbars** | Creating a vertical toolbar or toolbar pull-down menu in visionOS | Keep visionOS toolbars horizontal at bottom; avoid bottom pull-downs |
| **Search fields** | Defaulting scope bar to the narrowest scope | Default to the broader scope and let users refine |
| **Search fields** | Auto-focusing dedicated search field on iPad when only virtual keyboard exists | Leave unfocused so software keyboard doesn't cover discovery UI |
| **The menu bar** | Hiding unavailable items in menu bar menus | Always keep the exact item set visible; **dim** unavailable items |
| **The menu bar** | Putting file paths in `Open Recent`, naming `Delete` as `Erase`/`Clear`, or using `Zoom` for full screen | Filenames only; always `Delete`; use `View > Enter/Exit Full Screen` |
| **The menu bar** | Making a dynamic (Option-key) menu item the sole way to perform a task, or requiring ≥ 2 modifiers | Single modifier key only; always provide discoverable non-dynamic path |
| **The menu bar** | Listing panels/modals in Window menu's open-window list | List only document/app windows alphabetically |
| **The menu bar** | Presenting a popover from a macOS menu bar extra (when a menu suffices) or relying on it always being visible | Present a menu; let users opt in via Settings; mirror in Dock menu |
| **Menus** | Adding unrelated icons to menu items (e.g., random icons on days of the week) *(Visual ❌)* | Omit icons when no clear semantic icon exists *(Visual ✅)* |
| **Menus** | Mixing icon and non-icon items within the same separator group | All items in a group have icons, or none do |
| **Menus** | Indenting menu items to fake hierarchy, nesting > 1 submenu level, or making empty/disabled menus unopenable | Use 1-level submenus (≤ ~5 items); keep menus/submenus openable when all items are disabled |
| **Context menus** | Dimming unavailable items (outside macOS Cut/Copy/Paste) or displaying keyboard shortcuts | **Hide** inapplicable items; show keyboard shortcuts only in main menus |
| **Context menus** | Providing BOTH a context menu and an edit menu on the same iOS/iPadOS item | Choose one or the other |
| **Context menus** | Putting exclusive functionality only in context menus | Duplicate every context-menu command in main UI (toolbars / menu bar) |
| **Buttons** | Assigning the **Primary** role (Return key / accent fill) to a **Destructive** action | Keep Primary strictly for safe nondestructive actions; use red Destructive role |
| **Buttons** | Differentiating primary vs. secondary sibling buttons by **size** instead of **style** | Keep peer buttons identical size; distinguish via prominent vs. standard style |
| **Buttons** | Placing > 2 prominent buttons in a view, or omitting press states on custom buttons | Max 1–2 prominent buttons per view; always implement press state |
| **Buttons** | Placing macOS Square, Help, or Image buttons in a toolbar/status bar, or > 1 Help button per window | Window body only (use toolbar items in toolbars); max 1 Help button per window |
| **Buttons** | Styling a non-toggled custom visionOS button with white fill + black ink, or adding custom hover effects | White fill + black ink is reserved exclusively for selected/toggled state; rely on system hover |
| **Pull-down buttons** | Putting only 1–2 items in a pull-down menu, or hiding all view actions inside one pull-down | ≥ 3 items (use buttons/toggles for 1–2); keep primary actions visible |
| **Ornaments** | Making a visionOS ornament wider than its window, or rebuilding standard toolbars/tab bars as custom ornaments | Keep width ≤ window width; use system `Toolbars` / `TabView` |
| **Status bars** | Permanently hiding the status bar, or letting unblurred interactive controls show behind it | Always provide easy restore gesture; obscure content beneath with `ScrollEdgeEffectStyle` |
| **Path controls** | Placing `NSPathControl` in a macOS toolbar or status bar | Place inside the window body only |
| **Tab views** | Putting > 6 tabs in an `NSTabView` or letting controls in one pane affect another pane | Max 6 tabs; keep panes strictly isolated (on iOS/iPadOS use Segmented control) |
| **Page controls** | Using > 2 indicator icon types (e.g., mixed weather symbols) *(Visual ❌)*, coloring indicators, or animating transitions during scrubbing | Max 2 indicator shapes (e.g., `location.fill` + dots) *(Visual ✅)*; system colors only; animate on tap only; never enable scrubbing with `.minimal` background |
