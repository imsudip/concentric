# Apple Human Interface Guidelines (HIG) Reference Report 01: Design Principles & Platform Architectures

> **Domain:** Fundamental Design Principles, Unified Design System (Liquid Glass & Concentricity), Cross-Platform Architecture Matrix, and All Seven Apple Platform Architectures (iOS, iPadOS, macOS, visionOS, watchOS, tvOS, iPhone Duo).
> **Primary Sources Verified (Live Apple DocC JSON + Dec 2026 HIG Mirror Cross-Check):**
> 1. `design-principles` — Live DocC JSON (Updated June 8, 2026; 172 lines)
> 2. `designing-for-ios` — Live DocC JSON (53 lines)
> 3. `designing-for-ipados` — Live DocC JSON (51 lines)
> 4. `designing-for-macos` — Live DocC JSON (Updated October 28, 2026 — Touch Input; 62 lines)
> 5. `designing-for-visionos` — Live DocC JSON (Updated February 2, 2024; 76 lines)
> 6. `designing-for-watchos` — Live DocC JSON (Updated June 5, 2023; 62 lines)
> 7. `designing-for-tvos` — Live DocC JSON (Updated September 14, 2022; 59 lines)
> 8. `designing-for-iphone-duo` — Live DocC JSON (New September 9, 2026; 249 lines)
> **Cross-Referenced Official Structural Specs:** `materials` (Sept 9, 2025), `layout` (Sept 9, 2026), `windows` (June 9, 2025), and Apple Developer Technology Overview `Adopting Liquid Glass` (WWDC25/26).

---

## 1. Apple’s Eight Fundamental Design Principles (`design-principles`)

*Reintroduced June 8, 2026 (WWDC26 Session 250: [Principles of great design](https://developer.apple.com/videos/play/wwdc2026/250)).*

**Meta-Principle:** There is no single formula for applying these principles; they operate as decision-making tools to weigh competing priorities based on how people think, feel, and interact with the world.

| # | Principle | Symbol (HIG) | Core Mandate | Actionable Sub-Principles & Rules |
|---|---|---|---|---|
| **1** | **Purpose** | Three concentric circles | **Make something meaningful.** | **Create value:** Continuously verify at every stage what the product is for and whether the design serves that purpose.<br>**Keep focused:** Prioritize the most important features aligned with actual user intent and make them great; a clear use helps users meet goals.<br>**Find new ways to solve the problem:** Investigate existing solutions; avoid merely recreating them; define what differentiates the product and express it in the design. |
| **2** | **Agency** | Person with outstretched arms & legs | **Let people do things their own way.** | **Stay out of the way:** Get people directly to the task or content; keep the interface unobtrusive and present only when needed.<br>**Give people the freedom to explore:** Avoid locking users into rigid flows or modes. When a guided flow is necessary, make it easy to skip or escape to reach the main experience quickly.<br>**Help people recover from mistakes:** Make actions reversible and state restoration easy. Forgiveness invites exploration; recovering from the unexpected must not cost people their time or work. |
| **3** | **Responsibility** | Two people clasping hands | **Act in people’s best interest.** | **Be fully transparent about what your product does and why:** Establish trust from the first interaction. State app intentions clearly; provide a clear rationale when requesting permissions; clearly disclose what data is collected and how it is used.<br>**Keep people’s information safe:** Collect only what is strictly required for functionality; handle data with care; anticipate misuse or harm and engineer protections against abuse and unintended consequences. |
| **4** | **Familiarity** | House | **Build on what people know.** | **Use concepts that people know:** Ground interfaces in established physical-world metaphors and familiar digital software patterns.<br>**Keep visuals and interactions consistent:** Once an element’s appearance or behavior is established, apply it uniformly throughout the design so users learn faster and predict outcomes.<br>**Provide clear feedback:** Signal control availability, indicate content state changes, and use standard system patterns for alerts and choices to keep people informed and in control. |
| **5** | **Flexibility** | Intersecting perpendicular double-headed arrows | **Adapt to diverse contexts and needs.** | **Design for everyone:** Account for diverse experiences, perspectives, and needs; prioritize accessibility from the start; inclusive design improves the experience for all.<br>**Preserve a person’s context:** Maintain consistent, predictable positions for content and controls across platforms and configurations; use natural animations to ease transitions.<br>**Consider a variety of input methods:** Support as many inputs as possible (voice, touch, keyboard, pointer, spatial, etc.) so people choose what works best.<br>**Approach every platform with intention:** Every supported platform deserves equal care so the app feels polished and native wherever it runs. |
| **6** | **Simplicity** | Pair of scissors | **Be clear and direct.** | **Include just what’s necessary:** **Simplicity is not minimalism.** Keep important capabilities close by while letting unnecessary elements fall away; every element must earn its place.<br>**Be concise:** Choose the exact minimum words needed to convey a concept or label a control—simplest phrasing is most universal and helpful.<br>**Establish hierarchy:** Make form and function readily apparent via recognizable controls and consistent structure so users always know where they are and what comes next. |
| **7** | **Craft** | Drawing compass | **Care about every detail.** | **Quality sets the tone:** Be deliberate with visuals, smooth animations, precise wording, and thoughtful audio.<br>**Experiment and iterate:** Prototype early, test new approaches, discard what fails, refine to a high bar, and test in real-world settings for durability, reliability, and performance.<br>**Maintain your craft:** Shipping is not the finish line; continuously update interfaces to current platform capabilities and design patterns. |
| **8** | **Delight** | Heart | **Make it human.** | **Identify the emotion you want to inspire:** Match emotional tone to domain (e.g., fitness → energize; meditation → calm; game → thrill).<br>**Create defining moments:** Treat every touchpoint—from a button press to an error message—as an opportunity to express product character.<br>**Don’t mistake delight for decoration:** Never let delight obstruct core task completion; balance practical touches vs. whimsy to fit the overall aesthetic.<br>**Consider the whole:** Delight is emergent—the cumulative sum of freedom to act, safety to explore, familiar metaphors, and seamless context transitions. |

---

## 2. Unified Design System Philosophy (WWDC25/26): Liquid Glass & Concentricity

*Synthesized from `materials`, `layout`, `windows`, `Adopting Liquid Glass`, WWDC25 Sessions 219 ([Meet Liquid Glass](https://developer.apple.com/videos/play/wwdc2025/219)) & 356 ([Get to know the new design system](https://developer.apple.com/videos/play/wwdc2025/356)).*

### 2.1 The Three Structural Pillars of the Unified Design System

1. **Hierarchy (Functional Layer vs. Content Layer)**
   - **Liquid Glass** forms a distinct, floating functional layer exclusively for navigation and controls (tab bars, sidebars, toolbars, sheets, popovers, action sheets) perched *above* the content layer.
   - Real-time optical properties—refraction, reflection, lensing, and adaptive translucency—let content scroll and peek underneath without losing control legibility.
   - **Content layer separation:** Never use Liquid Glass in the content layer (e.g., app backgrounds, static cards). Use **standard materials** (`ultraThin`, `thin`, `regular`, `thick`) for structure *within* the content layer.
   - **Sole content-layer exception:** Transient interactive control elements (e.g., active slider thumbs, toggle knobs) temporarily morph into Liquid Glass during user interaction to emphasize interactivity.
   - **Scroll edge effects:** Scroll views automatically blur and reduce opacity of content scrolling beneath system bars to maintain legibility. Register custom floating bars with `safeAreaBar(edge:alignment:spacing:content:)` (SwiftUI) or `UIScrollEdgeElementContainerInteraction` (UIKit).
   - **Background extension effects:** Full-screen backgrounds extend edge-to-edge underneath sidebars, toolbars, and tab bars. When scaling would hide key image detail behind a sidebar/inspector, mirror and blur it under the adjacent chrome via `backgroundExtensionEffect()` (SwiftUI), `UIBackgroundExtensionView` (UIKit), or `NSBackgroundExtensionView` (AppKit).

2. **Harmony (Dynamic, Hardware-Aligned, Cross-Platform)**
   - Liquid Glass unifies iOS, iPadOS, macOS, watchOS, and tvOS (complementing visionOS’s adaptive `glass` material) while respecting each platform’s ergonomics and input model.
   - Dynamically adapts luminosity, refraction, and tint to underlying light/dark content, element overlap, focus state, and user settings (preferred Liquid Glass look, Reduce Transparency, Increase Contrast, Reduce Motion).
   - Hardware curvature informs software geometry across the entire system (concentricity).

3. **Consistency (System Framework Inheritance)**
   - Standard components in SwiftUI, UIKit, and AppKit automatically adopt Liquid Glass, morphing transitions (buttons morphing into menus/popovers), focus treatments, scroll edge effects, and accessibility adaptations upon rebuilding against current SDKs.
   - Remove custom backgrounds on system navigation/control containers (`NavigationStack`, `NavigationSplitView`, `titleBar`, `toolbar(content:)`, `UINavigationBar`, `UITabBar`, `UIToolbar`, `UISplitViewController`, `NSToolbar`, `NSSplitView`) so they do not obstruct Liquid Glass or scroll edge effects.
   - **Custom Liquid Glass APIs (use sparingly):** `glassEffect(_:in:)` (SwiftUI), `UIGlassEffect` (UIKit), `NSGlassEffectView` (AppKit). Wrap multiple custom glass elements in `GlassEffectContainer` to optimize rendering performance and enable fluid shape morphing.
   - **Temporary compatibility opt-out:** Set `UIDesignRequiresCompatibility` in Info.plist to build with the latest SDK while preserving prior-SDK appearance during migration.

### 2.2 Liquid Glass Variants, Dimming Rules & Standard Materials (`materials`)

| Material Layer | Variant / Thickness | Optical Behavior & Exact Usage Rules |
|---|---|---|
| **Liquid Glass** *(Functional Layer)* | **Regular** *(Default)* | Blurs and adapts background luminosity for legibility (darkens over dark content, lightens over light content). Use for most system components, text-heavy elements (alerts, sidebars, popovers), or unpredictable backgrounds. |
| **Liquid Glass** *(Functional Layer)* | **Clear** | Highly translucent; maximizes visibility of visually rich media backgrounds (photos/videos). **Dimming rule:** If underlying media is bright, add a **dark dimming layer at 35% opacity**; omit dimming if background is sufficiently dark or when using AVKit standard media controls (which supply their own dimming layer). |
| **Standard Materials** *(Content Layer — iOS, iPadOS, tvOS)* | `ultraThin` / `thin` / `regular` *(default)* / `thick` | Thicker = more opaque = stronger contrast for fine text/details; thinner = more translucent = preserves background context. **tvOS mapping:** `ultraThin` = full-screen light scheme; `thin` = partial overlay light scheme; `regular` = partial overlay neutral; `thick` = partial overlay dark scheme. |
| **Vibrancy** *(iOS, iPadOS)* | Labels: `label`, `secondaryLabel`, `tertiaryLabel`, `quaternaryLabel`<br>Fills: `fill`, `secondaryFill`, `tertiaryFill`<br>Separators: `separator` | Always use vibrant system colors on top of materials. **Rule:** Avoid `quaternaryLabel` on `thin` and `ultraThin` materials (insufficient contrast). |
| **Standard Materials** *(macOS)* | `NSVisualEffectView.Material` + `BlendingMode` (`behindWindow` vs `withinWindow`) | Vibrant versions of all system colors. Inactive windows automatically disable vibrancy so they visually recede behind main/key windows. |
| **Spatial Glass** *(visionOS)* | System `glass` (unmodifiable) + `thin` / `regular` / `thick` custom + 3 vibrancy tiers | **No Dark Mode setting:** `glass` automatically adapts to ambient physical & virtual luminance. Custom separations: `thin` = interactive controls/selected items; `regular` = section separation (sidebars, grouped tables); `thick` = dark element distinct atop `regular`. Vibrancy: `label` (standard text), `secondaryLabel` (footnotes/subtitles), `tertiaryLabel` (inactive, non-critical legibility only). |
| **Modal Materials** *(watchOS)* | Default modal sheet material | Retain default translucent material backgrounds on full-screen modal sheets (with thinner material buttons + vibrant labels) to orient users and separate controls from content. |

### 2.3 Concentricity Principle & Hardware-Informed Geometry

- **Definition:** Nested rounded shapes (device bezels → windows → sheets/popovers/sections → toolbars/Live Activities → controls/buttons) share a **common mathematical center point** for their corner radii, producing even margins and optically smooth curvature without corners poking into parent arcs or creating visual tension.
- **Core Geometric Rule:** Do not hard-code fixed corner radii on nested elements inside rounded containers (hardware display corners, sheets, grouped cards, Live Activities, toolbars). Compute concentric curvature relative to the enclosing container shape.
- **Exact Platform APIs:**
  - **SwiftUI:** `ConcentricRectangle` (supports per-corner configuration and `.concentric(minimum:)`), `.containerShape(_:)`, `ContainerRelativeShape`, `rect(corners:isUniform:)`, and `GeometryProxy.concentricCornerRadii(in:)` for custom `Canvas`/`Path` rendering.
  - **UIKit:** `cornerConfiguration` / `UICornerConfiguration`.
- **Systemwide Geometric & Architectural Updates (WWDC25/26):**
  - **Controls:** Rounder forms matching hardware corners; new **extra-large** control size for roomier labels/accents; standard glass button styles (`glass`, `glassProminent`, `glass(_:)` in SwiftUI; `glass()`, `prominentGlass()`, `clearGlass()`, `prominentClearGlass()` in UIKit; `NSButton.BezelStyle.glass` in AppKit).
  - **Lists, Tables, Forms:** Increased row height, generous padding, rounder grouped section corners; **section headers use title-style capitalization** (no longer forced ALL CAPS); adopt SwiftUI grouped `Form` style.
  - **Sheets & Action Sheets:** Increased sheet corner radius; **half sheets are inset** from display edges so content peeks through, transitioning to more opaque when expanded to full height; **action sheets originate inline from their triggering control** (allowing interaction elsewhere while active—must specify source via `confirmationDialog`, `sourceView`/`sourceItem`, or `beginSheetModal`).
  - **Navigation & Search:**
    - Adaptive tab bar ↔ sidebar via `sidebarAdaptable` (SwiftUI) / `UITabBarController.Mode.tabSidebar` (UIKit).
    - iOS tab bar auto-minimization on scroll via `.tabBarMinimizeBehavior(.onScrollDown)`.
    - Semantic search tab separated at trailing end via `Tab(role: .search)` (SwiftUI) / `UISearchTab` (UIKit); on iOS, search field sits in bottom toolbar and slides up with keyboard; on iPad, search sits in upper-trailing toolbar.
  - **App Icons (Concentric & Layered):** Standardized grid across devices; square source masked by system to concentric rounded rectangle (iOS, iPadOS, macOS), rectangular with concentric edges (tvOS), circular mask (watchOS, visionOS); composed of solid semi-transparent layers (foreground/middle/background) in **Icon Composer**; 6 system appearances on iOS/iPadOS/macOS (default light, dark, clear light/dark, tinted light/dark).

---

## 3. Comprehensive Cross-Platform Comparison Matrix (All 7 Apple Platforms)

| Dimension | iOS (iPhone) | iPhone Duo (Foldable iPhone) | iPadOS (iPad) | macOS (Mac) | visionOS (Apple Vision Pro) | watchOS (Apple Watch) | tvOS (Apple TV) |
|---|---|---|---|---|---|---|---|
| **Display & Form Factor** | Medium, high-res handheld display. | **Dual displays** (wider/shorter outer + larger inner) connected by a **center hinge**; 2 front cameras (outer corner always visible; inner under-display hidden until active). | Large, high-res tablet display. | Large, high-res desktop/laptop display; multi-display & **Sidecar** (iPad extension); **Mac with touch display** models supported. | Infinite 3D spatial canvas via passthrough cameras; virtual planes (`window`), 3D bounds (`volume`), full spaces. | Small, high-res wrist-worn display with **Always On** capability. | Very large, high-res stationary TV display (60 pt V / 80 pt H overscan safe area). |
| **Ergonomics & Viewing Distance** | Held in 1 or 2 hands; portrait & landscape; **≤ 1–2 feet** viewing distance; middle/bottom display = easiest thumb reach. | Same handheld iOS ergonomics + **6+ device poses** (closed, book/partially folded, flat on surface, standing on edges). Asymmetrical reach with edge controls. | Handheld, placed on surface, or on stand; typically **within ~3 feet**. | Stationary at desk/table. On **touch-display Mac**, user reaches forward → touch used for **brief, intentional interactions**, not sustained work. | Worn on head; camera-mediated vision. Default window placed **~2 meters** away (~3 m apparent width). Head-relative placement (sit/stand/recline). Content brought to user. **Age 13+ only; safety-critical.** | Worn on wrist; **≤ 1 foot** on wrist raise; opposite hand operates; Always On viewable when wrist dropped; usable while moving. | Stationary across room, typically **≥ 8 feet** away; users may also move around room while interacting. |
| **Primary Inputs** | Multi-Touch gestures, virtual keyboard, Voice/Siri. | Multi-Touch gestures, virtual keyboard, Voice/Siri (inherits all iOS inputs). | Multi-Touch, virtual keyboard, physical keyboard, pointing device/trackpad, **Apple Pencil**, Voice; **combined multi-mode input**. | **Keyboard + pointing device** (high pixel precision); trackpad gestures; **touch-display Mac gestures** (brief); Siri, Voice Control, game controller. | **Eyes (gaze) + indirect hand gestures** (tap/pinch with hands resting in lap/sides). | **Digital Crown** (vertical nav/inspection), tap/swipe/drag in motion, **Action button** (eyes-free), Shortcuts. | **Siri Remote** (fluid touch/click gestures), game controller, Voice/Siri, companion device apps. |
| **Secondary / Sensor Inputs** | Personal data, gyroscope, accelerometer, spatial interactions, biometrics, location. | Same as iOS + hinge fold state & camera active state (`ReservedRegion`). | Same sensor suite; combined Pencil + touch/keyboard workflows. | Keyboard-only workflows; touch-expanding controls on touch-display Mac. | **Direct hand touch** (nearby, brief only); VoiceOver, Switch/Dwell Control, Guided Access, Head Pointer. | GPS, blood oxygen, heart sensors, altimeter, accelerometer, gyroscope. | Focus engine navigation (`focusable(_:)`, `UIFocusItem`); multiuser profile switching. |
| **Interaction Duration & Multi-App Pattern** | **1–2 min** quick checks to **1+ hour** media/games; multiple open apps with frequent switching. | Same as iOS + seamless outer↔inner continuity and **Split View multitasking** (2 apps on inner display). | Quick actions to **hours** of creation/productivity/media; multiple apps visible simultaneously; inter-app drag & drop. | **Minutes to hours** of deep work; many apps onscreen concurrently; frequent active↔inactive switching. | Fluid shift between **Shared Space** (multi-app side-by-side) and **Full Space** (single immersive app). | **< 1 minute** glanceable bursts; frequent Always On glances; complications/notifications/Siri used **more than the app itself**. | **Hours-long** deep single-app immersion + **Picture-in-Picture** for secondary video/app. |
| **Windowing & Multitasking Model** | Full-screen single-app (no user-managed desktop windows); size classes handle portrait/landscape/mirroring. | Single pane outer ↔ expanded multi-pane inner; Split View multitasking on inner; `ArrangementView` (split/overlay) + `NavigationSplitView`. | **2 modes:** Full screen (app switcher) or **Windowed** (free continuous resize, overlapping, remembered size/pos, leading window controls). | Free multi-window desktop; Frame + Body (+ rare bottom bar); **3 states:** Main (1/app), Key (1/screen), Inactive; full-screen spaces. | **Default Window** (glass plane, 1280×720 pt, dynamic scale), **Plain Window**, **Volume** (3D box, glowing baseplate, fixed or dynamic scale); free 3D placement & resize. | Single-screen full-bleed app + full-screen modal sheets; vertical scrolling / vertical paging via Digital Crown; no multi-window. | Full-screen focus-driven single app + PiP overlay; no multi-window. |
| **Navigation & Chrome Architecture** | Floating Liquid Glass tab bar (auto-minimizes on scroll, semantic search tab) & toolbars; minimal onscreen controls. | **Vertical side controls** (Dynamic Island → Status → Toolbar → Tab bar) on outer & inner-landscape; **horizontal bars only on inner-portrait**; Split View puts bars on outer edges. | Floating Liquid Glass sidebars/tab bars (`sidebarAdaptable`), **Menu bar** (iPadOS 26), split views + inspectors; avoid window-control collision on leading edge. | Global **Menu bar**, customizable toolbars, split views + trailing inspectors, Dock menus; keep control density unchanged even on touch-display Macs. | Familiar 2D UI in windows + **ornaments** (controls only, max +1 extra on volumes); supplemental views open in **adjacent windows**, not ornaments. | Flat/shallow hierarchy; **Digital Crown** vertical scroll/screen switch; ≤ 3 glyph or ≤ 2 short-text buttons per row. | Edge-to-edge cinematic UI; **focus system** highlights & expands focused item; 2–9 col focus grids (40 pt H / 100 pt min V spacing). |
| **Material / Surface System** | Liquid Glass (Regular/Clear) + 4 standard content materials (`ultraThin`–`thick`) + Dark Mode. | Same as iOS (Liquid Glass + standard materials + Dark Mode). | Liquid Glass (Regular/Clear) + 4 standard materials + Dark Mode. | Liquid Glass + AppKit `NSVisualEffectView` materials (`behindWindow`/`withinWindow`); vibrancy disabled when inactive. | Adaptive **`glass`** (no Dark Mode setting; adapts to physical + virtual light) + `thin`/`regular`/`thick` custom + 3 vibrancy levels. | Minimal Liquid Glass (auto via watchOS 10+ standard APIs); translucent material on modal sheets; background color conveys info. | Liquid Glass on focus (Apple TV 4K 2nd gen+) & system UI (Top Shelf, Control Center) + 4 standard materials. |
| **Key System Features** | Widgets, Home Screen quick actions, Spotlight, Shortcuts, Activity views. | All iOS features + **Reserved Regions** (outer camera/Dynamic Island, active inner camera, fold), `ArrangementView`, `Device Hub`, `ToolbarOverflowMenu`. | Multitasking, Widgets, Drag and drop, Menu bar, pinch-to-new-window (`UIWindowScene.ActivationInteraction`). | Menu bar, File management, Going full screen, Dock menus, Sidecar, iPhone Mirroring. | Shared/Full Space, Passthrough (Digital Crown), Spatial Audio, SharePlay + **Spatial Personas**. | Complications, Notifications, Always On, Watch faces, Action button, Siri/Shortcuts. | TV app integration, SharePlay, Top Shelf, TV provider accounts, Picture-in-Picture. |

---

## 4. Deep-Dive Platform Architectures

### 4.1 Designing for iOS (`designing-for-ios`)

- **Core Identity:** Personal, ubiquitous companion for staying connected, gaming, media, task completion, and personal data tracking anywhere on the go.
- **Display & Ergonomics:**
  - Medium-size, high-resolution display.
  - Held in **one or both hands**, switching freely between portrait and landscape.
  - Typical viewing distance: **no more than 1–2 feet**.
  - **Reachability ergonomics:** Controls in the **middle or bottom** of the screen are significantly easier and more comfortable to reach than top-edge targets → **always support swipe gestures to navigate back and swipe actions on list rows**.
- **Inputs:** Multi-Touch gestures, virtual keyboards, voice/Siri; frequently integrates personal data, gyroscope & accelerometer, and spatial interactions.
- **App Interactions:** Dual-mode duration—**1–2 minutes** (checking updates, social media, data tracking, messaging) up to **1+ hour** (web browsing, games, media). Users keep many apps open and switch frequently.
- **Core System Features:** Widgets, Home Screen quick actions, Spotlight, Shortcuts, Activity views.
- **Mandatory Best Practices:**
  1. **Minimize onscreen chrome:** Limit visible controls so users focus on primary content/tasks; keep secondary actions discoverable with minimal interaction.
  2. **Seamless appearance adaptation:** Support orientation changes, Dark Mode, Dynamic Type, and all size-class combinations (including resizable iPhone Mirroring on Mac).
  3. **Ergonomic hand-hold support:** Place frequent controls in lower/middle reach zones; support back-swipe and row-swipe actions.
  4. **Zero-friction platform data integration (with permission):** Leverage Apple Pay, biometric authentication (Face ID / Touch ID), and location services to avoid forcing manual data entry.

---

### 4.2 Designing for iPadOS (`designing-for-ipados` + `windows` + `layout`)

- **Core Identity:** Combines power, mobility, and flexibility for media, games, detailed productivity, and content creation.
- **Display & Ergonomics:**
  - Large, high-resolution display.
  - Used **handheld, resting on a surface, or mounted on a stand**; viewing distance varies with posture, typically **within ~3 feet**.
- **Inputs:** Multi-Touch gestures, virtual keyboard, attached physical keyboard, pointing device/trackpad, **Apple Pencil**, and voice. Users frequently **combine multiple input modes simultaneously** (e.g., touch + Apple Pencil, keyboard + pointer).
- **App Interactions:** Quick actions through hours-long immersion in creation, productivity, media, or games. Multi-app simultaneous viewing and inter-app drag and drop are core expectations.
- **Core System Features:** Multitasking, Widgets, Drag and drop, Menu bar (new in iPadOS 26), resizable windows.
- **Windowing Architecture (`windows` + `adopting-liquid-glass`):**
  - Two user-selected modes in Multitasking & Gestures settings:
    1. **Full screen:** App fills display; users switch apps (or multiple windows of the same app) via App Switcher.
    2. **Windowed:** Continuous fluid resizing down to a minimum size (not locked to preset widths); multiple overlapping windows onscreen; system remembers window size and position across launches.
  - **Window controls collision rule:** Windowed apps display leading-edge window controls in the toolbar. Shift leading toolbar buttons inward when window controls appear so they are never covered.
  - **Gesture-based window spawning:** Support pinch-to-expand content into a new window (`collectionView(_:sceneActivationConfigurationForItemAt:point:)` or `UIWindowScene.ActivationInteraction`); for single-file preview without custom windows, use `QLPreviewSceneActivationConfiguration` (requires multiwindow support).
- **Mandatory Best Practices:**
  1. **Elevate content via large canvas:** Minimize modal interfaces and full-screen transitions; keep controls reachable yet unobtrusive.
  2. **Calibrate density to distance & input:** Scale content size and density based on viewing distance (~3 ft) and active input mode.
  3. **Multi-modal input first:** Support Multi-Touch, physical keyboard/trackpad, Apple Pencil, and hybrid multi-mode interactions.
  4. **Universal adaptability & Mac readiness:** Adapt seamlessly across orientations, all 4 size-class combinations (compact/regular × W/H), multitasking states, Dark Mode, Dynamic Type, and effortless execution on macOS.

---

### 4.3 Designing for macOS (`designing-for-macos` [Oct 28, 2026] + `windows` + `layout`)

- **Core Identity:** Spacious, high-power, flexible environment for deep productivity, media, and gaming with multiple apps running simultaneously.
- **Display & Ergonomics:**
  - Large, high-resolution display; extendable across external displays and iPad via **Sidecar**.
  - Generally used **stationary on a desk or table**.
  - **Touch-Display Mac Ergonomics (Added Oct 28, 2026):** On a Mac with a touch display, users must **reach forward** to touch the screen—consequently, touch is used for **brief, intentional interactions** rather than sustained work.
- **Inputs:**
  - **Primary:** Physical keyboard + high-precision pointing device (mouse/trackpad) for pixel-perfect selection/editing.
  - **Secondary:** Trackpad gestures, **touch-display Mac gestures**, Siri, Voice Control, connected game controllers.
- **App Interactions:** A few minutes of quick tasks to several hours of deep concentration; users keep many apps open simultaneously and expect clean visual/behavioral transitions between active and inactive states.
- **Core System Features:** The menu bar, File management, Going full screen, Dock menus.
- **Windowing Architecture (`windows` + `layout`):**
  - **Anatomy:** Frame (title bar, window controls, toolbar) + Body + rare Bottom bar (status bar only, e.g., Finder item/disk counts—never critical actions).
  - **Three Window States:**
    1. **Main:** Frontmost document/primary window of an app (**max 1 per app**).
    2. **Key (Active):** Accepts keyboard/user input (**max 1 onscreen at a time**). Usually the front app’s main window, but can be a floating panel (Colors/Fonts become key only when clicking title bar or text input). Clicking Dock icon brings all app windows forward, making only the most recently accessed window key.
    3. **Inactive:** Background window.
  - **Visual State Distinctions:** Key window shows colored close/minimize/zoom controls; inactive & non-key main windows show gray controls. **Inactive windows disable vibrancy** so they visually recede. Custom windows MUST replicate these state cues.
  - **Layout Safe Zones:** Never put critical controls/information at the **bottom edge** of a window (users frequently drag windows partially off the bottom of the screen); avoid placing content behind the **camera housing** at the top edge (`NSPrefersDisplaySafeAreaCompatibilityMode`).
- **Mandatory Best Practices:**
  1. **Flatten hierarchy:** Use large displays to expose more content in fewer nested levels and with less modality while maintaining comfortable, strain-free density.
  2. **Full window freedom:** Allow resizing, hiding, showing, moving, and distraction-free full-screen mode.
  3. **Complete Menu Bar coverage:** Expose *all* app commands through the menu bar.
  4. **Keyboard acceleration:** Support comprehensive keyboard shortcuts and keyboard-only workflows.
  5. **High-precision interactions:** Enable pixel-accurate selections and edits.
  6. **Touch-Display Mac Input Rule (Oct 28, 2026):** Support standard gestures on trackpads and touch-display Macs. **Use larger tap targets and controls that expand on touch** to ease touch interaction, **while keeping default control size and density unchanged** so the UI stays optimized for keyboard and pointing device input.
  7. **Deep personalization:** Allow toolbar customization, configurable window layouts/views, and user-chosen interface colors and fonts.

---

### 4.4 Designing for visionOS (`designing-for-visionos` + `windows` + `layout` + `materials`)

- **Core Identity:** Infinite 3D spatial canvas where virtual windows, volumes, and immersive experiences coexist with physical surroundings.
- **Fundamental Platform Characteristics:**
  - **Space:** Limitless 3D canvas for windows, volumes, 3D objects, and full immersive worlds.
  - **Immersion Spectrum:**
    - **Shared Space (Default):** Multiple apps run side-by-side; users open, close, and reposition windows/volumes freely.
    - **Full Space:** Single exclusive app; supports 3D content blended with physical surroundings, portals into other places, or fully immersive worlds.
    - **Minimum-Immersion Principle:** Choose the *minimum* level of immersion required for each moment; do not default to full immersion.
  - **Passthrough:** Live external camera feed keeping users grounded in physical surroundings; **Digital Crown** adjusts passthrough level continuously.
  - **Spatial Audio:** Acoustic + visual sensing models room acoustics automatically; apps with permission can fine-tune Spatial Audio for custom spatial realism.
  - **Eyes & Hands Input Model:**
    - **Primary (Indirect):** Look at an object with eyes + perform an **indirect gesture** (e.g., pinch/tap) while hands rest comfortably in lap or at sides.
    - **Secondary (Direct):** Touch a nearby virtual object directly with a finger (only when close and for short durations).
  - **Ergonomics & Visual Comfort:**
    - All vision (real & virtual) passes through cameras → **visual comfort is paramount**.
    - System places content **relative to the wearer’s head** regardless of height or posture (sitting, standing, lying down), bringing content *to* the user so they remain physically at rest.
  - **Safety & Age Requirements (Mandatory Important Notice):**
    - Designed to be fit and used **only by individuals 13 years of age or older**.
    - Must **not** be used while operating a vehicle or heavy machinery, nor while moving near physical hazards (balconies, streets, stairs).
  - **Accessibility:** Native support for VoiceOver, Switch Control, Dwell Control, Guided Access, Head Pointer, etc. (built into system UI components automatically).
- **Windowing, Volumes & Spatial Layout Specs (`windows` + `layout`):**
  - **Default Window (`DefaultWindowStyle`):** Upright 2D plane with unmodifiable adaptive **`glass`** material (no Dark Mode setting), close button, window bar, resize controls, optional Share button, tab bar, toolbar, and ornaments.
    - **Default size & placement:** **1280 × 720 pt**, initially positioned **~2 meters** in front of the wearer (apparent width **~3 meters**).
    - **Dynamic scaling (default):** Preserves apparent legibility regardless of distance.
    - **Initial shape:** Match content geometry (e.g., wide for Keynote slides/driving games; tall for Safari/tower-building games) to minimize wasted empty space that obscures surroundings.
    - **Resizing:** Support resizing with explicit **min and max bounds** (never use bounds to disable resizing); horizontally center content at very large sizes.
    - **3D in Windows:** Use sparingly and keep depth shallow/inset; excessive Z-depth clips against window bounds. Use a volume for deep 3D.
  - **Plain Window (`PlainWindowStyle`):** Upright plane without the default glass background.
  - **Volume (`VolumetricWindowStyle`):** Bounded 3D container viewable from any angle; close button and window bar shift dynamically to face the viewer as they walk around.
    - **Scaling:** **Fixed scaling** is the default (for true-to-life real-world dimensions, e.g., retail products); opt into **dynamic scaling** for general legibility/interactability across distances.
    - **Baseplate (visionOS 2+):** System renders a subtle edge glow around the horizontal floor (*baseplate*) when looked at to reveal bounds & resize handles (suppress if content is full-bleed or uses custom baseplate).
    - **Alignment:** Choose floor-parallel (low-interaction viewing) vs. look-angle-tilted (comfortable interaction including while reclining).
    - **2D in Volumes:** Pin 2D labels/controls to 3D areas using **attachments** so perspective shifts stay coherent.
    - **Ornaments on Volumes (visionOS 2+):** Supported via attachment anchors (`topBack`, `bottomFront`, etc.) that stay viewer-relative. **Limit to 1 additional ornament** and never place on the same edge as a toolbar or tab bar.
  - **Ornaments vs. Adjacent Windows Rule:** Ornaments are strictly for app-specific interactive controls (toolbars, playback controls)—**never supplemental content**. Open supplemental views in an adjacent window via `defaultWindowPlacement(_:)`.
  - **Eye-Tracking Target Spacing:** Space interactive controls generously so hover effects never obscure neighbors—place button centers **at least 60 points apart**.
- **Mandatory Comfort & Collaboration Best Practices:**
  1. Keep content within natural field of view, head-relative (no forced head turning or repositioning).
  2. Avoid overwhelming, jarring, overly fast motion, or motion lacking a stationary frame of reference.
  3. Prefer indirect gestures (hands at rest); limit direct gestures to nearby, brief interactions.
  4. Do not encourage excessive physical movement during fully immersive experiences.
  5. Integrate **SharePlay** so participants see **Spatial Personas** together in the same space.

---

### 4.5 Designing for watchOS (`designing-for-watchos` + `layout` + `materials`)

- **Core Identity:** Ultra-streamlined, specialized wrist companion for essential information and timely micro-tasks whether stationary or in motion.
- **Display & Ergonomics:**
  - Small, high-resolution wrist display.
  - Viewed at **≤ 1 foot** when raising wrist; operated with the opposite hand.
  - **Always On display** surfaces key info even when the wrist is dropped.
- **Inputs:**
  - **Digital Crown:** Consistent vertical navigation (scrolling or screen switching) and data inspection across watch face, Home Screen, and apps.
  - **Gestures:** Tap, swipe, drag—must remain reliable while user is in motion.
  - **Action button:** Triggers essential actions eyes-free without looking at the screen.
  - **Shortcuts & On-Device Sensors:** Siri Shortcuts, GPS, blood oxygen, heart function, altimeter, accelerometer, gyroscope.
- **App Interactions:** Frequent Always On glances throughout the day; active app sessions typically last **< 1 minute**. **Crucial platform reality:** Users interact with **complications, notifications, and Siri** *more frequently* than opening the app itself.
- **Core System Features:** Complications, Notifications, Always On, Watch faces.
- **Layout & Material Rules (`layout` + `materials`):**
  - **Side-by-side control cap:** Never exceed **3 glyph buttons** or **2 short-text buttons** in a horizontal row (and only use 2 side-by-side text buttons on non-scrolling screens; full-width text buttons are usually better).
  - **Autorotation for sharing:** Enable `isAutorotating` on views users flip their wrist outward to show others (e.g., images, QR codes) instead of sleeping the display.
  - **Modal sheets:** Retain default translucent system material backgrounds on full-screen modal sheets (thinner material buttons + vibrant labels) to provide context and orientation.
  - **Liquid Glass adoption:** Automatic with minimal changes if adopting watchOS 10+ standard toolbar APIs and button styles.
- **Mandatory Best Practices:**
  1. Design quick, glanceable, **single-screen** interactions completing targeted tasks in 1–2 gestures.
  2. Minimize navigation hierarchy depth; map vertical scrolling/switching to the **Digital Crown**.
  3. Proactively personalize using on-device sensor/context data for what matters *right now* or very soon.
  4. Provide dynamic **complications** on the watch face that deep-link straight into the app on tap.
  5. Deliver timely, actionable **notifications** allowing critical actions without launching the app.
  6. Use **background color** for supporting context and **materials** for hierarchy/sense of place.
  7. Ensure the watch app **functions independently**, complementing notifications/complications with richer detail.

---

### 4.6 Designing for tvOS (`designing-for-tvos` + `layout` + `materials`)

- **Core Identity:** Rich, cinematic, edge-to-edge living-room platform for media, games, fitness, education, and home utilities.
- **Display & Ergonomics:**
  - Very large, high-resolution stationary display.
  - Typical viewing distance: **≥ 8 feet** (often across the room); users may also interact while moving around the room.
- **Inputs:** **Siri Remote** (fluid touch/click gestures), game controllers, voice/Siri, and companion apps on other Apple devices.
- **App Interactions:** Deep, hours-long single-experience immersion alongside **Picture-in-Picture** for simultaneously watching a secondary app/video.
- **Core System Features:** Integrating with the TV app, SharePlay, Top Shelf, TV provider accounts.
- **Layout, Focus & Grid Specifications (`layout` + `materials`):**
  - **Mandatory Overscan Safe Area:** Inset primary content **60 pt from top and bottom** and **80 pt from left and right**.
  - **Focus System:** Focused elements expand and highlight (adopting **Liquid Glass** on Apple TV 4K 2nd gen+ via `focusable(_:)`, `isFocused`, `UIFocusItem`). Always budget padding so focused expansion never overlaps neighbors or titles.
  - **Official tvOS Grid Specifications** (`UICollectionViewFlowLayout` auto-computes columns from width + spacing; **Horizontal spacing = 40 pt**, **Minimum vertical spacing = 100 pt** across all grids; add extra vertical clearance for titled rows):

| Grid Columns | Unfocused Content Width | Horizontal Spacing | Minimum Vertical Spacing |
|---|---|---|---|
| **2-column** | 860 pt | 40 pt | 100 pt |
| **3-column** | 560 pt | 40 pt | 100 pt |
| **4-column** | 410 pt | 40 pt | 100 pt |
| **5-column** | 320 pt | 40 pt | 100 pt |
| **6-column** | 260 pt | 40 pt | 100 pt |
| **7-column** | 217 pt | 40 pt | 100 pt |
| **8-column** | 184 pt | 40 pt | 100 pt |
| **9-column** | 160 pt | 40 pt | 100 pt |

  - **Symmetrical offscreen peeking:** Partially hidden offscreen items must show equal width on both left and right edges to direct focus cleanly.
- **Mandatory Best Practices:**
  1. Support fluid, familiar **Siri Remote** gestures.
  2. Embrace the **tvOS focus system** so users always know where they are and what happens next.
  3. Deliver edge-to-edge artwork, subtle fluid animations, and engaging audio that stay legible and captivating from ≥ 8 feet.
  4. **Multiuser excellence:** Make sign-in easy and infrequent, support shared sign-in, and **automatically switch profiles** when the active viewer changes.

---

### 4.7 Designing for iPhone Duo (`designing-for-iphone-duo`, New Sept 9, 2026)

*First folding iPhone form factor. All `Designing for iOS` patterns still apply; apps built with standard system components and resizable layouts adapt automatically with minimal adjustment. Test all poses using **Device Hub** in Xcode.*

#### Hardware Anatomy & Six Device Poses
- **Outer Display:** Wider and shorter than standard iPhone displays; used when closed. Front-facing camera is in the corner, **always visible**, vertically aligned with side controls, and expands into the **Dynamic Island** for Live Activities.
- **Inner Display:** Larger foldable display with a **center hinge**; front-facing camera sits **behind the display** and remains invisible until active.
- **Device Poses:** Six core poses—closed, fully open (landscape/portrait), partially folded like a book, resting flat on a surface, standing on its edges, etc.
- **Size-Class Rule:** Do **not** build bespoke layouts per pose. Design a **compact-width** layout (outer display) and a **regular-width** layout (inner display) using size classes, layout margins, and `safeAreaInsets`. Allow layouts to expand naturally rather than reinventing the UI on resize.
- **Cross-Display Continuity:** Preserve identical functionality and state between displays; optionally expose one extra hierarchy level on the inner display (e.g., Mail shows list *or* email when closed; shows list leading + email trailing side-by-side when open).

#### Dynamic Layouts & Reserved Regions (`ReservedRegion` / `UIView.ReservedRegion`)
In addition to standard safe areas, iPhone Duo defines **three hardware-driven Reserved Regions** that content avoids covering and system components automatically dodge:

| Reserved Region | Presence Condition | System & Custom Behavior |
|---|---|---|
| **Outer front-facing camera** | **Always present** (expands into Dynamic Island for Live Activities) | System automatically accounts for it along the vertical side-control axis. |
| **Inner front-facing camera** | **Conditional (only when camera is active)** | Invisible when inactive; when activated, UI shifts aside to indicate camera presence. |
| **Folding region** | **Conditional (when partially folded)** | Divides the inner display into multiple usable regions, excluding the center crease area. Alerts, context menus, and sheets automatically relocate off the fold; split views equalize pane widths/margins symmetrically (e.g., Notes shifts from narrow list + wide note when flat to equal 50/50 panes when partially folded). |

- **Fold Adaptation Rules:**
  - Prefer auto-adapting containers (`NavigationSplitView` / `UISplitViewController`).
  - In grid layouts, prefer an **even number of columns** so items split cleanly across the fold.
  - Use `ReservedRegion` (SwiftUI) / `UIView.ReservedRegion` (UIKit) for custom views not automatically moved.
  - **Avoid extreme layout shifts during folding:** Move only what is required for visibility and tapability; dramatic rearrangements or disappearing controls disorient users.

#### Arrangement Views (`ArrangementView` / `UIArrangementViewController`)
Dedicated two-view adaptive layout container (primary + secondary view) responding dynamically to display size, orientation, and reserved regions:
- **Split Arrangement:** Divides space between primary and secondary views—splits **horizontally when wider than tall**, **vertically when taller than wide** (allowed axes can be constrained). Direct upgrade path from `HStack`/`VStack` two-view layouts.
- **Overlay Arrangement:** Layers primary atop secondary normally (like `ZStack`); when **partially folded**, separates the two views to occupy opposite sides of the fold. Secondary view can be collapsed when unneeded.
- **Strict Containment Rule:** **Keep navigation outside of arrangement views.** Wrap `ArrangementView` inside `NavigationSplitView` or `TabView`, never vice versa.

#### Vertical Controls Architecture (Core iPhone Duo Pattern)
- **When Controls Sit Vertically on the Side:**
  - **Outer display:** Always vertical on the trailing side (maximizes vertical content space on the wider/shorter screen).
  - **Inner display in landscape:** Remains vertical on the trailing side (preserves continuous spatial height when opening from outer display).
  - **Exception — Inner display in portrait:** Reverts to standard horizontal top/bottom bars (ample vertical space available).
  - **Split View Multitasking (2 apps on inner display):** Each app places vertical controls along its **outer edge** (left app → left edge; right app → right edge).
- **Hardware-Anchored Asymmetry & RTL Rule:** Vertical controls stay aligned with physical hardware (holding position relative to the outer camera) and **remain on the same physical side even in right-to-left (RTL) languages**. Always use `safeAreaInsets` to protect content against asymmetry on *both* edges (including Split View opposite-edge bars).
- **Exact Top-to-Bottom Vertical Axis Stack Order:**
  1. **Dynamic Island** (top)
  2. **Status Bar**
  3. **Toolbar** (Primary navigation controls like Back/Close at top → prominent actions like Done → remaining items in original groupings; system inserts a vertical gap distinguishing former top-bar vs. bottom-bar items)
  4. **Tab Bar** (bottom)
- **Overflow, Visibility Priority & Bar Compression:**
  - **Default overflow direction:** Toolbar items overflow **bottom to top**.
  - **Customizing priority:** Set `ToolbarItemVisibilityPriority` (SwiftUI) or `UIBarButtonItemVisibilityPriority` (UIKit) at the group level first, then individual items. Keep high-frequency actions (e.g., Compose, New Note) and status-bearing badged items visible longest.
  - **System Overflow Menu:** Merge any custom overflow actions into the system overflow menu (`ToolbarOverflowMenu` / `additionalOverflowItems`). Reserve the ellipsis (`...`) symbol strictly for overflow; use distinct symbols for other menus.
  - **Bar Compression Modes** (`ToolbarVerticalCompressionBehavior` / `UIVerticalBarCompressionBehavior`):
    - **Navigation-focused (Default):** Toolbar compresses into overflow menu; full tab bar stays visible.
    - **Task-oriented:** Tab bar minimizes into a single compact control; full toolbar stays visible.
- **Toolbar Grouping, Labeling & Proximity Rules:**
  - Group related items with `ToolbarItemGroup` / `UIBarButtonItemGroup` instead of manual fixed spacing.
  - **Dual representation required:** Always provide **both a title and a symbol** (`Label` / `UIBarButtonItem`) for every non-text-only item (titles populate overflow menus and expanded forms).
  - **Minimize text-based buttons:** Text labels remain in a horizontal bar; prefer symbols wherever clear.
  - **Control proximity in multi-pane layouts:** Controls targeting a non-trailing pane stay with *that* pane rather than moving to the trailing vertical edge (e.g., in Mail, email-list controls remain above the leading pane while individual-email actions sit vertically on the trailing edge).
  - **Full-width barless exception:** Non-scrolling immersive/visual UIs without bars may span full display width (clearing Dynamic Island & status bar)—e.g., Calculator reorganizes from 4 cols × 5 rows (iPhone 16 portrait) to **5 cols × 4 rows** on iPhone Duo outer display. Hybrid layouts may extend hero headers/backgrounds full-width while keeping scrollable content inset.
- **Games on iPhone Duo:** May lock to portrait or landscape, but must **fill the screen across every pose**, preserve consistent text/control sizes, and **adapt aspect ratio rather than letterboxing/pillarboxing** (if padding is unavoidable, fill it with artwork to feel full screen).

---

## 5. Master Anti-Pattern Catalog ("Avoid / Don't" Rules)

### 5.1 Design Principles Anti-Patterns
- **Don’t confuse simplicity with minimalism:** Removing essential tools hurts utility; remove only what does not earn its place.
- **Don’t lock users into rigid flows or inescapable modes:** Always provide skip/escape paths on guided flows and easy undo/state recovery.
- **Don’t collect unnecessary data or request permissions without rationale:** Violates Responsibility; only collect strictly needed data with upfront transparency.
- **Don’t mistake delight for decoration:** Whimsy or ornamental effects must never impede core task completion.
- **Don’t treat shipping as the finish line or treat secondary platforms as afterthoughts:** Every platform deserves intentional native craft and ongoing updates.

### 5.2 Liquid Glass, Materials & Concentricity Anti-Patterns
- **Don’t use Liquid Glass in the content layer:** Confuses visual hierarchy (sole exception: transient interactive knobs on sliders/toggles during interaction).
- **Don’t overuse Liquid Glass on multiple custom controls or layer Liquid Glass on top of Liquid Glass:** Distracts from content and degrades UX/performance.
- **Don’t apply custom backgrounds to standard navigation/control containers** (`NavigationStack`, `NavigationSplitView`, `UITabBar`, `UIToolbar`, `UINavigationBar`, `NSToolbar`, sheets, popovers): Blocks Liquid Glass and scroll edge effects.
- **Don’t use `clear` Liquid Glass over busy or bright non-media backgrounds without contrast protection:** Reserve `clear` for visually rich media; add a 35% dark dimming layer when underlying media is bright.
- **Don’t choose standard materials by apparent color:** System & accessibility settings alter tint/opacity; always pick by semantic role and use vibrant system colors on top.
- **Don’t use `quaternaryLabel` vibrancy on `thin` or `ultraThin` materials:** Fails legibility/contrast.
- **Don’t hard-code corner radii on nested elements** inside rounded containers/sheets/Live Activities/toolbars: Breaks concentricity and creates visual tension.
- **Don’t mix text and icons inside toolbar items sharing a single glass pill background.**
- **Don’t hide only the inner view of a toolbar item** (leaves an empty ghost pill): Hide the entire toolbar item (`hidden(_:)` / `isHidden`).
- **Don’t leave section headers in ALL CAPS:** System convention is title-style capitalization.

### 5.3 Layout & Windowing Anti-Patterns
- **Don’t base layouts on device type (idiom) or orientation:** Always branch on **size classes**, layout margins, and `safeAreaInsets`.
- **Don’t drop app functionality when size classes shrink:** Adjust how much is immediately visible (e.g., sidebar ↔ tab bar, overflow menus), never remove core features.
- **Don’t distort aspect ratio of background artwork when scaling to new window ratios:** Scale proportionally to fill.
- **Don’t create custom window frames or window controls** or use the developer term *"scene"* in user-facing copy (always say *"window"*).
- **Don’t spawn new windows excessively by default:** Causes clutter and disorientation; offer "Open in New Window" via context/File menus unless multi-window is core to the action (e.g., Mail Compose).

### 5.4 Platform-Specific Anti-Patterns
- **iOS:** Don’t crowd small screens with secondary controls; don’t force users to stretch to top edges without swipe-back / swipe-row alternatives; don’t force manual entry when biometrics/Apple Pay/location can assist.
- **iPadOS:** Don’t use heavy modal sheets or full-screen transitions where the large canvas allows inline/split presentation; don’t let leading toolbar buttons collide with windowed-mode window controls.
- **macOS:** Don’t place critical controls or information at the bottom edge of a window (often dragged offscreen) or behind the top camera housing; **don’t enlarge overall control sizes or reduce information density for touch-display Macs** (only expand on touch / widen tap targets while preserving pointer/keyboard density).
- **visionOS:** Don’t use opaque backgrounds in standard windows (feels constricting and cuts off surroundings); don’t force full immersion when a window or volume suffices; don’t place UI outside comfortable head-relative FOV or force sustained/distant direct gestures; don’t display jarring/fast motion without a stationary frame of reference; don’t put supplemental content in ornaments (use adjacent windows) or place >1 extra ornament / co-locate an ornament with a toolbar/tab bar on a volume; don’t pack buttons closer than **60 pt** center-to-center; don’t use min/max window bounds to disable resizing; never design experiences encouraging physical movement in unsafe spaces or targeting children under 13.
- **watchOS:** Don’t build deep multi-level navigation hierarchies; don’t place more than **3 glyph buttons** or **2 short-text buttons** side-by-side (or 2 text buttons on scrolling screens); don’t strip default translucent material backgrounds from full-screen modal sheets; don’t assume users will open the full app more than using complications/notifications.
- **tvOS:** Don’t place primary content outside the **60 pt V / 80 pt H** overscan safe area; don’t pack focusable items tightly without expansion clearance; don’t use asymmetrical offscreen peeking; don’t force frequent re-authentication across multiuser household profiles.
- **iPhone Duo:** Don’t design bespoke layouts per device pose or reinvent the UI on resize; don’t use fixed widths or display-specific dependencies; **don’t override default vertical bar placement**; **don’t put navigation containers inside an `ArrangementView`**; **don’t make extreme/jarring layout shifts while folding**; don’t use odd column counts when an even grid splits cleanly over the fold; don’t add manual fixed toolbar spacing instead of `ToolbarItemGroup`; don’t place a custom overflow menu alongside the system overflow menu or reuse the ellipsis (`...`) for non-overflow menus; don’t omit titles on symbol-only toolbar items; don’t default to letterboxing/pillarboxing games without attempting aspect-ratio adaptation (or artwork padding).
