# Apple Human Interface Guidelines — Reference Report 11: Translating Apple HIG into Responsive Web Apps & Hybrid Multi-Platform Apps (Web, iOS, Android, macOS, Windows)

> **Scope & Provenance:** Synthesizes Apple's official WebKit/Safari web-app guidance (`webkit.org`, `developer.apple.com` — including Safari 26 / Liquid Glass edge-to-edge rendering, viewport safe areas, CSS system typography, media queries, and WebView/PWA ergonomics) with Apple's live 2025–2026 Human Interface Guidelines (cross-verified token-for-token against `01-principles-and-platforms.md` through `09-motion-a11y-genai-system.md` in this series).
>
> **Target Runtimes:** Modern responsive Web Apps / PWAs (Safari, Chrome, Firefox, Edge), Mobile Hybrid Shells (Capacitor / `WKWebView` on iOS & Android WebView / API 35+ Edge-to-Edge), and Desktop Hybrid Shells (Electron / Tauri on macOS & Windows).

---

## Table of Contents

1. [The Core Principle: Unified Design Language, Adaptive Form Factor (Not Clone-UI)](#1-the-core-principle-unified-design-language-adaptive-form-factor-not-clone-ui)
   - [1.1 Size-Class + Input-Modality First (Never User-Agent Sniffing)](#11-size-class--input-modality-first-never-user-agent-sniffing)
   - [1.2 Mapping Apple's Four Size Classes & Input Modalities to Web CSS](#12-mapping-apples-four-size-classes--input-modalities-to-web-css)
   - [1.3 Handling Hybrid Devices (iPad + Trackpad, Touch-Display Mac, Foldables)](#13-handling-hybrid-devices-ipad--trackpad-touch-display-mac-foldables)
2. [Complete Form-Factor Adaptation Matrix (Mobile Touch vs. Tablet Hybrid vs. Desktop Pointer+Keyboard)](#2-complete-form-factor-adaptation-matrix-mobile-touch-vs-tablet-hybrid-vs-desktop-pointerkeyboard)
   - [2.1 Typography Baseline, Scaling & Reflow Rules](#21-typography-baseline-scaling--reflow-rules)
   - [2.2 Hit Targets, Spacing & Touch-Display Hybrid Ergonomics](#22-hit-targets-spacing--touch-display-hybrid-ergonomics)
   - [2.3 Navigation Chrome Morphing (Tab Bar ↔ Top Tabs ↔ Split View Sidebar + Inspector)](#23-navigation-chrome-morphing-tab-bar--top-tabs--split-view-sidebar--inspector)
   - [2.4 Toolbars, Actions, Menus & Keyboard Acceleration](#24-toolbars-actions-menus--keyboard-acceleration)
   - [2.5 Presentation & Modality Morphing (Sheets, Popovers, Action Sheets, Alerts, Inspectors)](#25-presentation--modality-morphing-sheets-popovers-action-sheets-alerts-inspectors)
   - [2.6 Lists, Tables & Input Controls Morphing](#26-lists-tables--input-controls-morphing)
3. [CSS / Web Token Architecture Mapped Directly to Apple HIG](#3-css--web-token-architecture-mapped-directly-to-apple-hig)
   - [3.1 Unified System Colors (All 12 × 4 Variants) & System Grays (All 6 × 4 Variants)](#31-unified-system-colors-all-12--4-variants--system-grays-all-6--4-variants)
   - [3.2 Semantic Surface Hierarchy (Standard vs. Grouped, Base vs. Elevated Dark Mode, Labels, Fills, Separators)](#32-semantic-surface-hierarchy-standard-vs-grouped-base-vs-elevated-dark-mode-labels-fills-separators)
   - [3.3 Typography Scale, System Font Stacks & Exact SF Pro Tracking Tokens](#33-typography-scale-system-font-stacks--exact-sf-pro-tracking-tokens)
   - [3.4 Concentric Corner Radius Formula in CSS](#34-concentric-corner-radius-formula-in-css)
   - [3.5 Liquid Glass Functional-Layer CSS Architecture, Scroll Edge Effects & Accessibility Fallbacks](#35-liquid-glass-functional-layer-css-architecture-scroll-edge-effects--accessibility-fallbacks)
4. [WebKit, Safari 26 & Hybrid Shell (iOS / Android / macOS / Web) Engineering Rules](#4-webkit-safari-26--hybrid-shell-ios--android--macos--web-engineering-rules)
   - [4.1 Viewport, Safe Areas, Dynamic Height & Touch Ergonomics](#41-viewport-safe-areas-dynamic-height--touch-ergonomics)
   - [4.2 Safari 26 & Liquid Glass Web Compatibility Rules](#42-safari-26--liquid-glass-web-compatibility-rules)
   - [4.3 PWA / Standalone Web App Rules](#43-pwa--standalone-web-app-rules)
   - [4.4 Desktop Hybrid Shell Rules (Electron / Tauri — macOS & Windows)](#44-desktop-hybrid-shell-rules-electron--tauri--macos--windows)
   - [4.5 Mobile Hybrid Shell Rules (Capacitor / WebView — iOS & Android 15+)](#45-mobile-hybrid-shell-rules-capacitor--webview--ios--android-15)
5. [Cross-Platform Cohesion vs. Platform Respect Checklist](#5-cross-platform-cohesion-vs-platform-respect-checklist)
   - [5.1 What Stays 100% Invariant Across All Platforms](#51-what-stays-100-invariant-across-all-platforms)
   - [5.2 What Must Adapt Per Platform & Modality](#52-what-must-adapt-per-platform--modality)
   - [5.3 Mandatory Multi-Platform QA & Accessibility Verification Matrix](#53-mandatory-multi-platform-qa--accessibility-verification-matrix)

---

## 1. The Core Principle: Unified Design Language, Adaptive Form Factor (Not Clone-UI)

Apple's HIG does not publish a standalone "Web App HIG," yet its **Flexibility** principle (*"Approach every platform with intention; preserve a person's context; consider a variety of input methods"*, `01-principles-and-platforms.md`) and **Liquid Glass** unification (WWDC25/26) establish the exact blueprint for cross-platform web and hybrid apps:

> **One Design Language, Zero Clone-UI:** Your app must look, read, and behave like **one unmistakable product** across mobile web, desktop web, iOS, Android, macOS, and Windows—sharing identical color semantics, surface elevation rules, typographic hierarchy, copywriting voice, and two-layer material discipline—while **morphing its geometry, navigation chrome, presentation containers, density, and input ergonomics** to match the user's current **available space (size class)** and **input modality (touch vs. pointer+keyboard)**.

Two failure modes violate this principle:
1. **Desktop-shrunk-onto-mobile ("Desktop Clone"):** Tiny `13px` text, `28px` buttons, hover-only actions, multi-column sidebars cramming a `390px` screen, and `<16px` inputs triggering iOS Safari zoom.
2. **Mobile-blown-up-onto-desktop ("Mobile Clone"):** Giant `44px` full-width cards on a 27″ monitor, bottom tab bars stranded at the bottom edge of a `1440px` desktop window, missing keyboard shortcuts/context menus, and full-screen sheets where a crisp `320px` anchored popover belongs.

---

### 1.1 Size-Class + Input-Modality First (Never User-Agent Sniffing)

In the **September 9, 2026** HIG `layout` update (`03-layout-spacing-geometry.md` §4.1), Apple removed static device-dimension tables entirely and mandated **size-class-first, fluid-resizing design**—because resizable iPadOS windows, Stage Manager, iPhone Mirroring on macOS, Display Zoom, and foldable phones mean **device identity no longer predicts viewport geometry**.

Translate that rule directly to the web:
- **NEVER branch UI layout on `navigator.userAgent` or `isMobile` / `isIOS` booleans.** (Reserve OS detection strictly for *platform-convention micro-details*: `⌘` vs. `Ctrl` keycap labels, macOS traffic-light titlebar inset, or Capacitor native bridge calls.)
- **ALWAYS drive layout from two orthogonal axes:**
  1. **Geometry Axis (Size Class):** Viewport width/height *and* CSS Container Queries (`@container`) for split-view panes.
  2. **Modality Axis (Input Capability):** CSS Interaction Media Features (`pointer`, `any-pointer`, `hover`, `any-hover`).

---

### 1.2 Mapping Apple's Four Size Classes & Input Modalities to Web CSS

Apple's HIG defines four size-class combinations (`03-layout-spacing-geometry.md` §2.2). Below is their exact, zero-ambiguity CSS translation:

| Apple HIG Size Class | Typical Real-World Contexts | CSS Viewport / Container Equivalent | Primary Layout Response |
| :--- | :--- | :--- | :--- |
| **`Compact × Regular`** *(Narrow & Tall)* | Portrait phones (`360–440px`), narrow iPad Slide Over / Split View pane, narrow desktop browser window (`< 768px`) | `(max-width: 767px) and (min-height: 500px)` | Single-column stack; bottom floating Tab Bar (`≤ 5` tabs); bottom detent Sheets; `insetGrouped` rows; full-width controls. |
| **`Compact × Compact`** *(Narrow & Short)* | Landscape standard iPhones, quarter-screen iPad window, tiny desktop utility window | `(max-width: 767px) and (max-height: 499px)` | Compact vertical header; compact inline tab bar (icon beside label, reduced height); collapse non-essential chrome; avoid tall modals. |
| **`Regular × Compact`** *(Wide & Short)* | Landscape Plus/Pro Max phones (`~844–956px × 390–440px`), wide-short iPad/desktop split window | `(min-width: 768px) and (max-height: 499px)` | 2-column split view permitted; keep top bars slim (`44–48px`); horizontal icon+label tabs; never pin thick vertical toolbars top AND bottom. |
| **`Regular × Regular`** *(Wide & Tall)* | Full-screen iPads (`≥ 744px`), large windowed iPad apps, laptops, desktops | `(min-width: 768px) and (min-height: 500px)` *(3-column + Inspector at `≥ 1180px`)* | Leading collapsible Liquid Glass Sidebar (`NavigationSplitView` 2-col or 3-col) OR top floating Tab Bar; anchored Popovers; trailing Inspector pane; multi-column tables. |

#### Exact Input-Modality Tier Matrix (CSS Media Queries)

| Web App Tier | CSS Media Query Signature | Target Environments | Ergonomic Density & Target Profile |
| :--- | :--- | :--- | :--- |
| **Tier 1: Compact Touch (Mobile)** | `(max-width: 767px)` *(and/or `(pointer: coarse)`)* | iPhone, Android phones, narrow mobile PWAs, Capacitor mobile apps | `17px` body (`11px` floor), `≥ 44×44px` hit targets, `≥ 16px` inputs, bottom floating Tab Bar, bottom Sheets, swipe actions, touch-active feedback. |
| **Tier 2: Regular Touch / Hybrid (Tablet)** | `(min-width: 768px) and (pointer: coarse)` *(or `(any-pointer: coarse) and (any-pointer: fine)`)* | iPad (touch, Apple Pencil, Magic Keyboard+Trackpad), Android tablets, 2-in-1 touch laptops | `16–17px` comfortable reading body, `44×44px` touch targets (preserved even when pointer attaches), top Tab Bar ↔ Sidebar-adaptable Split View, Popovers, hover lift effects when `(any-hover: hover)` matches. |
| **Tier 3: Regular Pointer + Keyboard (Desktop)** | `(min-width: 768px) and (pointer: fine) and (hover: hover)` | macOS / Windows / Linux desktop web, Electron, Tauri | `13–14px` dense app chrome (`15–17px` long-form reading canvas; `10–11px` floor), `28–32px` standard controls (`20px` absolute floor), Sidebar + Split View + Inspector, right-click Context Menus, Hover-revealed secondary actions, full keyboard shortcuts & Command Palette / Menu Bar. |

```css
/* Canonical Size-Class + Modality Architecture (no UA sniffing) */
:root {
  /* Default baseline: Mobile-first / Coarse Touch safe */
  --hit-min: 44px;
  --hit-floor: 28px;
  --control-height: 44px;
  --row-min-height: 44px;
  --gap-bezeled: 12px;
  --gap-borderless: 24px;
  --font-size-body: 1.0625rem; /* 17px at 16px root */
  --font-size-floor: 0.6875rem; /* 11px */
}

/* Regular Pointer + Keyboard (Desktop Web / Electron / Tauri) */
@media (min-width: 768px) and (pointer: fine) and (hover: hover) {
  :root {
    --hit-min: 28px;          /* macOS HIG default control size */
    --hit-floor: 20px;        /* macOS HIG absolute minimum */
    --control-height: 30px;   /* 28–32px desktop chrome sweet spot */
    --row-min-height: 32px;   /* Compact sidebar / table rows */
    --font-size-body: 0.875rem; /* 14px web app body (13px for native-dense macOS shells) */
    --font-size-floor: 0.625rem; /* 10px macOS HIG floor */
  }
}

/* Hybrid Pointer-Primary with Secondary Touch (Touch-display Mac / 2-in-1 Laptop) */
/* Per Oct 2026 macOS HIG: keep resting density pointer-optimized; expand touch target invisibly */
@media (min-width: 768px) and (pointer: fine) and (any-pointer: coarse) {
  .interactive-target {
    position: relative;
  }
  .interactive-target::after {
    content: "";
    position: absolute;
    inset: min(0px, calc((100% - 40px) / 2)); /* Invisible touch-slop expansion without bloating visual chrome */
  }
}
```

---

### 1.3 Handling Hybrid Devices (iPad + Trackpad, Touch-Display Mac, Foldables)

1. **Dynamic Modality Switching (Last-Used Input):** An iPad user switches seamlessly between finger, Apple Pencil, and Magic Keyboard trackpad; a Windows/Mac touch-display user reaches up for a brief tap.
   - **Rule:** Gate hover-only reveals strictly behind `@media (hover: hover)`—**never hide a critical action behind hover** unless an always-accessible touch path (overflow `⋯` menu, swipe action, or long-press context menu) exists.
   - **macOS Touch-Display Rule (Oct 28, 2026 HIG, `01-principles-and-platforms.md` §4.3):** On touch-enabled desktop machines, **keep resting control size and information density unchanged** for pointer/keyboard productivity, while expanding tap hit areas (or momentarily expanding controls/sliders on `pointerType === 'touch'`) during brief touch interactions.
2. **Container Queries Over Viewport Breakpoints for Split Views:** When a detail pane inside a 3-column desktop split view narrows to `420px`, its internal cards/forms must reflow via `@container main-pane (max-width: 520px)`—mirroring Apple's rule that layout responds to *the container's actual size class*, not the screen's physical size.
3. **Feature Parity Invariant (`03-layout-spacing-geometry.md` §2.2):** **Never delete features in compact size classes.** Relocate them: convert a Sidebar ↔ Tab Bar, collapse secondary toolbar controls into a trailing `⋯` More menu, or move an Inspector pane into a Sheet.

---

## 2. Complete Form-Factor Adaptation Matrix (Mobile Touch vs. Tablet Hybrid vs. Desktop Pointer+Keyboard)

### 2.1 Typography Baseline, Scaling & Reflow Rules

Grounded in `02-typography-writing-rtl.md` (Tables 1, 6, 15, 26, 29) and WebKit/Safari ergonomics:

| Dimension | Compact Touch (Mobile Web / iOS / Android) | Regular Touch (Tablet / iPad Hybrid) | Regular Pointer (Desktop Web / macOS / Windows) |
| :--- | :--- | :--- | :--- |
| **Default Body Size** | **`17px`** (`1.0625rem`) — matches iOS HIG Large default (`17 pt`, leading `22 pt`) | **`16–17px`** (`1rem–1.0625rem`) — calibrated for ~3 ft viewing distance | **`13–14px`** (`0.8125–0.875rem`) for dense app chrome (macOS HIG = `13 pt / 16 pt` leading); **`15–17px`** for long-form reading/prose canvases |
| **Absolute Minimum Size Floor** | **`11px`** (iOS HIG `Caption 2` = `11 pt / 13 pt`) | **`11px`** | **`10px`** (macOS HIG `Footnote`/`Caption` = `10 pt / 13 pt`); **`11px`** recommended web floor |
| **Form Input Font Size (`<input>`, `<textarea>`, `<select>`)** | **`≥ 16px` MANDATORY** — prevents iOS Safari automatic viewport zoom on focus! | **`≥ 16px` MANDATORY** on iPadOS Safari/WebKit | `13–14px` safe (no auto-zoom on desktop browsers) |
| **Large Title / Page Header** | **`34px / 41px`** (iOS Large Title, Bold/Regular) — collapses smoothly on scroll to inline `17px` Semibold toolbar title | **`28–34px`** (Title 1 / Large Title) | **`22–26px`** (macOS `Large Title` `26/32`, `Title 1` `22/26`) |
| **Allowed Font Weights** | **Prefer `400` (Regular), `500` (Medium), `600` (Semibold), `700` (Bold).** **AVOID `100–300` (Ultralight / Thin / Light)** at small sizes (`02-typography-writing-rtl.md` §1.1). | Same | Same |
| **Leading Rule (3+ Lines)** | **Never use tight leading** (`< 1.25`) on blocks of 3+ lines (`02-typography-writing-rtl.md` §1.3). Target `~1.30–1.45` for body prose. | Same | Target `~1.25–1.35` for UI chrome; `1.45–1.6` for long-form reading columns (`readableContentGuide` max `60–75ch`). |
| **Dynamic Type / 200% Zoom** | Support **≥ 200% text scaling** (`02-typography-writing-rtl.md` §1.5, `09-motion-a11y-genai-system.md` §3.1). Use `rem` for text & container min-heights (never fixed `px` height on text rows!). Reflow inline rows → vertical stacks when enlarged; reduce grid column count; never clip (`overflow: hidden` + fixed height). | Same | Respect browser zoom (`Ctrl/⌘ +`) up to 200% without horizontal scrollbars or overlapping chrome. |
| **Numeric Alignment** | Always apply `font-variant-numeric: tabular-nums;` on counters, timers, badges, prices, timestamps, and table columns (`Font.monospacedDigit()` equivalent). | Same | Same |
| **iOS Dynamic Type Hook** | Optional progressive enhancement for iOS Safari / `WKWebView`: `html { font: -apple-system-body; }` lets `1rem` track iOS *Settings → Display & Text Size* dynamically (test carefully: desktop Safari resolves this to `13px`, iOS to `17px` at default Large!). | Same | Standard `:root { font-size: 16px; }` + responsive semantic scale tokens. |

---

### 2.2 Hit Targets, Spacing & Touch-Display Hybrid Ergonomics

Grounded in `03-layout-spacing-geometry.md` §5.1–5.2 and `09-motion-a11y-genai-system.md` §3.3:

| Dimension | Compact Touch (Mobile) | Regular Touch (Tablet) | Regular Pointer (Desktop) |
| :--- | :--- | :--- | :--- |
| **Default Hit Target** | **`44 × 44px`** (iOS/iPadOS/watchOS HIG mandatory target) | **`44 × 44px`** (preserve even when pointer connects) | **`28 × 28px` to `32 × 32px`** (macOS HIG default = `28 × 28 pt`) |
| **Absolute Minimum Hit Target** | **`28 × 28px`** (only for low-frequency secondary controls; never primary actions) | **`28 × 28px`** | **`20 × 20px`** (macOS HIG absolute minimum) |
| **Padding Around Bezeled Controls** | **`~12px`** (`03-layout-spacing-geometry.md` §5.2) | **`~12px`** | **`8–12px`** (`~10px` internal padding on macOS image buttons) |
| **Padding Around Borderless Controls** | **`~24px`** around visible edges (`03-layout-spacing-geometry.md` §5.2) | **`~24px`** | **`12–16px`** (pointer precision allows tighter spacing) |
| **Thumb Reachability Zone** | Place primary navigation & frequent actions in **bottom & middle** thirds (`01-principles-and-platforms.md` §4.1); support **swipe-from-leading-edge** to go back & **row swipe actions**. | Balance bottom/side reach and top toolbar comfort. | Top-leading/top-trailing toolbars & sidebars. **CRITICAL macOS Rule (`03-layout-spacing-geometry.md` §7.2): Never put critical controls at the bottom edge of a desktop window** (users often drag windows partly below the screen bottom). |
| **Touch-Display Desktop Hybrid** | N/A | Dual-mode touch + pointer | Keep resting pointer density (`28–32px`); expand invisible hit-slop (`≥ 40–44px`) and slightly enlarge active sliders/toggles when `PointerEvent.pointerType === 'touch'`. |

---

### 2.3 Navigation Chrome Morphing (Tab Bar ↔ Top Tabs ↔ Split View Sidebar + Inspector)

Grounded in `03-layout-spacing-geometry.md` §10 and `06-navigation-chrome-menus.md` §4–5:

| Aspect | Compact Touch (`< 768px`) | Regular Touch (Tablet `768–1179px`) | Regular Pointer (Desktop `≥ 768px` / `≥ 1180px`) |
| :--- | :--- | :--- | :--- |
| **Primary Navigation Container** | **Bottom Floating Liquid Glass Tab Bar** (`≤ 5` tabs; icon above concise 1-word label in `Compact × Regular`, icon beside label in `Compact × Compact`). **Never use tabs for actions.** | **Top Floating Tab Bar** (`≤ 5` default tabs, coexists with toolbar) **OR** **Sidebar-Adaptable Toggle** (`sidebarAdaptable` pattern) collapsing to a Leading Liquid Glass Sidebar. | **Collapsible Leading Liquid Glass Sidebar** (`220–280px` width) inside a **2-column** (`Sidebar → Detail`) or **3-column** (`Sidebar → Content List → Detail`) `NavigationSplitView`. |
| **Sidebar Hierarchy Limit** | N/A (flat top-level tabs; push navigation stack per tab) | **≤ 2 levels** inside sidebar (`06-navigation-chrome-menus.md` §5.2); deeper trees add a middle content list column. | **≤ 2 levels** inside sidebar with disclosure triangles; deeper trees use a 3-column split view (or macOS-style Outline/Column view). Persist expansion state. |
| **Dedicated Search Placement** | **Trailing detached Search pill** in floating bottom Tab Bar (`Tab(role: .search)` pattern) OR **bottom toolbar search field** that animates upward above the virtual keyboard. | **Trailing end of top toolbar** (default for split views), top of sidebar, or trailing tab pill. **Never auto-focus** if only a virtual keyboard is present (`06-navigation-chrome-menus.md` §7.3). | **Trailing end of top toolbar** (`⌘F` / `⌘K` shortcut) or **top of sidebar**; dropdown suggestions directly beneath field. |
| **Scroll Minimization & Accessory** | Optional **minimize-on-scroll-down** (tab bar shrinks to active tab + inline bottom accessory like MiniPlayer + detached Search pill; expands on tap or scroll-to-top). | Persistent compact top chrome; content scrolls edge-to-edge underneath with Scroll Edge Effect. | Persistent window toolbar + collapsible sidebar (`⌘⌥S` / View menu toggle); never hidden by default on launch (`06-navigation-chrome-menus.md` §5.2). |
| **Background Extension Under Chrome** | Content bleeds edge-to-edge behind floating bottom tab bar and top toolbar; protected by **Scroll Edge Effect**. | Hero/header imagery extends and mirrors/blurs beneath the floating sidebar (**Background Extension Effect**, `04-color-darkmode-materials.md` §3.6). | Same Background Extension Effect beneath floating sidebar & trailing inspector; **1px thin split dividers** (`03-layout-spacing-geometry.md` §10.2) with min/max column widths. |
| **Empty Tabs / Selection Highlight** | **Never disable or hide a tab** when empty—open it and explain why it's empty (`06-navigation-chrome-menus.md` §4.2). | Same + persistent selection highlight across every split-view column leading to the detail pane. | Same + persistent key vs. unfocused/inactive selection tint (`04-color-darkmode-materials.md` §1.8). |

---

### 2.4 Toolbars, Actions, Menus & Keyboard Acceleration

Grounded in `06-navigation-chrome-menus.md` §6, §8, §9, §10:

| Aspect | Compact Touch (Mobile) | Regular Touch (Tablet) | Regular Pointer (Desktop) |
| :--- | :--- | :--- | :--- |
| **Three-Zone Toolbar Anatomy** | **Leading:** Circular icon-only Back (`<`) or Close (`×`) — *never add "Back" or "Close" text!*<br>**Center:** Concise view title (`< 15 chars`; never the app's name!).<br>**Trailing:** Essential actions + `⋯` More menu + max **1** `.prominent` primary CTA. | **Leading:** Sidebar toggle + Back + Title (shifted inward if windowed controls exist).<br>**Center:** Contextual controls (auto-overflow on shrink).<br>**Trailing:** Search, Inspector toggle, `⋯` More, max **1** `.prominent` CTA. | Integrated top toolbar in window frame/header: Leading (Sidebar toggle, Back/Forward, Title/Doc menu), Center (primary tools), Trailing (Search, Inspector toggle, max **1** `.prominent` CTA). |
| **Grouping & Density Limits** | **≤ 3 Liquid Glass control groups**; **max 1 prominent primary CTA** per toolbar (`1–2` prominent buttons per entire view). | **≤ 3 groups**; auto-overflow center items before wrapping. | **≤ 3 groups**; optional toolbar customization; **never mix text buttons with symbol buttons or adjacent text buttons inside the same glass pill** (`06-navigation-chrome-menus.md` §6.3). |
| **Toolbar Icon Discipline** | Borderless glyphs only (**never** circle-outlined glyphs like `ellipsis.circle` inside glass pills—the glass pill IS the container!). Always include `aria-label`. | Same | Same + concise tooltips on hover (showing keyboard shortcut). |
| **Menus & Submenus** | Touch-friendly vertical list (`≥ 44px` rows); optional top horizontal row of **4 icon-only** (Small) or **3 icon+label** (Medium) quick actions (`06-navigation-chrome-menus.md` §9.7). Submenus **≤ 1 level deep**, **≤ ~5 items**. | Same + pointer hover highlights. | Compact vertical menu (`28–32px` rows), **≤ 1 submenu level**, **≤ ~5 items**, right-aligned shortcut glyphs (`⌘K`, `⇧⌘Z`), uniform icon rule (**all items or no items** in any separator group get icons — `06-navigation-chrome-menus.md` §9.2). |
| **Context Menus** | Long-press (touch-and-hold) with optional preview; **mirror row swipe actions**; **HIDE** unavailable commands. **Never context-menu-only** (must also exist in toolbar/UI). | Long-press OR right-click (`contextmenu` event). | Right-click (`contextmenu` event) / `Ctrl+Click`; **HIDE** unavailable commands (sole macOS exception: `Cut`/`Copy`/`Paste` may appear dimmed); reverse order if opening upward so top actions stay nearest pointer (`06-navigation-chrome-menus.md` §10.2). |
| **Keyboard & Menu Bar Parity** | Virtual keyboard input accessory toolbar (Liquid Glass styled) when editing; no shortcuts assumed on virtual keyboard. | Full physical keyboard shortcuts (`⌘` hold cheat-sheet) + iPadOS-style command catalog. | **Mandatory Desktop Parity:** Every toolbar & context menu command must be reachable via **Keyboard Shortcuts**, **Command Palette (`⌘K` / `Ctrl+K`)**, and—in native macOS/Windows shells—the **Native Menu Bar** (where unavailable items are **dimmed, never hidden**). |

---

### 2.5 Presentation & Modality Morphing (Sheets, Popovers, Action Sheets, Alerts, Inspectors)

Grounded in `07-lists-sheets-modality.md` §9–14:

| Intent / Task | Compact Touch (Mobile) | Regular Touch (Tablet) | Regular Pointer (Desktop) |
| :--- | :--- | :--- | :--- |
| **Scoped Self-Contained Task** (Compose, Settings, Filter) | **Bottom Detent Sheet:**<br>• **Medium detent (~50% height):** Inset from screen edges with Liquid Glass translucency (peeking background).<br>• **Large detent (full height):** Transitions to **opaque elevated surface**.<br>• Visible **drag grabber** (tappable + `aria-label` so VoiceOver/screen-reader users can cycle detents).<br>• Swipe-down dismissal (intercept unsaved changes with confirmation). | **Centered Page/Form Sheet** (`~540–620px` max width) over dimmed scrim, OR nonmodal sheet for live formatting tools. | **Centered Modal Dialog** (`<dialog>` / window-modal sheet) with `Esc` / `⌘.` dismissal; **never stack sheets on sheets** (only an Alert may appear atop a sheet). |
| **Sheet Header Button Pairing** *(Mar 24, 2026 HIG)* | • Single-step: **Cancel** (leading) + **Done** (trailing).<br>• Multi-step Step 1: **Cancel** + **Done** (disabled).<br>• Subsequent steps: **Back** + **Done** (disabled → enabled on final step).<br>• **NEVER show Done alone; NEVER show Back + Cancel + Done all at once.** | Same | Same (or trailing bottom-right Cancel + Primary Action button row for standard desktop dialogs, following macOS/Windows button-order conventions). |
| **Transient Small Controls** (Date picker, Sort, Color, Info) | **Adapts to Medium/Content-Fit Bottom Sheet** — **AVOID floating popovers in compact width** (`07-lists-sheets-modality.md` §11). | **Anchored Popover** (regular Liquid Glass, arrow pointing directly to trigger). Auto-saves on outside tap; discard only on explicit Cancel; single-tap switches directly from Popover A → Popover B. | **Anchored Popover** (same auto-save & single-tap switch rules; optional detachable panel in complex desktop tools). |
| **Supplementary Live Metadata / Formatting** | **Nonmodal Half Sheet** (allows touching/selecting parent canvas while open) or push subview. | **Trailing Inspector Column** (`~300–340px`, collapsible) inside Split View, or Nonmodal Sheet. | **Trailing Split-View Inspector Pane** (`280–360px`, toggleable via toolbar + shortcut) or floating non-modal utility panel. |
| **Clarifying Choices After Intentional Action** (e.g., Cancel Draft) | **Action Sheet (`confirmationDialog`)**: In Liquid Glass, originates inline from triggering control where possible (fallback: compact bottom action sheet). **Destructive option at TOP**; **Cancel at BOTTOM**; single-line title; never scroll. | **Inline Anchored Action Sheet / Popover** originating directly from the triggering button (`sourceItem`). | **Anchored Confirmation Popover** or compact **Modal Alert**. |
| **Critical / Unexpected Problem or Irreversible Loss** | **Modal Alert** (regular Liquid Glass, **max 3 buttons**, **never "Yes"/"No"**, never "OK" for confirmations — use specific 1–2 word Title-Case verbs like *Delete*, *Erase*, *Keep Editing*). Cancel leading/bottom; Default trailing/top. | Same | Same + `Esc` / `⌘.` cancels; `Enter` triggers Default (**omit Default** on high-risk irreversible alerts so reflexive `Enter` cannot destroy data). Never show alerts at app launch (`07-lists-sheets-modality.md` §12). |

---

### 2.6 Lists, Tables & Input Controls Morphing

Grounded in `07-lists-sheets-modality.md` §1–8 and `08-inputs-controls-gestures.md` §1–9:

| Component / Pattern | Compact Touch (Mobile) | Regular Touch (Tablet) | Regular Pointer (Desktop) |
| :--- | :--- | :--- | :--- |
| **Lists & Data Views** | **`insetGrouped` List Rows:** `≥ 44px` height, generous padding, concentric rounded section corners, **Title-Style section headers** (NO LONGER forced ALL CAPS per OS 26 HIG!), leading icon/avatar + trailing chevron (`>` = hierarchical drill-in) OR info button (`ⓘ` = item details, never drill-in). **Swipe actions** (leading/trailing) mirrored in long-press menu. | Grouped list in sidebar/middle column + detail canvas; multi-column grid/table in wide detail pane. | **Multi-column Sortable & Resizable Table** or **Outline View** (hierarchy strictly in Column 1; `Alt/Option+Click` disclosure triangle expands recursively; alternating row stripes on wide tables; middle-ellipsis truncation `filename…2026.pdf`; hover-revealed row actions + right-click context menu). |
| **Boolean On/Off Toggle** | **Switch** — **ONLY inside a list/settings row** (`08-inputs-controls-gestures.md` §2.2). Outside lists/in toolbars → **Toggle Button** (icon + highlighted background, no verbose text label). | Same | **Checkbox** for single settings, multi-select groups, and parent/child hierarchies (supports **Mixed/Indeterminate** dash state!). **Switch** reserved strictly for high-emphasis master/group toggles (mini switch for single-row grouped settings). **Never place Switches or Checkboxes in toolbars.** |
| **Single-Choice Selection** | • **2–5 short peers:** Segmented Control (`≤ 5` segments; text OR icons, never mixed).<br>• **Short list:** Pop-up Button (`<select>` / custom menu updating button label).<br>• **Medium–long list:** Sheet Picker / Searchable List. | • **2–6 peers:** Segmented Control.<br>• **Short/medium list:** Pop-up Button.<br>• **Large set:** Filterable List/Table. | • **2–5 mutually exclusive options in forms:** **Radio Buttons** (horizontal rows share longest label width).<br>• **> 5 options:** **Pop-up Button**.<br>• **Toolbar / Inspector view switch:** Segmented Control (`≤ 5–7` segments; supports multi-select & momentary modes on desktop). |
| **Action List Button** | **Pull-Down Button** (`≥ 3` items; for 1–2 items use direct buttons instead). | Same | Same (+ optional **Combo Box** when user can either type a custom value OR pick from a predefined dropdown). |
| **Numeric / Range Input** | **Linear Slider** (min leading, max trailing; thumb momentarily morphs to Liquid Glass while dragging) or **Stepper** (`-`/`+` paired immediately next to its value readout). | Same | **Slider + Numeric Text Field + Stepper** for wide ranges (live real-time preview while dragging; tooltip showing current value on thumb hover; `Shift+Click` Stepper for `10×` increment per `08-inputs-controls-gestures.md` §4). |
| **Text Entry & Validation** | Always pair disappearing placeholder with persistent label; **trailing Clear (`×`) button**; exact HTML `inputmode` + `type` + `autocomplete` + `enterkeyhint` (`search`, `send`, `done`) to trigger the right virtual keyboard; validate email on `blur`, username/password live while typing; disable Submit/Next until required fields are valid. | Same | Same + **expansion tooltip** on hover for clipped/truncated fields; logical `tabindex` flow; Token/Tag input (`Enter`/`,` tokenizes; draggable tokens). |

---

## 3. CSS / Web Token Architecture Mapped Directly to Apple HIG

> **Engineering Rule (`04-color-darkmode-materials.md` §1.1 & §2.1):**
> 1. Always declare `:root { color-scheme: light dark; }` (and `<meta name="color-scheme" content="light dark">`) so native form controls, scrollbars, and `light-dark()` adapt seamlessly.
> 2. Never ship an app-only Light/Dark switch that ignores OS preferences (if an override is ever required for a specialized web workspace, default to **System / Auto**).
> 3. Supply **all 4 variants** (Default Light, Default Dark, Increased Contrast Light, Increased Contrast Dark) for every semantic/brand color—even in dark-first apps, so Liquid Glass adaptivity and accessibility contrast never break.

---

### 3.1 Unified System Colors (All 12 × 4 Variants) & System Grays (All 6 × 4 Variants)

Every RGB/HEX value below is transcribed **verbatim** from Apple's Unified HIG Color Specification (June 9, 2025 / Dec 16, 2025 update, `04-color-darkmode-materials.md` §1.5–1.6):

```css
/* ==========================================================================
   1. UNIFIED APPLE SYSTEM COLORS (12) & SYSTEM GRAYS (6) — ALL 4 VARIANTS
   Exact HIG RGB/HEX tokens (Light, Dark, Increased Contrast Light & Dark)
   ========================================================================== */

:root {
  color-scheme: light dark;

  /* --- Default Light --- */
  --apple-red:    #FF383C; /* rgb(255, 56, 60)   */
  --apple-orange: #FF8D28; /* rgb(255, 141, 40)  */
  --apple-yellow: #FFCC00; /* rgb(255, 204, 0)   */
  --apple-green:  #34C759; /* rgb(52, 199, 89)   */
  --apple-mint:   #00C8B3; /* rgb(0, 200, 179)   */
  --apple-teal:   #00C3D0; /* rgb(0, 195, 208)   */
  --apple-cyan:   #00C0E8; /* rgb(0, 192, 232)   */
  --apple-blue:   #0088FF; /* rgb(0, 136, 255)   */
  --apple-indigo: #6155F5; /* rgb(97, 85, 245)   */
  --apple-purple: #CB30E0; /* rgb(203, 48, 224)  */
  --apple-pink:   #FF2D55; /* rgb(255, 45, 85)   */
  --apple-brown:  #AC7F5E; /* rgb(172, 127, 94)  */

  /* --- System Grays: Default Light (progresses lighter toward canvas) --- */
  --apple-gray-1: #8E8E93; /* rgb(142, 142, 147) */
  --apple-gray-2: #AEAEB2; /* rgb(174, 174, 178) */
  --apple-gray-3: #C7C7CC; /* rgb(199, 199, 204) */
  --apple-gray-4: #D1D1D6; /* rgb(209, 209, 214) */
  --apple-gray-5: #E5E5EA; /* rgb(229, 229, 234) */
  --apple-gray-6: #F2F2F7; /* rgb(242, 242, 247) */

  /* App Brand Accent (defaults to System Blue; override with 4-variant brand token) */
  --color-accent: var(--apple-blue);
  --color-accent-fg: #FFFFFF; /* Flip to #000000 on bright yellow/high-luminance accents */
  --color-destructive: var(--apple-red);
}

/* --- Default Dark --- */
@media (prefers-color-scheme: dark) {
  :root {
    --apple-red:    #FF4245; /* rgb(255, 66, 69)   */
    --apple-orange: #FF9230; /* rgb(255, 146, 48)  */
    --apple-yellow: #FFD600; /* rgb(255, 214, 0)   */
    --apple-green:  #30D158; /* rgb(48, 209, 88)   */
    --apple-mint:   #00DAC3; /* rgb(0, 218, 195)   */
    --apple-teal:   #00D2E0; /* rgb(0, 210, 224)   */
    --apple-cyan:   #3CD3FE; /* rgb(60, 211, 254)  */
    --apple-blue:   #0091FF; /* rgb(0, 145, 255)   */
    --apple-indigo: #6D7CFF; /* rgb(109, 124, 255) */
    --apple-purple: #DB34F2; /* rgb(219, 52, 242)  */
    --apple-pink:   #FF375F; /* rgb(255, 55, 95)   */
    --apple-brown:  #B78A66; /* rgb(183, 138, 102) */

    /* System Grays: Default Dark (progresses darker toward #1C1C1E) */
    --apple-gray-1: #8E8E93; /* rgb(142, 142, 147) */
    --apple-gray-2: #636366; /* rgb(99, 99, 102)   */
    --apple-gray-3: #48484A; /* rgb(72, 72, 74)    */
    --apple-gray-4: #3A3A3C; /* rgb(58, 58, 60)    */
    --apple-gray-5: #2C2C2E; /* rgb(44, 44, 46)    */
    --apple-gray-6: #1C1C1E; /* rgb(28, 28, 30)    */
  }
}

/* --- Increased Contrast: Light --- */
@media (prefers-contrast: more) {
  :root {
    --apple-red:    #E9152D; /* rgb(233, 21, 45)   */
    --apple-orange: #C55300; /* rgb(197, 83, 0)    */
    --apple-yellow: #A16A00; /* rgb(161, 106, 0)   */
    --apple-green:  #008932; /* rgb(0, 137, 50)    */
    --apple-mint:   #008575; /* rgb(0, 133, 117)   */
    --apple-teal:   #008198; /* rgb(0, 129, 152)   */
    --apple-cyan:   #007EAE; /* rgb(0, 126, 174)   */
    --apple-blue:   #1E6EF4; /* rgb(30, 110, 244)  */
    --apple-indigo: #564ADE; /* rgb(86, 74, 222)   */
    --apple-purple: #B02FC2; /* rgb(176, 47, 194)  */
    --apple-pink:   #E7124D; /* rgb(231, 18, 77)   */
    --apple-brown:  #956D51; /* rgb(149, 109, 81)  */

    --apple-gray-1: #6C6C70; /* rgb(108, 108, 112) */
    --apple-gray-2: #8E8E93; /* rgb(142, 142, 147) */
    --apple-gray-3: #AEAEB2; /* rgb(174, 174, 178) */
    --apple-gray-4: #BCBCC0; /* rgb(188, 188, 192) */
    --apple-gray-5: #D8D8DC; /* rgb(216, 216, 220) */
    --apple-gray-6: #EBEBF0; /* rgb(235, 235, 240) */
  }
}

/* --- Increased Contrast: Dark --- */
@media (prefers-color-scheme: dark) and (prefers-contrast: more) {
  :root {
    --apple-red:    #FF6165; /* rgb(255, 97, 101)  */
    --apple-orange: #FFA056; /* rgb(255, 160, 86)  */
    --apple-yellow: #FEDF43; /* rgb(254, 223, 67)  */
    --apple-green:  #4AD968; /* rgb(74, 217, 104)  */
    --apple-mint:   #54DFCB; /* rgb(84, 223, 203)  */
    --apple-teal:   #3BDDEC; /* rgb(59, 221, 236)  */
    --apple-cyan:   #6DD9FF; /* rgb(109, 217, 255) */
    --apple-blue:   #5CB8FF; /* rgb(92, 184, 255)  */
    --apple-indigo: #A7AAFF; /* rgb(167, 170, 255) */
    --apple-purple: #EA8DFF; /* rgb(234, 141, 255) */
    --apple-pink:   #FF8AC4; /* rgb(255, 138, 196) */
    --apple-brown:  #DBA679; /* rgb(219, 166, 121) */

    --apple-gray-1: #AEAEB2; /* rgb(174, 174, 178) */
    --apple-gray-2: #7C7C80; /* rgb(124, 124, 128) */
    --apple-gray-3: #545456; /* rgb(84, 84, 86)    */
    --apple-gray-4: #444446; /* rgb(68, 68, 70)    */
    --apple-gray-5: #363638; /* rgb(54, 54, 56)    */
    --apple-gray-6: #242426; /* rgb(36, 36, 38)    */
  }
}
```

---

### 3.2 Semantic Surface Hierarchy (Standard vs. Grouped, Base vs. Elevated Dark Mode, Labels, Fills, Separators)

Apple separates **Base** vs. **Elevated** Dark Mode surfaces (`UIUserInterfaceLevel`, `04-color-darkmode-materials.md` §2.3) so sheets, dialogs, and popovers visually advance in Z-depth without muddy drop shadows. Expose elevation via a `data-surface-level="elevated"` container attribute so every child component automatically shifts its semantic tokens:

```css
/* ==========================================================================
   2. SEMANTIC SURFACES, LABELS, FILLS & SEPARATORS
   ========================================================================== */

:root {
  /* Standard Content Backgrounds (Light) */
  --bg-primary:           #FFFFFF;
  --bg-secondary:         #F2F2F7;
  --bg-tertiary:          #FFFFFF;

  /* Grouped List/Form Backgrounds (Light) */
  --bg-grouped-primary:   #F2F2F7;
  --bg-grouped-secondary: #FFFFFF;
  --bg-grouped-tertiary:  #F2F2F7;

  /* 4 Semantic Label Levels (Light) */
  --label-primary:        rgba(0, 0, 0, 1);
  --label-secondary:      rgba(60, 60, 67, 0.60);
  --label-tertiary:       rgba(60, 60, 67, 0.30);
  --label-quaternary:     rgba(60, 60, 67, 0.18); /* NEVER place on thin/ultraThin material */
  --label-placeholder:    rgba(60, 60, 67, 0.30);
  --label-link:           var(--apple-blue);

  /* 4 Semantic Fill Levels (Light) */
  --fill-primary:         rgba(120, 120, 128, 0.20); /* Thin/small shapes: slider tracks, badges */
  --fill-secondary:       rgba(120, 120, 128, 0.16); /* Medium shapes: switch off-track */
  --fill-tertiary:        rgba(118, 118, 128, 0.12); /* Large shapes: text fields, search wells */
  --fill-quaternary:      rgba(116, 116, 128, 0.08); /* Large complex areas: expanded cells */

  /* Separators (Light) */
  --separator:            rgba(60, 60, 67, 0.29);
  --separator-opaque:     #C6C6C8;
}

@media (prefers-color-scheme: dark) {
  :root {
    /* Base Dark Mode Surfaces (Full-screen canvas) */
    --bg-primary:           #000000;
    --bg-secondary:         #1C1C1E;
    --bg-tertiary:          #2C2C2E;

    --bg-grouped-primary:   #000000;
    --bg-grouped-secondary: #1C1C1E;
    --bg-grouped-tertiary:  #2C2C2E;

    /* 4 Semantic Label Levels (Dark) */
    --label-primary:        rgba(255, 255, 255, 1);
    --label-secondary:      rgba(235, 235, 245, 0.60);
    --label-tertiary:       rgba(235, 235, 245, 0.30);
    --label-quaternary:     rgba(235, 235, 245, 0.18);
    --label-placeholder:    rgba(235, 235, 245, 0.30);

    /* 4 Semantic Fill Levels (Dark) */
    --fill-primary:         rgba(120, 120, 128, 0.36);
    --fill-secondary:       rgba(120, 120, 128, 0.32);
    --fill-tertiary:        rgba(118, 118, 128, 0.24);
    --fill-quaternary:      rgba(118, 118, 128, 0.18);

    /* Separators (Dark) */
    --separator:            rgba(84, 84, 88, 0.60);
    --separator-opaque:     #38383A;
  }

  /* Elevated Dark Mode Surfaces (Sheets, Popovers, Dialogs, Detached Panels) */
  /* Automatically advances every level by one Gray step so foreground layers pop cleanly */
  [data-surface-level="elevated"] {
    --bg-primary:           #1C1C1E; /* Gray 6 */
    --bg-secondary:         #2C2C2E; /* Gray 5 */
    --bg-tertiary:          #3A3A3C; /* Gray 4 */

    --bg-grouped-primary:   #1C1C1E;
    --bg-grouped-secondary: #2C2C2E;
    --bg-grouped-tertiary:  #3A3A3C;
  }
}

/* Increased Contrast Adjustments for Labels & Separators */
@media (prefers-contrast: more) {
  :root {
    --label-secondary:  rgba(0, 0, 0, 0.78);
    --label-tertiary:   rgba(0, 0, 0, 0.58);
    --separator:        rgba(0, 0, 0, 0.45);
  }
}
@media (prefers-color-scheme: dark) and (prefers-contrast: more) {
  :root {
    --label-secondary:  rgba(255, 255, 255, 0.82);
    --label-tertiary:   rgba(255, 255, 255, 0.62);
    --separator:        rgba(255, 255, 255, 0.38);
  }
}
```

> **Desktop Canvas Nuance (macOS / Windows Web Apps):** Pure `#000000` is canonical for OLED iPhones (`iOS systemBackground`), while macOS `windowBackgroundColor` in Dark Mode is dark charcoal (`#1E1E1E` / `#1C1C1E`). On desktop pointer viewports (`@media (min-width: 768px) and (pointer: fine)`), setting `--bg-primary: #1C1C1E` (and `--bg-secondary: #262629` / `--bg-tertiary: #323236`) feels markedly more native on LCD/Mini-LED monitors while preserving OLED pure black on mobile touch devices.

---

### 3.3 Typography Scale, System Font Stacks & Exact SF Pro Tracking Tokens

Uses Apple's official CSS Fonts Level 4 `ui-*` keywords (supported since Safari 13.1/13.4) plus verbatim iOS Large Default (`02-typography-writing-rtl.md` Table 6), macOS (`02-typography-writing-rtl.md` Table 15), and `SF Pro` tracking values (`02-typography-writing-rtl.md` Tables 26 & 29):

```css
/* ==========================================================================
   3. TYPOGRAPHY STACKS, ADAPTIVE SCALE & EXACT SF PRO TRACKING
   ========================================================================== */

:root {
  /* Native Apple System Font Stacks (Maps to SF Pro, New York, SF Rounded, SF Mono on Apple OS) */
  --font-sans:    -apple-system, BlinkMacSystemFont, ui-sans-serif, system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  --font-serif:   ui-serif, "New York", Georgia, Cambria, "Times New Roman", serif;
  --font-rounded: ui-rounded, "SF Pro Rounded", system-ui, -apple-system, sans-serif;
  --font-mono:    ui-monospace, "SF Mono", SFMono-Regular, Menlo, Monaco, Consolas, monospace;

  /* --- Mobile / Touch Default Scale (iOS HIG Large Default + SF Pro Tracking) --- */
  --text-large-title-size: 2.125rem;  /* 34px */ --text-large-title-lh: 2.5625rem; /* 41px */ --text-large-title-track: +0.012em; /* +0.40pt */
  --text-title-1-size:     1.75rem;   /* 28px */ --text-title-1-lh:     2.125rem;  /* 34px */ --text-title-1-track:     +0.014em; /* +0.38pt */
  --text-title-2-size:     1.375rem;  /* 22px */ --text-title-2-lh:     1.75rem;   /* 28px */ --text-title-2-track:     -0.012em; /* -0.26pt */
  --text-title-3-size:     1.25rem;   /* 20px */ --text-title-3-lh:     1.5625rem; /* 25px */ --text-title-3-track:     -0.023em; /* -0.45pt */
  --text-headline-size:    1.0625rem; /* 17px */ --text-headline-lh:    1.375rem;  /* 22px */ --text-headline-track:    -0.026em; /* -0.43pt, weight 600 */
  --text-body-size:        1.0625rem; /* 17px */ --text-body-lh:        1.375rem;  /* 22px */ --text-body-track:        -0.026em; /* -0.43pt, weight 400 */
  --text-callout-size:     1rem;      /* 16px */ --text-callout-lh:     1.3125rem; /* 21px */ --text-callout-track:     -0.020em; /* -0.31pt */
  --text-subhead-size:     0.9375rem; /* 15px */ --text-subhead-lh:     1.25rem;   /* 20px */ --text-subhead-track:     -0.016em; /* -0.23pt */
  --text-footnote-size:    0.8125rem; /* 13px */ --text-footnote-lh:    1.125rem;  /* 18px */ --text-footnote-track:    -0.006em; /* -0.08pt */
  --text-caption-1-size:   0.75rem;   /* 12px */ --text-caption-1-lh:   1rem;      /* 16px */ --text-caption-1-track:    0em;     /*  0.00pt */
  --text-caption-2-size:   0.6875rem; /* 11px */ --text-caption-2-lh:   0.8125rem; /* 13px */ --text-caption-2-track:   +0.006em; /* +0.06pt */
}

/* --- Desktop Pointer Scale (macOS HIG Built-in Text Styles + SF Pro Tracking) --- */
@media (min-width: 768px) and (pointer: fine) and (hover: hover) {
  :root {
    --text-large-title-size: 1.625rem;  /* 26px */ --text-large-title-lh: 2rem;      /* 32px */ --text-large-title-track: +0.008em; /* +0.22pt */
    --text-title-1-size:     1.375rem;  /* 22px */ --text-title-1-lh:     1.625rem;  /* 26px */ --text-title-1-track:     -0.012em; /* -0.26pt */
    --text-title-2-size:     1.0625rem; /* 17px */ --text-title-2-lh:     1.375rem;  /* 22px */ --text-title-2-track:     -0.026em; /* -0.43pt */
    --text-title-3-size:     0.9375rem; /* 15px */ --text-title-3-lh:     1.25rem;   /* 20px */ --text-title-3-track:     -0.016em; /* -0.23pt */
    --text-headline-size:    0.8125rem; /* 13px */ --text-headline-lh:    1rem;      /* 16px */ --text-headline-track:    -0.006em; /* -0.08pt, weight 700 */
    --text-body-size:        0.875rem;  /* 14px web app chrome (13px native macOS) */
    --text-body-lh:          1.25rem;   /* 20px (16px for 13px native macOS) */
    --text-body-track:       -0.011em;  /* -0.15pt */
    --text-callout-size:     0.75rem;   /* 12px */ --text-callout-lh:     0.9375rem; /* 15px */ --text-callout-track:      0em;
    --text-subhead-size:     0.6875rem; /* 11px */ --text-subhead-lh:     0.875rem;  /* 14px */ --text-subhead-track:     +0.006em;
    --text-footnote-size:    0.6875rem; /* 11px web floor (10px macOS) */
    --text-caption-1-size:   0.625rem;  /* 10px */ --text-caption-1-lh:   0.8125rem; /* 13px */ --text-caption-1-track:   +0.012em;
    --text-caption-2-size:   0.625rem;  /* 10px */ --text-caption-2-lh:   0.8125rem; /* 13px */ --text-caption-2-track:   +0.012em;
  }
}

/* Mandatory Tabular Numerals for Dynamic Counters, Tables & Timers */
.tabular-nums {
  font-variant-numeric: tabular-nums;
}

/* Prevent iOS Safari Auto-Zoom on All Editable Form Inputs */
@media (pointer: coarse) {
  input, textarea, select {
    font-size: max(16px, 1rem);
  }
}
```

---

### 3.4 Concentric Corner Radius Formula in CSS

Apple's Liquid Glass design system computes every nested rounded corner concentrically (`ConcentricRectangle`, `03-layout-spacing-geometry.md` §6.2):

$$R_{\text{inner}} = \max\!\left(R_{\text{min}},\; R_{\text{outer}} - d_{\text{inset}}\right)$$

Translate this verbatim into cascading CSS Custom Properties so every card, sheet, popover, and grouped section automatically drives its children's radii with zero visual tension:

```css
/* ==========================================================================
   4. CONCENTRIC CORNER RADIUS SYSTEM
   ========================================================================== */

:root {
  --radius-min: 8px;
  --radius-pill: 9999px;

  /* Outer Surface Radii (Hardware & Container Anchors) */
  --radius-sheet:    32px; /* Rounder OS 26 Liquid Glass sheet radius */
  --radius-popover:  24px;
  --radius-dialog:   26px;
  --radius-card:     20px;
  --radius-section:  18px; /* insetGrouped list section */
  --radius-control:  12px;
}

/* Container establishes its outer radius and padding inset */
.concentric-container {
  --container-radius: var(--radius-card);
  --container-inset: 12px;
  border-radius: var(--container-radius);
  padding: var(--container-inset);
}

/* Any direct child automatically resolves exact concentric curvature */
.concentric-child {
  border-radius: max(
    var(--radius-min),
    calc(var(--container-radius) - var(--container-inset))
  );
  /* Propagate down for grandchildren (e.g., Sheet 32px -> inset 12px -> Card 20px -> inset 8px -> Button 12px) */
  --container-radius: max(
    var(--radius-min),
    calc(var(--container-radius) - var(--container-inset))
  );
}
```

---

### 3.5 Liquid Glass Functional-Layer CSS Architecture, Scroll Edge Effects & Accessibility Fallbacks

> **CRITICAL ARCHITECTURAL PROHIBITION (`04-color-darkmode-materials.md` §3.1 & §3.8):**
> 1. **Liquid Glass belongs ONLY in the floating Functional Layer** (floating tab bars, sidebars, toolbars, popovers, menus, inset half-sheets, modal alerts).
> 2. **NEVER apply Liquid Glass to the Content Layer** (page backgrounds, static cards, list cells, article containers). Use solid semantic backgrounds or standard frosted content materials (`ultraThin`–`thick`) in the content layer.
> 3. **NEVER stack Liquid Glass on top of Liquid Glass ("glass on glass").**
> 4. **Sole Content-Layer Exception:** Active interactive thumbs on **Sliders** and **Toggles** may briefly adopt a Liquid Glass lens appearance *only while actively pressed/dragged*.
> 5. **WebKit Engine Reality Check:** Public web content and standard App Store `WKWebView` apps **cannot** invoke Apple's private `-apple-visual-effect: -apple-system-glass-material` property. Use standards-based progressive enhancement below, and note that **Safari/WebKit does NOT yet expose `@media (prefers-reduced-transparency: reduce)`** to web pages—so hybrid shells MUST also bridge OS Reduce Transparency into a `[data-reduced-transparency="true"]` attribute on `<html>`!

```css
/* ==========================================================================
   5. LIQUID GLASS FUNCTIONAL LAYER + SCROLL EDGE EFFECTS + A11Y FALLBACKS
   ========================================================================== */

:root {
  /* Liquid Glass — Regular (Default for toolbars, tab bars, sidebars, popovers, alerts) */
  --glass-bg:          rgba(255, 255, 255, 0.72);
  --glass-bg-elevated: rgba(255, 255, 255, 0.84); /* Larger surfaces: sidebars, expanded sheets */
  --glass-border:      rgba(255, 255, 255, 0.65); /* Top/edge specular highlight */
  --glass-border-outer:rgba(0, 0, 0, 0.08);       /* Subtle crisp containment stroke */
  --glass-shadow:
    0 1px 2px rgba(0, 0, 0, 0.05),
    0 8px 28px rgba(0, 0, 0, 0.10),
    inset 0 1px 0 rgba(255, 255, 255, 0.75);
  --glass-blur:        blur(24px) saturate(180%);

  /* Liquid Glass — Clear (ONLY over visually rich photo/video media!) */
  --glass-clear-bg:    rgba(255, 255, 255, 0.22);
  --glass-clear-blur:  blur(16px) saturate(150%);
  /* MANDATORY 35% dark dimming scrim behind .glass-clear over BRIGHT media (HIG materials) */
  --glass-clear-bright-scrim: rgba(0, 0, 0, 0.35);

  /* Liquid Glass — Prominent Single Primary CTA (max 1 per toolbar!) */
  --glass-prominent-bg: color-mix(in srgb, var(--color-accent) 88%, transparent);

  /* Opaque Accessibility Fallback Surface */
  --glass-opaque-fallback: #F7F7FA;
}

@media (prefers-color-scheme: dark) {
  :root {
    --glass-bg:           rgba(36, 36, 40, 0.70);
    --glass-bg-elevated:  rgba(40, 40, 44, 0.86);
    --glass-border:       rgba(255, 255, 255, 0.16);
    --glass-border-outer: rgba(255, 255, 255, 0.10);
    --glass-shadow:
      0 2px 6px rgba(0, 0, 0, 0.32),
      0 12px 32px rgba(0, 0, 0, 0.45),
      inset 0 0.5px 0 rgba(255, 255, 255, 0.22);
    --glass-clear-bg:     rgba(28, 28, 30, 0.28);
    --glass-opaque-fallback: #242428;
  }
}

/* Functional Layer: Floating Regular Liquid Glass (Tab Bar, Toolbar Pill, Popover, Menu) */
.liquid-glass {
  background: var(--glass-bg);
  -webkit-backdrop-filter: var(--glass-blur);
  backdrop-filter: var(--glass-blur);
  border: 0.5px solid var(--glass-border-outer);
  box-shadow: var(--glass-shadow);
  /* Subtle specular rim */
  outline: 0.5px solid var(--glass-border);
  outline-offset: -1px;
}

/* Larger Functional Surfaces (Sidebars, Expanded Sheets) — Higher Opacity for Legibility */
.liquid-glass--large {
  background: var(--glass-bg-elevated);
  -webkit-backdrop-filter: blur(32px) saturate(160%);
  backdrop-filter: blur(32px) saturate(160%);
  border: 0.5px solid var(--glass-border-outer);
  box-shadow: var(--glass-shadow);
}

/* Clear Variant (Media Overlays ONLY) */
.liquid-glass--clear {
  background: var(--glass-clear-bg);
  -webkit-backdrop-filter: var(--glass-clear-blur);
  backdrop-filter: var(--glass-clear-blur);
  border: 0.5px solid rgba(255, 255, 255, 0.28);
  color: #FFFFFF;
}
/* Mandatory 35% dark dimming scrim when .liquid-glass--clear sits over bright media */
.media-stage--bright::after {
  content: "";
  position: absolute;
  inset: 0;
  background: var(--glass-clear-bright-scrim);
  pointer-events: none;
}

/* Single Prominent Primary Toolbar CTA */
.liquid-glass--prominent {
  background: var(--glass-prominent-bg);
  color: var(--color-accent-fg);
  -webkit-backdrop-filter: blur(18px) saturate(190%);
  backdrop-filter: blur(18px) saturate(190%);
  box-shadow: 0 4px 16px color-mix(in srgb, var(--color-accent) 32%, transparent),
              inset 0 1px 0 rgba(255, 255, 255, 0.35);
}

/* Scroll Edge Effect (Soft Variable-Blur Gradient Behind Floating Chrome — HIG §3.5) */
/* Apply ONLY where scrolling content passes under pinned floating controls (1 per scroll pane) */
.scroll-edge-top {
  position: sticky; /* or fixed inside scroll pane */
  top: 0;
  height: calc(56px + env(safe-area-inset-top));
  pointer-events: none;
  z-index: 10;
  background: linear-gradient(
    to bottom,
    color-mix(in srgb, var(--bg-primary) 88%, transparent) 0%,
    color-mix(in srgb, var(--bg-primary) 55%, transparent) 55%,
    transparent 100%
  );
  -webkit-backdrop-filter: blur(12px);
  backdrop-filter: blur(12px);
  -webkit-mask-image: linear-gradient(to bottom, black 55%, transparent 100%);
  mask-image: linear-gradient(to bottom, black 55%, transparent 100%);
}

/* Hard Scroll Edge Effect (Crisp separation for dense toolbars / pinned table headers) */
.scroll-edge-top--hard {
  background: color-mix(in srgb, var(--bg-primary) 94%, transparent);
  -webkit-backdrop-filter: blur(16px);
  backdrop-filter: blur(16px);
  border-bottom: 0.5px solid var(--separator);
}

/* Background Extension Effect (Mirrors & Blurs Hero Image Beneath Floating Sidebar — HIG §3.6) */
.sidebar-bg-extension {
  position: absolute;
  inset: 0;
  transform: scaleX(-1); /* Mirror adjacent hero image horizontally */
  filter: blur(28px) saturate(125%);
  opacity: 0.55;
  pointer-events: none;
}

/* ==========================================================================
   MANDATORY ACCESSIBILITY FALLBACKS (Reduce Transparency, Contrast, Forced Colors, Motion)
   ========================================================================== */

/* 1. Reduce Transparency (Chromium native MQ + WebKit/Hybrid explicit attribute bridge) */
@media (prefers-reduced-transparency: reduce) {
  .liquid-glass,
  .liquid-glass--large,
  .liquid-glass--clear,
  .scroll-edge-top {
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
    background: var(--glass-opaque-fallback);
    -webkit-mask-image: none;
    mask-image: none;
  }
}
:root[data-reduced-transparency="true"] .liquid-glass,
:root[data-reduced-transparency="true"] .liquid-glass--large,
:root[data-reduced-transparency="true"] .liquid-glass--clear {
  -webkit-backdrop-filter: none;
  backdrop-filter: none;
  background: var(--glass-opaque-fallback);
}

/* 2. Increase Contrast (Opaque backing + stronger borders) */
@media (prefers-contrast: more) {
  .liquid-glass,
  .liquid-glass--large,
  .liquid-glass--clear {
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
    background: var(--glass-opaque-fallback);
    border: 1.5px solid var(--separator);
    outline: none;
  }
}

/* 3. Windows High Contrast / Forced Colors */
@media (forced-colors: active) {
  .liquid-glass,
  .liquid-glass--large,
  .liquid-glass--prominent {
    background: Canvas;
    color: CanvasText;
    border: 1px solid ButtonBorder;
    backdrop-filter: none;
    box-shadow: none;
  }
}

/* 4. Reduce Motion (Apple's 5 Rules: tighten springs, replace x/y/z travel & blurs with fades) */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
  /* Permit brief, non-spatial opacity cross-fades for state continuity */
  .transition-crossfade {
    transition: opacity 150ms ease-out !important;
    transform: none !important;
  }
}
```

---

## 4. WebKit, Safari 26 & Hybrid Shell (iOS / Android / macOS / Web) Engineering Rules

### 4.1 Viewport, Safe Areas, Dynamic Height & Touch Ergonomics

1. **Mandatory HTML Viewport Meta Tag:**
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, interactive-widget=resizes-content">
   <meta name="color-scheme" content="light dark">
   ```
   - **Never include `user-scalable=no` or `maximum-scale=1`:** Violates WCAG & Apple Accessibility's 200% zoom mandate (modern Safari ignores it anyway, while Android WebViews still break pinch-zoom).
   - `viewport-fit=cover` unlocks true edge-to-edge rendering under the Dynamic Island, rounded display corners, and Home indicator—making your CSS explicitly responsible for safe-area insets.
2. **Safe-Area Inset Pattern (`max()` floor):**
   ```css
   .floating-tab-bar {
     position: fixed;
     bottom: max(12px, env(safe-area-inset-bottom));
     left: max(16px, env(safe-area-inset-left));
     right: max(16px, env(safe-area-inset-right));
   }
   .app-header {
     padding-top: max(12px, env(safe-area-inset-top));
     padding-inline: max(16px, env(safe-area-inset-left), env(safe-area-inset-right));
   }
   ```
3. **Dynamic Viewport Height (`dvh` vs. `svh` vs. `lvh`):**
   - **Never use `100vh` for full-screen mobile app shells**—on mobile Safari/Chrome, `100vh` equals the *large* viewport (toolbars collapsed), causing bottom controls to hide behind Safari's floating chrome.
   - Use **`100dvh`** for fixed app shells that should dynamically track toolbar collapse/expand, **`100svh`** for hero sections that must never jump on scroll, and **`100lvh`** only for full-bleed background canvases.
4. **Virtual Keyboard Avoidance (Web & iOS Safari):**
   - `interactive-widget=resizes-content` resizes the layout viewport automatically on Chromium/Android (and newer WebKit builds).
   - **Mandatory iOS Safari / `WKWebView` fallback:** Listen to `window.visualViewport` (`resize` and `scroll` events) to compute `--keyboard-height: calc(window.innerHeight - visualViewport.height)` and translate bottom composers/input-accessory bars cleanly above the keyboard without layout thrashing.
5. **Touch Ergonomics & Native Feel:**
   - **Remove 300ms double-tap delay without breaking pinch-zoom:** Apply `touch-action: manipulation;` on interactive controls (`button`, `a`, `[role="button"]`).
   - **Replace browser flash box with HIG press state:** Set `-webkit-tap-highlight-color: transparent;` globally, **AND** pair every interactive control with crisp `:active` scale/tint feedback (`transform: scale(0.97)` on touch, subtle tint change) plus high-contrast `:focus-visible` rings (`2px solid var(--color-accent)` with `2px` offset) for Full Keyboard Access.
   - **Prevent accidental text selection on chrome:** Apply `user-select: none; -webkit-user-select: none;` to toolbars, tab bars, buttons, and drag handles—**never** on readable content, error messages, IDs, or copyable labels (`07-lists-sheets-modality.md` §5).
   - **Scroll Chaining & Rubber-Banding:** Preserve native elastic rubber-banding on primary scrolling regions (`03-layout-spacing-geometry.md` §11.1), while applying `overscroll-behavior: contain;` inside modal sheets, drawers, and popovers so scrolling a sheet never drags the underlying page. Apply `-webkit-text-size-adjust: 100%; text-size-adjust: 100%;` to stop erratic landscape text inflation.

---

### 4.2 Safari 26 & Liquid Glass Web Compatibility Rules

Safari 26 (iOS 26, iPadOS 26, macOS 26) renders browser toolbars and status chrome in translucent **Liquid Glass** directly over edge-to-edge web content. Verified WebKit/Safari 26 behaviors impose **five strict engineering rules**:

| # | Safari 26 / WebKit Behavior | Required Engineering Rule |
| :--- | :--- | :--- |
| **1** | **`theme-color` is largely superseded for toolbar tinting:** Safari 26 dynamically samples viewport edges (`position: fixed` / `sticky` elements spanning significant width near the ~3–4px edge) rather than honoring `<meta name="theme-color">`. | Do not rely solely on `theme-color` (keep it for older browsers/Android Chrome, using `media="(prefers-color-scheme: ...)"`). Design your top/bottom viewport edges cleanly so dynamic sampling produces the right tint. |
| **2** | **Explicit backgrounds on BOTH `<html>` and `<body>`:** Transparent or mismatched root backgrounds cause jarring white/gray strips during elastic scroll-bounce, modal presentation, or failed chrome sampling. | Always set `html, body { background-color: var(--bg-primary); }` matching the active Light/Dark surface. |
| **3** | **Float app chrome *off* the 0px viewport edge:** Full-width solid opaque fixed headers/footers pinned flush to `top: 0` or `bottom: 0` visually fight Safari 26's floating Liquid Glass browser bars (creating awkward "double-bar" stacks). | Style floating app tab bars and bottom toolbars as **inset Liquid Glass pills** (`bottom: max(12px, env(safe-area-inset-bottom))`; horizontal margin `16px`) so content scrolls seamlessly edge-to-edge beneath both browser and app chrome. |
| **4** | **WebKit `backdrop-filter` edge-sampling caveat (`Bug 319479`):** A full-width `position: fixed` or `sticky` top bar flush at `top: 0` with `backdrop-filter` can cause Safari 26's chrome tint sampler to fall back abruptly to the root background color. | Either float glass pills inset away from the `0px` top edge (with a subtle gradient Scroll Edge Effect behind them) OR ensure the root `<html>` background matches your top canvas so fallback sampling stays seamless. |
| **5** | **Modal & `<dialog>::backdrop` edge-to-edge coverage:** Under `viewport-fit=cover`, modal backdrops can leave unstyled gaps under translucent system bars if scoped inside padded containers. | Render modal backdrops in the top layer (`<dialog>` / Popover API or portal at `document.body`) with `position: fixed; inset: 0; width: 100vw; height: 100lvh;` so dimming covers behind notches and dynamic browser chrome. |

---

### 4.3 PWA / Standalone Web App Rules

- Use a standard **Web App Manifest** (`"display": "standalone"`, matching `background_color` and `theme_color`), plus `<meta name="apple-mobile-web-app-capable" content="yes">` and `<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">` for legacy iOS Home Screen parity.
- Detect installed standalone mode cleanly with **`@media (display-mode: standalone)`** (e.g., to reveal an in-app Back button when Safari's navigation chrome is absent, and to ensure top headers honor `env(safe-area-inset-top)`).
- **Never build a fake branded splash screen in JS:** Apple HIG (`04-color-darkmode-materials.md` §5.2) prohibits branding launch screens; render the immediate app skeleton in matching `--bg-primary` so startup feels instantaneous.

---

### 4.4 Desktop Hybrid Shell Rules (Electron / Tauri — macOS & Windows)

| Engineering Concern | macOS (Electron / Tauri) | Windows (Electron / Tauri) |
| :--- | :--- | :--- |
| **Window Chrome & Traffic Lights** | • **Electron:** `titleBarStyle: 'hiddenInset'` (or `'hidden'` + `trafficLightPosition: { x: 16, y: 16 }`).<br>• **Tauri:** `titleBarStyle: "Overlay"` + `hiddenTitle: true` (or `tauri-plugin-decorum`).<br>• Pad leading sidebar/toolbar header with **`padding-left: max(78px, env(titlebar-area-x, 78px))`** and height **`env(titlebar-area-height, 38px)`** so traffic lights never collide with the Sidebar toggle or Back button (`03-layout-spacing-geometry.md` §3.2). | • Use native `titleBarOverlay` (Electron) or custom trailing-right Minimize/Maximize/Close cluster (`138px` trailing inset).<br>• Respect Windows `env(titlebar-area-width)` and rounded window corners on Windows 11. |
| **Draggable Titlebar Trap** | Apply `-webkit-app-region: drag; app-region: drag; user-select: none;` to empty titlebar space, and **explicitly set `-webkit-app-region: no-drag; app-region: no-drag;` on EVERY interactive child** (buttons, inputs, tabs, search fields, menus)—drag regions silently swallow all pointer clicks! | Same (`data-tauri-drag-region` in Tauri). |
| **Window Vibrancy & Active/Inactive States** | Enable native `NSVisualEffectView` (`vibrancy: 'sidebar'` / `'under-window'` in Electron; `windowEffects` in Tauri) behind transparent sidebar regions. Listen to native window `focus` / `blur` events to toggle `html[data-window-active="false"]`: **disable vibrancy & dim selection/controls when inactive** (`01-principles-and-platforms.md` §4.3: Main / Key / Inactive state parity!). | Use Windows 11 Mica/Acrylic (`backgroundMaterial: 'mica'`) where supported; dim window chrome accents cleanly when blurred. |
| **Keyboard Shortcut Normalization** | Primary modifier = **`⌘` (`event.metaKey`)** (`⌘K`, `⌘Z`, `⇧⌘Z`, `⌘,`, `⌘W`, `⌘.`). Render native glyphs (`⌘`, `⌥`, `⇧`, `⌃`) in menus & tooltips. | Primary modifier = **`Ctrl` (`event.ctrlKey`)** (`Ctrl+K`, `Ctrl+Z`, `Ctrl+Y` / `Ctrl+Shift+Z`, `Ctrl+,`). Never hardcode `⌘` on Windows! |
| **Native Menu Bar Parity** | Build the canonical macOS menu bar (**AppName · File · Edit · Format · View · [App] · Window · Help**, `06-navigation-chrome-menus.md` §8.1). **Every toolbar & context menu command MUST exist here.** **Dim** unavailable items; **never hide** them. Include `About`, `Settings… (⌘,)`, `Show/Hide Sidebar`, `Enter Full Screen (⌃⌘F)`, `Minimize`, `Zoom`. | Expose standard menu bar or compact command menu + full `Ctrl` shortcuts; respect `Alt+F4` and `F11` full-screen convention. |
| **Bottom-Edge Safety** | **Never place critical buttons or status actions at the bottom edge of a desktop window** (`03-layout-spacing-geometry.md` §7.2); place contextual metadata in a trailing Inspector or inline header. | Same. |

---

### 4.5 Mobile Hybrid Shell Rules (Capacitor / WebView — iOS & Android 15+)

**Strategic Goal:** Ship **ONE cohesive Apple-HIG-inspired design language** across both iOS and Android (avoiding jarring "half-Material, half-HIG" component mismatches) while respecting each mobile OS's hardware and system-navigation contracts:

| Engineering Concern | iOS (`WKWebView` / Capacitor) | Android (Android WebView / Capacitor — API 35+ Edge-to-Edge) |
| :--- | :--- | :--- |
| **Edge-to-Edge & Safe Area Insets** | `viewport-fit=cover` + native `env(safe-area-inset-*)` works natively across Dynamic Island, status bar, and Home indicator. Set `WKWebView.isOpaque = false` + matching background color to avoid white flashes on launch. | **Android 15+ (API 35) enforces edge-to-edge mandatorily.** Because Android WebView historically under-reports `env(safe-area-inset-*)`, bridge native `WindowInsetsCompat` (status bars + gesture nav bar + display cutouts) via `@capawesome/capacitor-android-edge-to-edge-support` (or `@capgo/capacitor-edge-to-edge`) into CSS variables `--safe-area-top` / `--safe-area-bottom` with `env(safe-area-inset-*)` fallback! |
| **Keyboard Handling** | Use `UIKeyboardLayoutGuide` / Capacitor Keyboard (`resize: 'none'` or `'native'` paired with `visualViewport` tracking) so fixed bottom toolbars glide up smoothly without double-padding the safe area. | Set `Keyboard: { resizeOnFullScreen: false }` in `capacitor.config.ts` on Android 15+ to prevent WebView layout crushing; read `ime` insets to elevate active inputs and bottom composers cleanly. |
| **Back Navigation Contract** | Support **interactive leading-edge swipe-back gesture** (`allowsBackForwardNavigationGestures` or custom gesture router) + circular `<` Back button in top-leading toolbar. | **Hook Capacitor `App.addListener('backButton')` + Android Predictive Back:** Route hardware/gesture Back cleanly in deterministic priority order:<br>1. Close open Alert/Popover/Context Menu →<br>2. Dismiss open Sheet/Modal (triggering unsaved-changes check if dirty) →<br>3. Pop current tab's navigation stack →<br>4. Return to primary root tab →<br>5. Minimize/exit app. |
| **Status Bar & Nav Bar Appearance** | Sync `StatusBar.setStyle()` (`Dark` vs `Light` text) live with `prefers-color-scheme` changes (auto Light/Dark transitions). | Sync both **status bar** AND **3-button/gesture navigation bar** icon polarity with Light/Dark Mode so icons never disappear on light/dark edges. |
| **Semantic Haptics Bridge** | Map directly to Apple's 9 semantic `UIFeedbackGenerator` patterns (`09-motion-a11y-genai-system.md` §2): `success`, `warning`, `error`, `impact(light/medium/heavy)`, `selectionChanged`. | Map the **same semantic helper** onto Android `HapticFeedbackConstants` (`CONFIRM`, `REJECT`, `CLOCK_TICK`, `CONTEXT_CLICK`, `VIRTUAL_KEY`) via `@capacitor/haptics`. Keep haptics **short, discrete, semantically consistent, and user-mutable**—never vibrate continuously or disrupt mic/camera sessions. |
| **Accessibility Bridge** | Bridge iOS `UIAccessibility.isReduceTransparencyEnabled` and `isBoldTextEnabled` from native Capacitor plugin → `document.documentElement.dataset.reducedTransparency` / `dataset.boldText`, compensating for WebKit not exposing `prefers-reduced-transparency` in CSS! | Bridge Android High Contrast / Remove Animations settings cleanly; preserve standard TalkBack focus order and `aria-modal="true"` focus traps. |

---

## 5. Cross-Platform Cohesion vs. Platform Respect Checklist

### 5.1 What Stays 100% Invariant Across All Platforms (Web, iOS, Android, macOS, Windows)

These rules define the **product's identity and Apple-HIG craft bar**—never compromise them on any platform:

- [ ] **Apple's 8 Design Principles (`01-principles-and-platforms.md` §1):** Purpose, Agency (stay out of the way, reversible actions), Responsibility (transparent permissions/privacy), Familiarity, Flexibility, Simplicity (*not minimalism*—every element earns its place), Craft, and Delight (emergent, never decorative clutter).
- [ ] **Two-Layer Material Discipline (`04-color-darkmode-materials.md` §3.1):** Liquid Glass strictly in the floating **Functional Layer**; solid semantic surfaces & standard materials in the **Content Layer**; **zero glass-on-glass stacking**; **35% dark dimming scrim** behind `clear` glass over bright media.
- [ ] **Semantic Color & 4-Variant Discipline (`04-color-darkmode-materials.md` §1.1, §1.5–1.7):** Identical meaning for every hue everywhere (never reuse interactive accent color on static text); all 4 contrast/appearance variants defined; brand color restrained to primary CTAs, status indicators, and the content layer scrolling beneath neutral glass.
- [ ] **Accessibility Contrast & Non-Color Floors (`04-color-darkmode-materials.md` §1.3, `09-motion-a11y-genai-system.md` §3.1):** Strict **4.5:1** minimum for normal text (`≤ 17px`), **3:1** for large (`≥ 18px`) or bold text, **7:1** target for custom small-text pairs; **never convey state by color alone** (always pair with glyph shape/label; watch red–green and blue–orange).
- [ ] **Typography Craft (`02-typography-writing-rtl.md` §1.1–1.3):** Avoid `Ultralight`/`Thin`/`Light` weights; never use tight leading on `≥ 3` lines; `tabular-nums` on all live counters/tables; support **≥ 200% text scaling** with zero clipped text.
- [ ] **Prominence & Chrome Restraint (`06-navigation-chrome-menus.md` §1.2, §6.3):** **≤ 3 toolbar groups**; **max 1 `.prominent` primary CTA** per toolbar (`1–2` per view); **≤ 2 sidebar hierarchy levels**; **≤ 1 submenu depth** (`≤ ~5` items); **no logos** cluttering navigation bars; **no branding launch screens**.
- [ ] **UX Writing & Microcopy Rules (`02-typography-writing-rtl.md`, `06-navigation-chrome-menus.md` §9.1, `07-lists-sheets-modality.md` §12):** Concise titles (`< 15 chars`), **Title-Style capitalization** for section headers (no forced ALL CAPS!), buttons, menus, and column headings; strip English articles from menu items (*View Settings*, not *View the Settings*); trailing ellipsis (`…`) when input is required; **never use "Yes"/"No"** or **"OK"** on confirmation alerts (use explicit 1–2 word action verbs); never blame users or show raw error codes.
- [ ] **Modality Hygiene (`07-lists-sheets-modality.md` §9–12):** One sheet/modal at a time (never stack sheets; only an Alert may sit over a modal); intercept unsaved changes on dismissal; never auto-dismiss informational/confirmation UI on a timer (`09-motion-a11y-genai-system.md` §3.5); provide onscreen alternatives to every gesture.
- [ ] **Feature Parity (`03-layout-spacing-geometry.md` §2.2):** Every user capability remains reachable across compact and regular layouts (rearranged, never amputated).

---

### 5.2 What Must Adapt Per Platform & Modality

These dimensions **must flex intentionally** so the app feels native to the user's device, viewport, and input hardware:

| Adaptation Axis | Mobile Touch (iOS / Android / Compact Web) | Tablet Hybrid (iPad / Regular Touch) | Desktop Pointer+Keyboard (macOS / Windows / Desktop Web) |
| :--- | :--- | :--- | :--- |
| **Hit Target Size** | `44 × 44px` default (`28px` floor); `12px` bezeled / `24px` borderless gaps | `44 × 44px` default (preserve even w/ attached pointer) | `28–32px` default (`20px` floor); invisible touch-slop expansion if `(any-pointer: coarse)` |
| **Body & Chrome Typography** | `17px` body (`11px` floor); **`≥ 16px` inputs mandatory** | `16–17px` body; **`≥ 16px` inputs mandatory** | `13–14px` dense UI chrome (`15–17px` reading canvas); `10–11px` floor |
| **Primary Navigation Chrome** | Floating bottom Liquid Glass Tab Bar (`≤ 5` tabs + optional trailing Search pill & scroll-minimize) | Top Tab Bar ↔ Sidebar-Adaptable Split View (`NavigationSplitView`) | Collapsible Leading Liquid Glass Sidebar (2-col / 3-col Split View + trailing Inspector) |
| **Presentation Container** | Bottom Detent Sheets (inset half-sheet → opaque full-sheet + grabber); no floating popovers | Anchored Popovers (auto-save on outside tap), Centered Page/Form Sheets, Inspector | Anchored Popovers, Centered Window-Modal Dialogs, Trailing Inspector Panes |
| **List & Data Density** | `insetGrouped` rows (`≥ 44px`), swipe actions, chevron drill-in | Master-detail split view + grids/lists | Compact sortable/resizable multi-column tables (`~32px` rows), outline views, alternating row stripes, middle-ellipsis truncation |
| **Boolean & Selection Controls** | Switch (list rows only), Toggle Button (toolbars), Segmented Control (`≤ 5`), Pop-up Menu | Same + multi-modal Pencil/Keyboard/Trackpad | Checkboxes (multi-select/hierarchy/mixed), Radio Buttons (`2–5`), Pop-up (`> 5`), Switches (emphasized master toggles only), Combo Boxes |
| **Action Triggers & Discovery** | Tap, Swipe-back, Row swipe, Long-press context menu, Bottom-thumb reach | Touch + Hover lift + Keyboard shortcuts | Hover-revealed secondary actions, Right-click context menu, Full keyboard shortcuts (`⌘` macOS / `Ctrl` Win), Command Palette, Native Menu Bar |
| **OS Shell Chrome & Hardware** | Dynamic Island / notch / Android 15 edge-to-edge insets; hardware Back button routing on Android; semantic haptics | Windowed leading-edge controls clearance; external keyboard & Pencil | macOS traffic lights (`hiddenInset` + `78px` leading inset) vs. Windows trailing controls; `app-region: drag/no-drag`; inactive-window vibrancy dimming; no bottom-edge critical controls |

---

### 5.3 Mandatory Multi-Platform QA & Accessibility Verification Matrix

Before signing off any responsive web or hybrid release, verify **every core screen** against this matrix (`04-color-darkmode-materials.md` §2.6, `03-layout-spacing-geometry.md` §2.4, `09-motion-a11y-genai-system.md` §3):

1. **Four Viewport / Size-Class Extremes:** `375 × 667px` (small portrait mobile), `844 × 390px` (landscape compact-height mobile), `820 × 1180px` (tablet portrait/split), and `1440 × 900px` + ultra-wide `1920px+` (desktop 3-column + Inspector, verifying readable line measure).
2. **8-State Visual & Accessibility Matrix:**
   - **Light Mode** × (`Default`, `Increase Contrast`, `Reduce Transparency`, **`Increase Contrast + Reduce Transparency` together**)
   - **Dark Mode** × (`Default`, `Increase Contrast`, `Reduce Transparency`, **`Increase Contrast + Reduce Transparency` together** — explicitly auditing Dark Mode + Increase Contrast for inverted/low-contrast text bugs!)
   - **Windows Forced Colors (`forced-colors: active`)** and **Reduce Motion (`prefers-reduced-motion: reduce`)**.
3. **200% Text Enlargement / Dynamic Type Reflow:** Zero clipped labels, zero horizontal scrollbars, inline metadata stacking cleanly vertically.
4. **Safari 26 Real-Device Audit:** Edge-to-edge scrolling under Liquid Glass browser chrome, zero white scroll-bounce strips on `<html>`, zero auto-zoom on tapping any `<input>`, smooth keyboard elevation via `visualViewport`, and modal `::backdrop` covering notches.
5. **Hybrid Shell Real-Device Audit:**
   - **macOS Desktop:** Traffic-light clearance, draggable titlebar `no-drag` hit testing, inactive-window vibrancy dimming, native menu bar parity, `⌘` shortcuts.
   - **Android 15+ Mobile:** Edge-to-edge status & gesture bar insets, keyboard non-crushing, hardware/predictive Back button stack unwinding.
   - **Full Keyboard Access & Screen Reader (VoiceOver / NVDA):** Complete task completion without a mouse or touch, logical focus ring order, sheet grabber resize accessibility, and zero keyboard traps.
