# Apple Human Interface Guidelines — Motion, Haptics, Accessibility, Generative AI & System Experiences

> **Authoritative Reference Report** synthesized directly from live Apple HIG DocC JSON (`developer.apple.com/tutorials/data/design/human-interface-guidelines/*.json`, verified through October 2026 updates) and cross-checked against the December 2026 Markdown HIG mirror (`realmaitreal/Human-Interface-Guidelines`).

## Scope & Primary Sources Audited

| # | HIG Page / Slug | Latest HIG Change Log | Cross-Checked Supporting Pages |
| --- | --- | --- | --- |
| 1 | **Motion** (`motion`) | Sep 9, 2025 (Liquid Glass) | `accessibility` (Reduce Motion), `feedback` |
| 2 | **Playing haptics** (`playing-haptics`) | May 7, 2024 (Apple Pencil Pro) | Raw DocC video abstracts (all 9 iOS patterns), `feedback` |
| 3 | **Accessibility** (`accessibility`) | Jun 9, 2025 (Assistive Access, Switch Control, Nutrition Labels) | `typography` (Dynamic Type), `color`, `dark-mode`, `materials` (Liquid Glass) |
| 4 | **VoiceOver** (`voiceover`) | Mar 7, 2025 (New dedicated page) | `accessibility` |
| 5 | **Generative AI** (`generative-ai`) | Jun 8, 2026 (Refining results, generation feedback, model selection) | `machine-learning` (Explicit/Implicit feedback, Mistakes, Corrections, Confidence, Attribution, Limitations) |
| 6 | **Widgets** (`widgets`) | Oct 13, 2026 (Apple HomeView, watchOS specs) | Raw DocC footnote (`* More Space`), `live-activities` |
| 7 | **Live Activities** (`live-activities`) | Oct 13, 2026 (Limited width layouts, updated platforms/specs) | `widgets` |
| 8 | **Notifications** (`notifications`) | Oct 24, 2023 (watchOS double tap) | `managing-notifications` (Focus, interruption levels, marketing rules) |
| 9 | **Controls** (`controls`) | Jun 10, 2024 (New page) | `widgets`, `live-activities` |
| 10 | **Playing audio** (`playing-audio`) | Jun 21, 2023 (visionOS Spatial Audio) | `feedback` (watchOS loading indicator rule) |

---

## Quick-Reference Master Thresholds, Ratios & Limits

| Domain | Metric / Rule | Exact HIG Specification | Source Page(s) |
| --- | --- | --- | --- |
| **Accessibility — Contrast** | Normal text (`<= 17 pt`, any weight) | **4.5:1** minimum (WCAG Level AA / Accessibility Inspector) | `accessibility` |
| **Accessibility — Contrast** | Large text (`>= 18 pt`, any weight) | **3:1** minimum | `accessibility` |
| **Accessibility — Contrast** | Bold text (any size) | **3:1** minimum | `accessibility` |
| **Accessibility — Contrast** | Custom FG/BG colors (especially small text) | **4.5:1** strict floor; strive for **7:1** | `dark-mode` |
| **Accessibility — Materials** | Clear Liquid Glass over bright content | Add dark dimming layer at **35% opacity** | `materials` |
| **Accessibility — Text Scaling** | Enlargement headroom | At least **200%** (general); **140%** (watchOS) | `accessibility` |
| **Accessibility — Type Sizes** | Default / Minimum custom type size | iOS/iPadOS **17 / 11 pt**; macOS **13 / 10 pt**; tvOS **29 / 23 pt**; visionOS **17 / 12 pt**; watchOS **16 / 12 pt** | `accessibility` |
| **Accessibility — Controls** | Default / Minimum hit target size | iOS/iPadOS **44×44 / 28×28 pt**; macOS **28×28 / 20×20 pt**; tvOS **66×66 / 56×56 pt**; visionOS **60×60 / 28×28 pt**; watchOS **44×44 / 28×28 pt** | `accessibility` |
| **Accessibility — Spacing** | Padding around controls | **~12 pt** (with bezel); **~24 pt** around visible edges (without bezel) | `accessibility` |
| **Motion — Games** | Consistent default frame rate | **30–60 fps** | `motion` |
| **Motion — visionOS** | Dangerous oscillation frequency to avoid | **~0.2 Hz** sustained oscillation | `motion` |
| **Widgets — Margins** | Standard / Tighter grouping margins | **16 pt** standard; **11 pt** tighter content groupings (smaller on Mac desktop, Lock Screen, StandBy) | `widgets` |
| **Widgets — Typography** | Minimum readable font size | **>= 11 pt**; Dynamic Type **Large to AX5** (iOS/iPadOS/visionOS) | `widgets` |
| **Widgets — Animation** | Max data-update transition duration | **<= 2 seconds** | `widgets` |
| **Widgets — visionOS** | User spatial scaling range | **75% to 125%** | `widgets` |
| **Widgets — Apple HomeView** | Modular face widget capacity | Up to **4** small system widgets (shared household face) | `widgets` |
| **Live Activities — Duration** | Recommended maximum active span | **<= 8 hours** | `live-activities` |
| **Live Activities — Post-End** | Lock Screen / Mac menu bar / Smart Stack retention | Up to **4 hours** default; recommended custom dismissal **15–30 minutes** (Dynamic Island & CarPlay remove immediately) | `live-activities` |
| **Live Activities — Layout** | Lock Screen standard margin | **14 pt** | `live-activities` |
| **Live Activities — Layout** | Limited-width (landscape Dynamic Island) target | **28×28 pt** diameter circle | `live-activities` |
| **Live Activities — Layout** | Dynamic Island Minimal concurrent limit | Up to **3** active (1 attached + up to 2 detached) | `live-activities` |
| **Live Activities — StandBy** | Full-screen tap scaling | **2×** scale of Lock Screen presentation | `live-activities` |
| **Live Activities — Animation** | Max update transition duration | **<= 2 seconds** (no animations on Always-On reduced luminance) | `live-activities` |
| **Notifications — Actions** | Max custom action buttons | Up to **4** buttons (iOS/iPadOS/macOS detail view & watchOS Long Look) | `notifications` |
| **Notifications — Time Sensitive** | Relevance window | Event happening **now or within 1 hour** | `managing-notifications` |
| **Notifications — watchOS** | Long Look system-matching content background | **White at 18% opacity** (default is transparent) | `notifications` |
| **Playing Audio — watchOS** | Recommended media encoding | **64 kbps HE-AAC** | `playing-audio` |

---

## 1. Motion (`motion`)

**Core Principle:** Motion conveys status, provides feedback and instruction, and enriches visual experiences—never overshadowing content. System components automatically include motion and adapt it to accessibility settings and input methods.

### Liquid Glass & Input-Method Motion Adaptation (Sep 9, 2025)
- System components using **Liquid Glass** modulate motion intensity by input modality:
  - **Direct touch interaction:** Greater emphasis to reinforce a tactile feel.
  - **Trackpad / pointer interaction:** More subdued motion effect.

### Best Practices & Feedback Rules
1. **Purposeful, non-gratuitous motion:** Never add motion just for decoration. Excessive or gratuitous animation distracts users and can cause disconnection or physical discomfort.
2. **Make motion optional (never single-channel):** Never rely on motion alone to communicate critical information. Pair visual motion with **haptics** and **audio** alternatives.
3. **Realistic, gesture-faithful physics & continuity:** In nongame apps, motion must match user gestures and physical expectations (e.g., a view revealed by sliding down from the top should not dismiss by sliding to the side).
4. **Brevity and precision:** Brief, precise feedback animations feel lightweight and convey status better than prominent, slow animations (e.g., game success feedback; visionOS Photos panorama expanding quickly and smoothly into view).
5. **Avoid motion on high-frequency UI interactions:** System controls already provide subtle micro-animations. For custom frequently tapped controls, avoid extra motion that forces users to wait or pay attention repeatedly.
6. **Interruptibility / Cancellability:** Always let users cancel or bypass motion; never block user input until an animation finishes, especially for recurring animations.
7. **Animated SF Symbols:** On SF Symbols 5+, use built-in symbol animations (`Symbols` / `SymbolEffect`) where appropriate for SF Symbols or custom symbols.

### Games & Platform Performance
- **Default frame rate:** Maintain a consistent **30 to 60 fps** by default across every supported platform using the device's graphics capabilities (users should not need to tweak settings first).
- **Power / performance customization:** Let players customize visual quality for performance or battery life (e.g., switching power modes when an external power source is detected).

### Platform Considerations
- **iOS, iPadOS, macOS, tvOS:** No additional page-specific considerations beyond core rules and Reduce Motion.
- **visionOS (Critical Comfort Rules):**
  - Combines motion with **depth** to provide look/hover feedback on interactive elements.
  - **Avoid peripheral motion:** Avoid moving elements at the edges of the field of view—peripheral motion causes distraction and vection (feeling that you or the room is moving). If peripheral movement is unavoidable in an immersive experience, match the moving object's **brightness level** to the rest of visible content.
  - **Large virtual object movement:** Objects large enough to occlude most/all of passthrough feel like part of the physical room. When moving them (even when the user drags a window), **increase translucency** (to let passthrough show through), **lower contrast**, and keep window sizes reasonably small.
  - **Use fades to relocate objects:** If an object's travel path communicates nothing useful, fade it out, relocate it, and fade it back in rather than translating it across space.
  - **Avoid rotating a virtual world:** Even subtle, user-controlled world rotation disrupts stability. Use **instantaneous directional changes during a quick fade-out** instead.
  - **Provide a stationary frame of reference:** Contain motion inside a stationary area; avoid moving the entire surrounding environment (e.g., automatic camera travel in games).
  - **Avoid sustained oscillation—especially around ~0.2 Hz:** Humans are acutely sensitive to **0.2 Hz** oscillation (motion sickness trigger). If oscillation is unavoidable, keep amplitude low and make content translucent.
- **watchOS:**
  - Prefer SwiftUI animations; WatchKit image sequences use `WKInterfaceImage`.
  - **Non-customizable easing:** All layout- and appearance-based animations on watchOS automatically apply built-in start/end easing that **cannot be disabled or customized**.

### Reduce Motion & Flashing Safety (Cross-Reference from `accessibility`)
When **Reduce Motion** is active, apps and games must reduce automatic and repetitive animations (zooming, scaling, peripheral motion) and follow Apple's 5 concrete motion-reduction rules:
1. **Tighten animation springs** to reduce bounce effects.
2. **Track animations directly** with users' gestures (1:1 interactive tracking).
3. **Avoid animating depth changes** in z-axis layers.
4. **Replace transitions in x-, y-, and z-axes with fades** (cross-fade transitions).
5. **Avoid animating into and out of blurs.**

For video/media safety: respond to **Dim Flashing Lights** (`MediaAccessibility` Flashing lights) and respect **`isVideoAutoplayEnabled`** / **Animated images** settings (never autoplay audio/video without discoverable start/stop controls).

### API References (`motion`)
- SwiftUI: `Animating views and transitions` (`tutorials/swiftui/animating-views-and-transitions`)
- WatchKit: `WKInterfaceImage` (`documentation/watchkit/wkinterfaceimage`)
- WWDC: WWDC24 10145 (*Enhance your UI animations and transitions* — zoom transitions, SwiftUI-animated UIKit), WWDC24 10151 (*Create custom visual effects with SwiftUI*), WWDC23 10078 (*Design considerations for vision and motion*).

---

## 2. Playing Haptics (`playing-haptics`)

**Core Principle:** Haptics engage touch to reinforce physical familiarity and complement visual and auditory feedback.

### Hardware & Device Support
- **iPhone:** Standard UI components (switches/toggles, sliders, pickers) play system haptics automatically; apps also use `UIFeedbackGenerator` and `Core Haptics`.
- **Apple Watch:** Taptic Engine plays built-in haptic patterns (`WKHapticType`) paired with audible tones; **Apple Watch Series 4+** adds linear haptic detents on the **Digital Crown** (e.g., table view scrolling).
- **Mac (Force Touch / Magic Trackpad):** `NSHapticFeedbackPerformer` plays haptics during drag operations or force clicks (e.g., changing media playback speed).
- **External Input Devices:**
  - **Game controllers** on iPadOS, macOS, tvOS, and visionOS (`Core Haptics` — *Playing Haptics on Game Controllers*).
  - **Apple Pencil Pro** and compatible trackpads connected to supported iPad models.

### Best Practices
1. **Preserve documented semantic meanings:** Never repurpose a standard system haptic pattern to mean something else. Use a generic pattern or build a custom haptic instead.
2. **Maintain strict causal consistency:** Every haptic must reinforce a clear cause-and-effect relationship (e.g., never reuse a "mission failed" haptic for "level complete").
3. **Harmonize visual, auditory, and tactile feedback:** Match a haptic's **intensity** and **sharpness** to its accompanying animation, and synchronize audio with haptics (*Delivering Rich App Experiences with Haptics*).
4. **Exercise restraint (avoid overuse):** Frequent haptics become tiresome. Often the ideal haptic is one users barely notice consciously, yet miss when disabled. Validate balance via user testing.
5. **Prefer short, discrete haptics in apps:** Long-running haptics work in gameplay flows but dilute meaning and distract in standard apps. On **Apple Pencil Pro**, continuous or long-lasting haptics do not clarify writing/drawing and make holding the pencil unpleasant.
6. **Make haptics optional:** Allow muting/disabling haptics and ensure full usability without them.
7. **Prevent hardware interference:** Haptic physical force can disrupt the **camera, gyroscope, or microphone**—do not let vibrations corrupt capture or sensor sessions.

### Custom Haptics (`Core Haptics`)
Built from two event primitives modulated by two perceptual parameters, plus optional synchronized audio:
- **Event Types:**
  - **Transient:** Brief, compact impulse/tap (e.g., tapping the Lock Screen/Home Screen Flashlight button).
  - **Continuous:** Sustained vibration (e.g., the Lasers effect in Messages).
- **Parameters:**
  - **Sharpness:** Abstracts the sensation waveform from soft/rounded/organic to crisp/precise/mechanical.
  - **Intensity:** Physical strength of the vibration.
- Vary dynamically based on context/input (e.g., heavier landing impact from a tree jump vs. jumping in place; subtle approaching footsteps vs. heavy collision).

### Platform Haptic Catalogs

#### iOS Predefined Patterns (`UIFeedbackGenerator`)
*(Extracted verbatim from live Apple DocC JSON video metadata & alt descriptions)*

| Category | Pattern | Semantic Meaning | Physical Signature (HIG Spec) |
| --- | --- | --- | --- |
| **Notification** | **Success** | Task or action has completed (e.g., depositing a check, unlocking a vehicle). | Series of **2 haptic pulses** of varying duration and strength. |
| **Notification** | **Warning** | Task or action has produced a warning. | Series of **2 haptic pulses** of varying duration and strength. |
| **Notification** | **Error** | An error has occurred. | Series of **4 haptic pulses** of varying duration and strength. |
| **Impact** | **Light** | Collision between small or lightweight UI objects. | Single haptic pulse. |
| **Impact** | **Medium** | Collision between medium-sized or medium-weight UI objects. | Single haptic pulse. |
| **Impact** | **Heavy** | Collision between large or heavyweight UI objects. | Single haptic pulse. |
| **Impact** | **Rigid** | Collision between hard or inflexible UI objects. | Single haptic pulse. |
| **Impact** | **Soft** | Collision between soft or flexible UI objects. | Single haptic pulse. |
| **Selection** | **Selection** | A UI element's values are changing (e.g., picker/wheel scrubbing). | Single haptic pulse. |

#### macOS Force Touch / Magic Trackpad Patterns (`NSHapticFeedbackPerformer`)

| Pattern | Intended Usage |
| --- | --- |
| **Alignment** | Dragged item snaps into alignment with another shape, scales to target dimensions, hits a preferred position, or reaches min/max / start/end of a scrubber. |
| **Level change** | Movement between discrete pressure levels (e.g., pressing harder on fast-forward to step up playback speed). |
| **Generic** | General feedback when Alignment and Level change do not apply. |

#### watchOS Predefined Patterns (`WKHapticType`)

| Pattern | Semantic Meaning |
| --- | --- |
| **Notification** | Something significant or out of the ordinary requires attention (same haptic as arriving local/remote notifications). |
| **Up** | An important value increased above a significant threshold. |
| **Down** | An important value decreased below a significant threshold. |
| **Success** | An action completed successfully. |
| **Failure** | An action failed. |
| **Retry** | An action failed, but the user can retry it. |
| **Start** | An explicitly start/stop activity began (e.g., timer); typically followed later by `Stop`. |
| **Stop** | A previously started activity stopped. |
| **Click** | Dial-clicking sensation for progress at predefined increments/intervals. Overusing `Click` diminishes utility and becomes confusing when clicks overlap. |

### API References (`playing-haptics`)
- `Core Haptics` (`documentation/corehaptics`), `Delivering Rich App Experiences with Haptics`, `Playing Haptics on Game Controllers`
- `UIFeedbackGenerator` (`documentation/uikit/uifeedbackgenerator`)
- `NSHapticFeedbackPerformer` (`documentation/appkit/nshapticfeedbackperformer`)
- `WKHapticType` (`documentation/watchkit/wkhaptictype`)

---

## 3. Accessibility (`accessibility`)

**Core Pillars:** An accessible interface is **Intuitive** (familiar, consistent interactions), **Perceivable** (never relies on a single sense—accessible via sight, hearing, speech, or touch), and **Adaptable** (supports system accessibility features and personalization).

**Auditing & Store Disclosure:**
- Audit interfaces with **Accessibility Inspector** (`documentation/accessibility/accessibility-inspector`).
- Disclose supported accessibility features on the App Store via **Accessibility Nutrition Labels** (App Store Connect help; added Jun 9, 2025).

### 3.1 Vision

#### Text Enlargement & Dynamic Type (`accessibility` + `typography`)
- **Enlargement target:** Allow users to enlarge text by at least **200%** (or **140%** on watchOS), via **Dynamic Type** or custom UI scaling.
- **Dynamic Type platform support:** Supported on **iOS, iPadOS, tvOS, visionOS, and watchOS** (including **Larger Accessibility Text Sizes** AX1–AX5 under *Settings > Accessibility > Display & Text Size > Larger Text*). **macOS does not support Dynamic Type.** Unity games can use **Apple's Unity plug-ins**.
- **Custom fonts & Bold Text:** System fonts automatically support Dynamic Type and **Bold Text**. Custom fonts must explicitly implement Dynamic Type scaling and Bold Text response (`Applying custom fonts to text`).
- **Layout adaptation at large text sizes (`typography`):**
  - Scale meaningful icons along with text (automatic with **SF Symbols**).
  - Keep text truncation to a minimum: show as much useful text at AX5 as at the largest standard size (`numberOfLines = 0` in scrollable areas; avoid truncating unless a detail view exists).
  - Switch horizontal/inline layouts (glyphs, timestamps) to **stacked vertical layouts** and **reduce column counts** when `isAccessibilityCategory` is true.
  - Keep primary elements near the top of the view to preserve hierarchy.
  - Avoid tight leading for 3+ lines of text.
- **Font weight legibility:** Thin custom fonts require larger point sizes than defaults; thicker weights are easier to read at small sizes.

#### Platform Default & Minimum Custom Type Sizes

| Platform | Default Type Size | Minimum Type Size |
| --- | --- | --- |
| **iOS, iPadOS** | **17 pt** | **11 pt** |
| **macOS** | **13 pt** | **10 pt** |
| **tvOS** | **29 pt** | **23 pt** |
| **visionOS** | **17 pt** | **12 pt** |
| **watchOS** | **16 pt** | **12 pt** |

#### Color Contrast Ratios (`accessibility` + `dark-mode`)
Apple recognizes both **WCAG** and **APCA** (Accessible Perceptual Contrast Algorithm). **Accessibility Inspector** evaluates against **WCAG Level AA** thresholds:

| Text Size | Text Weight | Minimum Contrast Ratio | Notes |
| --- | --- | --- | --- |
| **Up to 17 pt** | **All** (non-bold) | **4.5:1** | Standard body/small text floor. |
| **18 pt** (and larger) | **All** | **3:1** | Large text threshold. |
| **All sizes** | **Bold** | **3:1** | Bold text threshold in Accessibility Inspector. |
| **Custom FG / BG colors** (especially small text) | All | **4.5:1** min; **strive for 7:1** | Specified in `dark-mode` HIG for custom color pairs across all appearances. |

- **Increase Contrast fallback:** If default styling does not meet minimums, you **must** supply a higher-contrast color scheme when **Increase Contrast** is enabled.
- **Light & Dark Mode + System Colors (`accessibility`, `color`, `dark-mode`):**
  - Prefer **system-defined dynamic colors**—they ship with accessible variants (e.g., `systemRed` light/dark vs. darker/higher-contrast accessible variants) that automatically respond to Light/Dark Mode and Increase Contrast.
  - For custom colors, define **Light, Dark, Light Increased Contrast, and Dark Increased Contrast** variants. Even single-appearance apps must supply light and dark colors for **Liquid Glass adaptivity** (`color`).
  - **Critical Dark Mode test matrix (`dark-mode`):** Test Dark Mode with **Increase Contrast** and **Reduce Transparency** enabled **both separately and together**. Turning on Increase Contrast in Dark Mode can paradoxically reduce contrast between dark text and a dark background if untested.
- **Reduce Transparency & Liquid Glass (`materials`):**
  - Liquid Glass offers two variants: **`regular`** (blurs and adjusts background luminosity + scroll edge effects; default for text-heavy controls like alerts, sidebars, popovers) and **`clear`** (highly translucent, strictly for components floating over visually rich media like photos/videos).
  - Both variants automatically adapt when users choose a preferred Liquid Glass look in Settings or enable **Reduce Transparency** or **Increase Contrast**.
  - When placing **`clear` Liquid Glass** over bright backgrounds, add a **dark dimming layer of 35% opacity** (not needed over dark content or standard `AVKit` media controls).
- **Differentiate Without Color (`accessibility`, `color`):**
  - Never rely on color alone to convey meaning, interactivity, or state (color-blind users struggle especially with **red-green** and **blue-orange** pairings).
  - Always pair color with distinct **shapes, icons, or text labels** (e.g., green circle with checkmark vs. red octagon with X—never bare green vs. red circles).
  - Consider letting users customize palettes (e.g., chart colors, game characters).

### 3.2 Hearing
- **Text alternatives for audio/video** (with customizable text styling; `Selecting subtitles and alternative audio tracks`):
  - **Captions:** Live-synchronized textual equivalent of all audible info (dialogue + sound effects) for video/audio-only content (e.g., game cutscenes, video clips).
  - **Subtitles:** Live onscreen dialogue in the user's preferred language (TV shows, movies).
  - **Audio descriptions:** Spoken narration of visual-only details inserted during natural audio pauses.
  - **Transcripts:** Complete text of audible and visual info for long-form media (podcasts, audiobooks), ideally with live playback highlighting.
- **Pair audio cues with haptics:** Match success chimes, error tones, and game audio with haptics. On iOS/iPadOS, support **Music Haptics** (`MediaAccessibility`) and **Audio graphs** (`Accessibility`) to represent music and infographics through vibration and texture.
- **Augment audio with visual directional cues:** Crucial in games and spatial apps where audio cues point to off-screen events/targets.

### 3.3 Mobility

#### Platform Control / Touch Target Sizes

| Platform | Default Control Size | Minimum Control Size |
| --- | --- | --- |
| **iOS, iPadOS** | **44×44 pt** | **28×28 pt** |
| **macOS** | **28×28 pt** | **20×20 pt** |
| **tvOS** | **66×66 pt** | **56×56 pt** |
| **visionOS** | **60×60 pt** | **28×28 pt** |
| **watchOS** | **44×44 pt** | **28×28 pt** |

#### Control Spacing / Padding Rules
- **Controls WITH a bezel:** Add about **12 pt** of padding around elements.
- **Controls WITHOUT a bezel:** Add about **24 pt** of padding around the element's visible edges.

#### Gestures, Voice & Assistive Input
- **Simple gestures for frequent actions:** Avoid custom multifinger and multihand gestures for repetitive interactions.
- **Provide onscreen alternatives to every gesture:** Core functionality must be reachable via multiple physical methods (e.g., pair swipe-to-delete with an Edit mode displaying explicit tap-to-delete buttons).
- **Voice Control:** Label all interactive elements accurately so users can speak commands, trigger gestures, and dictate/edit text (`documentation/accessibility/voice-control`).
- **Siri & Shortcuts:** Expose repetitive tasks to Siri, Action button (iPhone/Apple Watch), Home Screen, and Control Center.
- **Mobility assistive technologies:** Explicitly test with **VoiceOver**, **AssistiveTouch**, **Full Keyboard Access**, **Pointer Control**, and **Switch Control** (`Performing accessibility testing for your app`).

### 3.4 Speech
- **Full Keyboard Access:** Allow complete navigation and interaction using a physical keyboard alone. **Never override system-defined keyboard shortcuts** (WWDC21 10120).
- **Switch Control:** Support navigation and actions (selecting, tapping, typing, drawing) via external switch hardware, game controllers, or sound switches (click/pop) (`documentation/accessibility/switch-control`).

### 3.5 Cognitive
- **Simple, familiar interactions:** Prefer system gestures and behaviors over custom gestures users must memorize.
- **Minimize time-boxed / auto-dismissing UI:** Avoid views or controls that auto-dismiss on a timer—they fail users who read slowly or navigate via assistive technologies. Prefer explicit dismissal actions.
- **Game difficulty accommodations:** Offer customizable difficulty (reduced level-completion criteria, adjusted reaction time, control assistance).
- **Audio & video playback control:** Never autoplay audio/video without discoverable, easy-to-act start/stop controls; consider global opt-outs and respect `isVideoAutoplayEnabled` and `Animated images`.
- **Dim Flashing Lights:** For video playback, respond properly to the system **Dim Flashing Lights** setting (`MediaAccessibility` Flashing lights) so the system can calculate, mitigate, and warn about bright frequent flashes.
- **Reduce Motion & blinking safety:** Avoid excessive fast-moving or blinking animations (risk of dizziness or epileptic episodes); implement the 5 Reduce Motion adaptations listed in Section 1.
- **Assistive Access (iOS & iPadOS, added Jun 9, 2025):**
  Streamlined mode for users with cognitive disabilities with large, high-clarity controls. When active:
  1. Surface only core app functionality; remove noncritical workflows and chrome.
  2. Break multistep workflows into a **single interaction per screen**.
  3. **Always ask for confirmation twice** for hard-to-recover destructive actions (e.g., deleting a file).

### 3.6 visionOS Accessibility
- **Assistive features:** Hand **Pointer Control** (ray/pointer extending from hand), Head **Pointer Control** (pointer centered in FOV moved by head rotation), and **Zoom** (floating magnification lens over window content).
- **5 Spatial Comfort Rules:**
  1. Keep UI within the user's FOV; **prefer horizontal layouts over vertical** (avoids neck strain) and avoid rapid attention shifts across distant locations.
  2. Reduce animated object speed and intensity, especially in peripheral vision.
  3. Use gentle camera/video motion; never make users feel the world is moving without their control.
  4. **Never anchor content to the wearer's head** (feels confining and breaks assistive technologies like Pointer Control).
  5. Minimize large, repetitive physical gestures.

> **Note on Legacy iOS Accessibility Settings in the 2025–2026 HIG:** In the March 7, 2025 HIG overhaul, Apple reorganized `Accessibility` around the 5 disability domains (Vision, Hearing, Mobility, Speech, Cognitive), split out `VoiceOver` into its own page, and moved Dynamic Type to `Typography`. Legacy UIKit-era settings such as **Button Shapes**, **On/Off Labels**, **Smart Invert**, and **Prefer Cross-Fade Transitions** are no longer given dedicated subsections on the live `accessibility` page (standard SwiftUI/UIKit system components automatically adopt Button Shapes, On/Off Labels, Smart Invert, and Prefer Cross-Fade Transitions, while `accessibility` covers cross-fade directly under Reduce Motion: *"Replacing transitions in x-, y-, and z-axes with fades"*). Use standard system controls and semantic APIs so all system accessibility toggles work automatically.

---

## 4. VoiceOver (`voiceover`)

**Scope:** Screen reader across all Apple platforms (and Unity apps/games via Apple's Unity plug-ins).

### Descriptions (Alternative Text & Semantics)
1. **Alternative labels for every key interface element:** VoiceOver reads invisible alternative labels aloud. Replace generic system control labels with descriptive, context-specific labels; label all custom elements; keep labels dynamically updated as UI/content changes (`SwiftUI` Accessibility modifiers).
2. **Describe meaningful images—without duplicating context:** Describe only what the image itself conveys; do not repeat adjacent captions or surrounding UI text that VoiceOver already reads.
3. **Charts & infographics:** Provide concise summaries of what the chart conveys AND expose interactive chart behaviors via accessibility APIs (also see `Audio graphs`).
4. **Hide purely decorative elements:** Exclude non-informative/decorative artwork to respect users' time and cut cognitive load:
   - SwiftUI: `accessibilityHidden(_:)`
   - AppKit: `accessibilityElement` (`NSAccessibilityProtocol`)
   - UIKit: `isAccessibilityElement`

### Navigation, Grouping & State Announcements
1. **Unique screen titles & accurate section headings:** The title is the first item announced when landing on a screen; headings let users build a mental model of hierarchy.
2. **Explicit grouping, ordering, and linking:**
   - VoiceOver traverses elements in the active locale's reading order (e.g., **top-to-bottom, left-to-right** in US English).
   - Audit visual-only relationships (proximity, alignment) and declare them programmatically (`shouldGroupAccessibilityChildren` / SwiftUI grouping).
   - **Canonical HIG Do/Don't:** Two side-by-side image+caption cards (mangoes + artichokes):
     - *Incorrect (ungrouped):* VoiceOver reads Image 1 -> Image 2 -> Caption 1 -> Caption 2 (or traps all 4 in a single ambiguous frame).
     - *Correct (grouped):* Each image is grouped with its own caption so VoiceOver reads Image 1 + Caption 1 together, then Image 2 + Caption 2.
3. **Announce visible content and layout changes:** Unexpected layout/content shifts break a blind user's mental map. Always post notifications (`AccessibilityNotification`) when visible UI changes.
4. **Support the VoiceOver Rotor:** Expose headings, links, and custom content types to the rotor (which also invokes the braille keyboard):
   - SwiftUI: `AccessibilityRotorEntry`
   - UIKit: `UIAccessibilityCustomRotor`
   - AppKit: `NSAccessibilityCustomRotor`
   - *(Also referenced via WWDC videos: `AXCustomContent` for progressive disclosure in data-rich apps, and Custom Actions for replacing complex gestures.)*

### Platform Considerations
- **iOS, iPadOS, macOS, tvOS, watchOS:** No additional page-specific considerations.
- **visionOS:** When VoiceOver is enabled, apps/games with **custom gestures do not receive hand input by default** so users can explore via voice without accidentally triggering custom gestures. Users must explicitly opt into **Direct Gesture mode** (which disables standard VoiceOver gestures) for apps to receive direct hand input (`Improving accessibility support in your visionOS app`).

---

## 5. Generative AI (`generative-ai`) & Machine Learning UX (`machine-learning`)

*(Updated June 8, 2026 — includes new guidance on refining results, reassuring generation feedback, and model selection.)*

### 5.1 Core Principles & Responsible Design
- **Non-determinism & responsibility:** Unlike deterministic code, minor input tweaks—or identical repeated inputs—produce different outputs. Design proactively for direct and indirect impacts on individuals, systems, and society.
- **Human agency & control:** Keep people in charge of decisions. Honor in-scope requests, handle sensitive content carefully, let users **dismiss, revert, or retry** unwanted generations/transformations, and clearly mark where AI is used.
- **Inclusion & bias mitigation:** Models favor common training patterns and can amplify stereotypes. **Ask users for needed attributes** (e.g., when generating images/descriptions of people) rather than inferring personal/cultural traits, gender identities, or relationship types. Test across diverse users.
- **Purposeful value & non-AI fallbacks:** Only add generative AI where it delivers clear value (time savings, communication, creativity). When AI is complementary rather than essential, preserve a great non-AI experience when unavailable or opted out (e.g., Genmoji complements regular emoji; Apple Intelligence notification summaries complement reading notifications directly).

### 5.2 Transparency & Anti-Deception
- **Disclose AI clearly:** Always communicate when and where AI is used so users make an informed choice.
- **Zero anthropomorphic deception:** **Never trick someone into thinking they are interacting with—or viewing content authored by—a human** when it is actually AI. Comply with regional AI disclosure regulations.
- **Set realistic expectations upfront:** Explain capabilities and known limitations early (brief tutorials, curated starter prompts/suggestions for open-ended inputs, guidance on getting good results, and explanations when inferior results occur).

### 5.3 Privacy & Consent
- **On-device vs. server-based models:**
  - **On-device models:** Keep user data on-device, respond quickly, work offline.
  - **Server-based models:** Use when higher compute or larger context is required, while processing as much locally as possible and minimizing transmitted payload.
  - **Mandatory server disclosure:** Clearly inform users when data leaves the device, show **what** is shared, and disclose whether data is stored off-device or used for training.
- **Explicit permission & minimization:** Ask permission before accessing personal/sensitive info (personal details, messages, photos, usage data). Use the minimum required data, provide clear opt-out, get **explicit permission** for storage or model improvement, vet third-party privacy practices, watch for outputs inadvertently leaking sensitive info, and observe stricter laws for **apps for kids**.
- **Explain the benefit clearly:** Permission prompts must concisely explain *how* data is used, *what* benefit it gives, and *whether* it trains/improves models.

### 5.4 Models & Datasets
- **Hands-on model evaluation & availability fallbacks:** Evaluate general vs. task-specific models early. Design gracefully for unavailability due to **device compatibility, network access, or battery level** (e.g., `Foundation Models` framework requires a compatible device with Apple Intelligence enabled).
- **Dataset integrity:** Know data provenance and collection methods, verify **licenses** for all third-party data, offer user data choices, ensure diverse representation, and budget evaluation time to mitigate dataset bias and misinformation.

### 5.5 Inputs, Hallucinations & High-Stakes Actions
- **Guide inputs:** Provide diverse, predefined example prompts showing what works well.
- **Hallucination awareness & scoping:**
  - Clearly communicate that AI-generated content **may contain errors** (dates, people, facts presented convincingly).
  - Scope prompts carefully; **avoid asking models for factual info** unless grounded in verified, up-to-date sources.
  - **Never use AI-generated content where a hallucination could misinform and cause harm.**
- **Confirmation before irreversible/consequential actions:**
  - **Avoid automating destructive actions** (e.g., deleting photos) or hard-to-undo actions (e.g., making purchases on a user's behalf).
  - Ask for **explicit confirmation** before taking significant actions on a user's behalf.
  - Follow model-specific acceptable use policies (*Acceptable Use Requirements for the Foundation Models Framework*) and local AI laws.

### 5.6 Outputs, Latency, Streaming/Feedback & Control
- **Refine, revert & acknowledge:** Place **Edit, Undo, Retry, or Adjust** controls directly near generated output. Provide an immediate, clear signal whenever a user's adjustment takes effect to build trust and an accurate mental model.
- **Coach on blocked/undesirable results:** When requests are blocked or fail, explain plainly without shaming and offer better example inputs (e.g., Image Playground displays *"Unable to use that description."*).
- **Adversarial & edge-case safety testing:** Proactively test out-of-scope, poorly phrased, vague, ambiguous, personal, sensitive, controversial, and harmful prompts—both accidental and purposeful misuse.
- **Copyright mitigation:** Build on models with copyright safeguards, curate inputs (e.g., pre-approved prompts), and explicitly instruct models not to mimic copyrighted content or styles.
- **Latency design:** Unlike real-time non-generative models (`ARKit` body tracking, `Vision`), generative models have noticeable latency—design intentional **loading experiences** (`Loading`) or generate in the **background** while users work elsewhere in the app.
- **Specific, reassuring generation feedback (Added Jun 8, 2026):**
  - Replace vague messages (*"Processing..."*) with concrete, contextual progress (*"Finding substitutions for ingredients"*, *"Summarizing key themes from your notes"*).
  - On failure, explain what happened in **plain language** and give a **clear next step**.
- **Alternate versions / Multiple options:** Present multiple meaningfully different candidates when helpful (e.g., Image Playground generating multiple depictions so users pick their favorite).

### 5.7 Continuous Improvement & Architecture
- **Update cadence:** Separate rapid safety updates (e.g., blocked word lists) from regular app updates (fine-tuning, prompt engineering, base model upgrades); thoroughly retest after every update.
- **Voluntary, non-intrusive user feedback:** Place lightweight affordances (e.g., thumbs-up / thumbs-down + optional detailed report) in a clear spot that never interrupts the flow. Always voluntary; act on reports quickly.
- **Swappable model architecture:** Decouple model layers from UI/UX so models can be swapped as capabilities and resource profiles evolve.

### 5.8 Supporting Machine Learning UX Patterns (`machine-learning`)
Referenced directly from `generative-ai` for complete AI UX engineering:
- **5 ML Roles to classify before designing:** *Critical vs. Complementary*, *Private vs. Public* (higher sensitivity = higher accuracy bar), *Proactive vs. Reactive* (proactive has lower user tolerance for mistakes), *Visible vs. Invisible*, *Dynamic vs. Static*.
- **Explicit vs. Implicit Feedback:** Favoriting/social reactions are *implicit* feedback. Make explicit feedback voluntary, use specific consequence-driven labels (*"Suggest less pop music"*, *"Mute politics for a week"*) rather than vague *"Dislike"*, never use bare icons without text, act immediately and persist. Combine multiple implicit signals, prioritize recent input, avoid filter bubbles, and withhold private/sensitive suggestions on shared devices.
- **Calibration:** Use only when required to function; collect minimal data once early; show clear progress; give non-blaming rescue guidance if stalled; confirm completion; allow cancelling anytime without guilt; allow editing/removing calibration data later.
- **Mistakes & Corrections:** Prefer **guided corrections** (selecting from alternatives) over freeform where possible; show automated steps so users know how to adjust; let users correct their corrections; never use corrections to excuse low-quality models.
- **Confidence:** Verify confidence correlates with actual quality before surfacing it. Translate numeric probabilities into human concepts (*"Because you listen to pop music"*), semantic tiers (*"high chance"* / *"low chance"*), or actionable advice (*"Good time to buy"*); only show raw percentages in statistical domains (weather, sports, polling). Gate proactive features behind a minimum confidence threshold.
- **Attribution:** Keep factual and objective—never imply emotional judgment (*"Because you've read nonfiction"*, **not** *"Because you love nonfiction"*). Avoid overly creepy specificity or uselessly vague generalities.

---

## 6. Widgets (`widgets`)

*(Updated Oct 13, 2026 — includes Liquid Glass clear/tinted appearances, visionOS 3D spatial widgets, CarPlay, and Apple HomeView.)*

### 6.1 Widget Families & Supported Contexts

#### System Family Widgets

| Widget Size | iPhone | iPad | Mac | Apple Vision Pro |
| --- | --- | --- | --- | --- |
| **System small** | Home Screen, Today View, StandBy, CarPlay, Apple HomeView | Home Screen, Today View, Lock Screen | Desktop, Notification Center | Horizontal & vertical surfaces |
| **System medium** | Home Screen, Today View | Home Screen, Today View | Desktop, Notification Center | Horizontal & vertical surfaces |
| **System large** | Home Screen, Today View | Home Screen, Today View | Desktop, Notification Center | Horizontal & vertical surfaces |
| **System extra large** | Not supported | Home Screen, Today View | Desktop, Notification Center | Horizontal & vertical surfaces |
| **System extra large portrait** | Not supported | Not supported | Not supported | Horizontal & vertical surfaces |

#### Accessory Family Widgets

| Widget Size | iPhone | iPad | Apple Watch |
| --- | --- | --- | --- |
| **Accessory circular** | Lock Screen | Lock Screen | Complications & Smart Stack |
| **Accessory corner** | Not supported | Not supported | Complications |
| **Accessory inline** | Lock Screen (above clock) | Lock Screen | Complications |
| **Accessory rectangular** | Lock Screen | Lock Screen | Complications & Smart Stack |

*(Not supported in tvOS.)*

### 6.2 Appearances & Rendering Modes (`WidgetRenderingMode`)

| Platform | Full-Color (`fullColor`) | Accented (`accented`) | Vibrant (`vibrant`) |
| --- | --- | --- | --- |
| **iPhone** | Home Screen, Today View, StandBy & CarPlay (background removed) | Home Screen, Today View | Lock Screen, StandBy in Night Mode |
| **iPad** | Home Screen, Today View | Home Screen, Today View | Lock Screen |
| **Apple Watch** | Smart Stack, Complications | Smart Stack, Complications | Not supported |
| **Mac** | Desktop, Notification Center | Not supported | Desktop |
| **Apple Vision Pro** | Horizontal & vertical surfaces | Horizontal & vertical surfaces | Not supported |
| **Apple HomeView** | Home Screen, Modular face (background removed) | Home Screen, Modular face (background removed) | Modular face in Night Mode |

- **Home Screen Appearances (iPhone, iPad, Apple HomeView):** Users select **Light**, **Dark** (both `fullColor`), **Clear** (desaturated + translucency + highlights + **Liquid Glass** material via `accented`), or **Tinted** (desaturated + user tint color via `accented`).
- **Accented Rendering Mode (`widgetAccentable(_:)`):** Removes background and replaces it with tinted effect (Tinted) or **Liquid Glass** (Clear). Divides views into an **accent group** and a **primary group**:
  - iPhone, iPad, Mac: system tints primary and accented content white.
  - Apple Watch: primary content white, accented content in watch face color.
- **Vibrant Rendering Mode (Lock Screen, macOS Desktop, StandBy/HomeView Night Mode):**
  - Pixel **opacity** controls background blur strength (fully transparent lets background pass through unchanged).
  - Pixel **brightness** controls vibrancy/contrast (brighter grays = higher contrast).
  - **Asset rule:** Render text, numbers, and images at **full opacity** using **opaque grayscale values** (white/light gray for primary, darker grays for secondary)—**never varying opacities of white**.
  - **Low-light Night Mode (StandBy & HomeView Modular face):** Monochromatic **red tint** automatically applied below ambient light threshold.
- **Full-Color Images in Clear/Tinted Modes:** Desaturated by default. You may opt specific images into full-color rendering, but do so sparingly—reserve for media (e.g., album art) and size smaller than the widget bounds so it doesn't feel alien on a Clear/Liquid Glass Home Screen.

### 6.3 Design, Layout, Interactivity & Updating Rules
- **Purpose & Glanceability:** Focus on timely, dynamic content directly tied to the app's primary purpose; never replicate an app icon. Don't stretch a small layout to fill a larger size—add useful layers or ship only the sizes that fit. Never mirror widget visuals inside your main app UI.
- **Branding:** Rely on brand colors, type, and stylized glyphs rather than big logos. If a logo is needed (e.g., multi-source content), place a small logo in the **top-right corner**.
- **Authentication:** If signed-out state hides value, state it clearly (e.g., *"Sign in to view reservations"*).
- **Updating Content:** Periodic refreshes only (not real-time; use Live Activities for real-time). Let the system automatically refresh **dates and times** to conserve update budget. Show stale content immediately rather than hiding it behind placeholders; indicate *"last updated"* if needed. Use SwiftUI data-update transitions of **up to 2 seconds**.
- **Interactivity:** Tapping non-interactive areas launches the app directly to the relevant screen (**deep linking**). Buttons and toggles perform simple actions without launching the app—avoid complex app-like layouts. **Inline accessory widgets support only 1 tap target.**
- **Margins & Corner Radius:**
  - Standard margin: **16 pt** for most widgets.
  - Tighter content groupings (graphics, buttons, background shapes): **11 pt**.
  - Smaller margins apply on Mac desktop, Lock Screen, and StandBy.
  - Always align inner rounded shapes to widget corners using **`ContainerRelativeShape`**.
- **Typography:** Prefer SF Pro / system text styles + SF Symbols (custom font sparingly, e.g., large display metric + SF Pro for small text). **Minimum font size: 11 pt.** **Never rasterize text** (breaks scaling and VoiceOver). Supports **Dynamic Type Large to AX5** on iOS, iPadOS, and visionOS with `Font` / `Font.custom(_:size:)`.
- **Previews, Placeholders & Gallery Copy:**
  - Realistic preview (live or realistic simulated data); recognizable placeholder combining static chrome with semi-opaque shapes for loading text/images.
  - Gallery descriptions: start with an **action verb**, use **sentence-style capitalization**, never write *"This widget shows..."* / *"Use this widget to..."* / *"Add this widget"*.
  - Group all sizes of one widget together under a **single description**. Optionally tint the gallery **Add** button with your brand accent color.

### 6.4 Platform-Specific Rules
- **iOS / iPadOS Lock Screen:** 3 styles—inline above clock, circular & rectangular below clock. Support **Always-On display** reduced luminance with sufficient grayscale contrast.
- **StandBy & CarPlay:** Uses **small system family** with **background marked removable**, scaled up (2 side-by-side in StandBy). Minimize rich images/color; maximize large glanceable text; verify red-tinted Night Mode.
- **Apple HomeView (Added Oct 13, 2026):** Uses **small system family**.
  - **Modular face:** Up to **4 widgets**, shared household-wide (can come from different household members' iPhones).
  - **Home Screen:** Personalized per enrolled household member.
- **visionOS (3D Spatial Widgets):**
  - Persistent 3D objects placed on horizontal/vertical surfaces with real-world scale; users can scale **75%–125%**. No systemwide Light/Dark mode (widgets may offer their own theme toggle). Test across all system tint palettes and lighting conditions.
  - **2 Proximity Thresholds (`LevelOfDetail`):** **`simplified`** (distant: fewer details, larger type, **remove interactive buttons/toggles**) vs. **`default`** (nearby: more details, smaller type, interactive). Keep shared anchor elements for continuity.
  - **2 Mounting Styles (`WidgetMountingStyle` / `supportedMountingStyles(_:)`):**
    - **`elevated`** (default): works on horizontal (tilts slightly back + soft shadow) and vertical surfaces (flush like picture frame). Users customize frame width—layout must balance across all system frame widths.
    - **`recessed`**: vertical surfaces only (set back into wall like window cutout); ideal for ambient/editorial/weather content. If restricted to recessed-only, cannot be placed horizontally. Separate `WidgetConfiguration`s are needed to mix mounting policies across widgets.
  - **2 Treatment Styles (`WidgetTexture`):**
    - **`paper`**: print-like solid surface that darkens/brightens entirely with room ambient lighting (e.g., framed Music poster).
    - **`glass`**: layered separation—background adapts softly to lighting while foreground content stays full-color, sharp, and bright regardless of ambient light (e.g., News headlines).
- **watchOS:** Smart Stack widgets default to black background—consider semantic custom backgrounds (e.g., Stocks red/green). Supply relevance signals via **`RelevanceKit`** (location, active workout) to elevate position in the Smart Stack.

### 6.5 Complete Widget Dimensions Specifications

#### iOS Widget Dimensions (pt)

| Screen Size (Portrait, pt) | Small | Medium | Large | Circular | Rectangular | Inline |
| --- | --- | --- | --- | --- | --- | --- |
| 430×932 | 170×170 | 364×170 | 364×382 | 76×76 | 172×76 | 257×26 |
| 428×926 | 170×170 | 364×170 | 364×382 | 76×76 | 172×76 | 257×26 |
| 414×896 | 169×169 | 360×169 | 360×379 | 76×76 | 160×72 | 248×26 |
| 414×736 | 159×159 | 348×157 | 348×357 | 76×76 | 170×76 | 248×26 |
| 393×852 | 158×158 | 338×158 | 338×354 | 72×72 | 160×72 | 234×26 |
| 390×844 | 158×158 | 338×158 | 338×354 | 72×72 | 160×72 | 234×26 |
| 375×812 | 155×155 | 329×155 | 329×345 | 72×72 | 157×72 | 225×26 |
| 375×667 | 148×148 | 321×148 | 321×324 | 68×68 | 153×68 | 225×26 |
| 360×780 | 155×155 | 329×155 | 329×345 | 72×72 | 157×72 | 225×26 |
| 320×568 | 141×141 | 292×141 | 292×311 | N/A | N/A | N/A |

#### iPadOS Widget Dimensions (pt)
*Note: Asterisk (`*`) indicates Display Zoom set to **More Space**.*

| Screen Size (Portrait, pt) | Target | Small | Medium | Large | Extra Large |
| --- | --- | --- | --- | --- | --- |
| 768×1024 | Canvas / Device | 141×141 / 120×120 | 305.5×141 / 260×120 | 305.5×305.5 / 260×260 | 634.5×305.5 / 540×260 |
| 744×1133 | Canvas / Device | 141×141 / 120×120 | 305.5×141 / 260×120 | 305.5×305.5 / 260×260 | 634.5×305.5 / 540×260 |
| 810×1080 | Canvas / Device | 146×146 / 124×124 | 320.5×146 / 272×124 | 320.5×320.5 / 272×272 | 669×320.5 / 568×272 |
| 820×1180 | Canvas / Device | 155×155 / 136×136 | 342×155 / 300×136 | 342×342 / 300×300 | 715.5×342 / 628×300 |
| 834×1112 | Canvas / Device | 150×150 / 132×132 | 327.5×150 / 288×132 | 327.5×327.5 / 288×288 | 682×327.5 / 600×288 |
| 834×1194 | Canvas / Device | 155×155 / 136×136 | 342×155 / 300×136 | 342×342 / 300×300 | 715.5×342 / 628×300 |
| 954×1373 `*` | Canvas / Device | 162×162 / 162×162 | 350×162 / 350×162 | 350×350 / 350×350 | 726×350 / 726×350 |
| 970×1389 `*` | Canvas / Device | 162×162 / 162×162 | 350×162 / 350×162 | 350×350 / 350×350 | 726×350 / 726×350 |
| 1024×1366 | Canvas / Device | 170×170 / 160×160 | 378.5×170 / 356×160 | 378.5×378.5 / 356×356 | 795×378.5 / 748×356 |
| 1192×1590 `*` | Canvas / Device | 188×188 / 188×188 | 412×188 / 412×188 | 412×412 / 412×412 | 860×412 / 860×412 |

#### visionOS Widget Dimensions

| Widget | Size (pt) | Real-World Size at 100% (mm) |
| --- | --- | --- |
| **Small** | 158×158 | 268×268 |
| **Medium** | 338×158 | 574×268 |
| **Large** | 338×354 | 574×600 |
| **Extra large** | 450×338 | 763×574 |
| **Extra large portrait** | 338×450 | 574×763 |

#### watchOS Smart Stack Widget Dimensions (pt)

| Apple Watch Size | Smart Stack Size (pt) |
| --- | --- |
| 40mm | 152×69.5 |
| 41mm | 165×72.5 |
| 42mm | 176×72.5 |
| 44mm | 173×76.5 |
| 45mm | 184×80.5 |
| 46mm | 194×80.5 |
| 49mm (Ultra 1, 2) | 191×81.5 |
| 49mm (Ultra 3, 4) | 198×81.5 |

---

## 7. Live Activities (`live-activities`)

*(Updated Oct 13, 2026 — adds landscape limited-width Dynamic Island layouts, macOS menu bar, CarPlay Dashboard, and watchOS Smart Stack.)*

### 7.1 Cross-Device Propagation
Started on **iPhone or iPad** (`ActivityKit`) and automatically surfaced on:

| Platform / Context | System Location | Notes |
| --- | --- | --- |
| **iPhone & iPad** | Lock Screen, Home Screen, Dynamic Island (iPhone), StandBy (iPhone) | Core native surfaces. |
| **Mac** | **Menu bar** | Uses compact, minimal, expanded presentations; clicking opens **iPhone Mirroring**. |
| **Apple Watch** | Top of **Smart Stack** | Default combines iPhone compact leading + trailing; supports custom watchOS layout + interactive controls. Tapping opens watchOS app (or full-screen iPhone launcher if no watch app). |
| **CarPlay** | **CarPlay Dashboard** | Default combines compact leading + trailing; custom layout via `ActivityFamily.small` (shared with watchOS). **Interactive buttons/toggles are deactivated in CarPlay.** |

*(Not supported in tvOS or visionOS.)*

### 7.2 Mandatory Presentations & Anatomy
Every Live Activity **must** support **Compact, Minimal, Expanded, and Lock Screen**:
1. **Compact (Dynamic Island — 1 active activity):** Leading + trailing views flanking the TrueDepth camera. Must read as one unified piece of info (matching typography/color), kept narrow and **snug against the TrueDepth camera with zero padding** next to the camera to avoid obscuring status bar items. Balance leading/trailing widths; both sides must deep-link to the **exact same screen**.
2. **Minimal (Dynamic Island — 2 to 3 active activities):** Up to **3** concurrent activities—1 attached to the Dynamic Island, 2nd (and 3rd where supported) detached as circular or oval badges. Tap to open app; touch & hold for Expanded. Show **live updated data** (e.g., remaining countdown time) rather than a static logo wherever possible.
3. **Expanded (Dynamic Island — touch & hold):** Enlarged view preserving the **relative placement** of compact/minimal elements for visual continuity. Wrap content tightly around the TrueDepth camera to minimize dead space.
4. **Lock Screen:** Banner at the bottom of the Lock Screen (layout similar to Expanded). On non-Dynamic Island devices, alert updates briefly overlay the Home Screen / other apps as a banner. Standard layout margin: **14 pt**. Verify the system-generated dismiss button contrast (`activitySystemActionForegroundColor(_:)`).
5. **StandBy (iPhone):** Appears in Minimal; tapping transitions to the Lock Screen presentation **scaled up 2×** to fill the screen. Custom Lock Screen background colors extend edge-to-edge; default background blends softly into bezel and lets the system scale slightly larger. Always verify **Night Mode red tint** contrast and keep standard margins so graphics aren't clipped.

### 7.3 Lifecycle, Privacy & Interaction Rules
- **Defined duration:** Track short-to-medium activities **not exceeding 8 hours** with a clear start and end.
- **No ads or promotions:** Strictly ongoing task/event updates.
- **Sensitive data:** Live Activities are visible on Lock Screen and Always-On displays—show innocuous summaries or support redaction preferences.
- **Visual identity & typography:** Match app aesthetic in Light & Dark modes. Display logo marks **without a container** (never the full app icon). Use **large, heavier-weight text (Medium weight or higher)**; use small text sparingly. Never place UI inside your app pointing up to the Dynamic Island.
- **Colors:** Compact, Minimal, and Expanded always have a **fixed opaque black background** (cannot be customized)—use bold foreground colors and tint the **key line color** (visible in Dark Mode around the Dynamic Island) to match content. Custom background colors are only permitted on the Lock Screen (test Light, Dark, and Always-On reduced luminance).
- **Concentric geometry & separation:** Use even margins and **`ContainerRelativeShape`** so elements never poke into rounded corners. Separate content blocks using an **inset rounded container** or **thick separator line**—never draw content flush to the Dynamic Island edge. *(Apple Design Tip: blur nonrounded text in your drawing tool to verify visual optical alignment with curved corners.)*
- **Limited Width (`isDynamicIslandLimitedInWidth`, Added Oct 13, 2026):** In narrow contexts like iPhone landscape Dynamic Island, adapt compact/minimal views to fit inside a **28 pt diameter circle** using short abbreviations or icons. If both sides don't make sense, provide **leading only** and leave trailing empty (the system hides it automatically).
- **Dynamic height:** Shrink/grow Expanded and Lock Screen height dynamically (within 84–160 pt) to match currently available information.
- **Animations:** Maximum duration **2 seconds**; **disabled on Always-On displays** with reduced luminance. Animate existing elements to new positions rather than removing/re-inserting; avoid overlapping collisions (fade non-moving list items out/in).
- **Interactivity:** Deep-link taps directly to the relevant screen. Prefer **at most 1 interactive element** (start/pause/resume or respond to an update) to prevent mis-taps. Because custom watchOS layouts are shared with CarPlay (where controls are deactivated), omit buttons/toggles if the activity is commonly viewed while driving.
- **Lifecycle controls & ending:** Offer an in-app control to stop/unfollow the Live Activity (otherwise users disable Live Activities globally in Settings). Provide an **App Shortcut** to start it (e.g., via Action button). Update only when data changes. Alert sparingly and **never send duplicate push notifications** for the same updates. Use **one rotating dynamic Live Activity** instead of spawning multiple concurrent ones.
- **Immediate ending & retention:** End immediately when the task completes—removed immediately from Dynamic Island & CarPlay; lingers up to **4 hours** on Lock Screen, Mac menu bar, and watchOS Smart Stack. Set a custom dismissal time proportional to duration—**15 to 30 minutes** is adequate for most summaries (e.g., rideshare receipt/tip).

### 7.4 Complete Live Activity Dimensions Specifications (pt)

#### iOS & macOS Dimensions (macOS uses iOS dimensions)

| Screen (Portrait, pt) | Compact (Leading & Trailing) | Minimal (Width Range) | Expanded (Height Range) | Lock Screen (Height Range) | Limited Width |
| --- | --- | --- | --- | --- | --- |
| 430×932 | 62.33×36.67 | 36.67–45×36.67 | 408×84–160 | 408×84–160 | 28×28 |
| 393×852 | 52.33×36.67 | 36.67–45×36.67 | 371×84–160 | 371×84–160 | 28×28 |

#### iPadOS Lock Screen Dimensions

| Screen (Portrait, pt) | Lock Screen (Height Range, pt) |
| --- | --- |
| 1366×1024 | 500×84–160 |
| 1194×834 | 425×84–160 |
| 1012×834 | 425×84–160 |
| 1080×810 | 425×84–160 |
| 1024×768 | 425×84–160 |

#### CarPlay Dimensions & Simulator Test Configurations
- **Verification sizes (pt):** `240×78`, `240×100`, `170×78`.
- **Smart Display Zoom Simulator presets (pt):** Widescreen `1920×720`, Portrait `900×1200`, Standard `800×480`.

#### watchOS Smart Stack Dimensions
Identical to watchOS Smart Stack widget dimensions (`152×69.5` on 40mm through `198×81.5` on 49mm Ultra 3/4; see Section 6.5).

---

## 8. Notifications (`notifications` & `managing-notifications`)

### 8.1 Consent, Anatomy & Communication Types
- **Explicit permission required** before sending notifications (`Asking permission to use notifications`). Users can silence all notifications in Settings (except locale government alerts).
- **Styles:** Banner/view (Lock Screen, Home Screen, Home View, desktop), app icon **badge**, **Notification Center** item.
- **Communication vs. Noncommunication:**
  - **Communication notifications** (calls, messages): adopt SiriKit intents (`INSendMessageIntent`, `UNNotificationContentProviding`). Display **sender's contact avatar badged with a small app icon** and sender/group name in title; Focus delivery is determined by the **sender**.
  - **Noncommunication notifications:** Display large app icon at leading edge; Focus delivery is determined by **interruption level**.

### 8.2 Focus Integration & Interruption Levels (`UNNotificationInterruptionLevel`)
*(Note: Even when Focus delays an alert, the notification itself is immediately available in Notification Center.)*

| Interruption Level | Meaning & Examples | Overrides Scheduled Delivery | Breaks Through Focus | Overrides Ring/Silent (iPhone/iPad) | Special Requirements |
| --- | --- | --- | --- | --- | --- |
| **Passive** | View at leisure (e.g., restaurant recommendation). | No | No | No | — |
| **Active** *(Default)* | Good to know on arrival (e.g., sports score update). | No | No | No | — |
| **Time Sensitive** | Direct immediate impact; event happening **now or within 1 hour** (e.g., account security, package delivery). | **Yes** | **Yes** | No | System explains & offers opt-out on 1st arrival and periodically re-prompts users. |
| **Critical** | Urgent health/safety emergencies (public agencies, health/home safety apps). | **Yes** | **Yes** | **Yes** | **Requires Apple entitlement.** |

### 8.3 Marketing & Promotional Notifications
- **Explicit opt-in required** via an alert/modal describing message types with clear opt-in/opt-out.
- **NEVER use `Time Sensitive`** for marketing/promotional notifications.
- **In-app notification settings screen is mandatory** so users can change informational/marketing choices inside the app.

### 8.4 Content, Actions, Sounds & Badging Rules
- **Best Practices:**
  - Concise, high-value updates only. Never send duplicate notifications for the same event even if ignored.
  - Never instruct users on multi-step tasks to do inside the app (they forget once dismissed); offer notification actions instead.
  - **Use an Alert—not a Notification—for error messages.**
  - **Foreground handling:** System suppresses notification banners while your app is active; surface incoming updates subtly in-context (e.g., increment badge or insert new row in Mail).
  - **Privacy:** Avoid sensitive/confidential data in visible text; always define **`hiddenPreviewsBodyPlaceholder`** (sentence-style, e.g., *"Friend request"*, *"New comment"*, *"Shipment"*) for when users hide previews globally.
- **Typography & Copy:**
  - **Title:** Brief, contextual (headline, event, email subject); **Title-Style Capitalization, NO ending punctuation**. Omit generic titles like *"New Document"* so the system shows your app name instead. Never include your app name or icon in the body/title.
  - **Body:** Complete sentences, **sentence case**, proper punctuation. **Never manually truncate**—the system truncates automatically.
- **Sounds (`UNNotificationSound`):** Optional short, distinctive, professionally produced custom sound or system alert sound. Never rely on sound alone. **You cannot programmatically attach custom vibrations** to notification sounds.
- **Notification Actions (up to 4 buttons):**
  - Short **title-case** outcome-focused labels (no app name, localization-safe).
  - Provide a recognizable trailing **SF Symbol** (or edited custom symbol) for each action.
  - **Never add an action that merely opens the app** (tapping the notification already does that).
  - Prefer nondestructive actions; mark destructive actions properly so the system styles them distinctly and ensure clear context.
- **Badging:**
  - **Unread notification count ONLY**—never weather, dates, stock prices, or game scores.
  - Never use badges as the sole cue for critical info (users can disable badges).
  - Update immediately when read; **setting badge count to `0` clears all related notifications from Notification Center**.
  - **Never draw a fake/custom badge** mimicking the system badge.

### 8.5 watchOS Notifications (Short Look, Long Look & Double Tap)
- **Short Look:** Appears briefly on wrist raise, vanishes on wrist lower (app icon, title, short preview). Keep discreet/private and never rely on it alone for critical info.
- **Long Look:** Detailed scrollable view (swipe or Digital Crown); dismiss by tapping or lowering wrist.
  - **Static vs. Dynamic:** Must supply at minimum a **static** interface (packaged assets; fallback when offline/iPhone unreachable); prefer also supplying a **dynamic** interface (full payload + SwiftUI `Animations`, `SpriteKit`, or `SceneKit`).
  - **System Structure:** Top **sash** (app icon + name; customizable solid color or **blurred translucent sash** over photos) + customizable content area (**transparent** default, **white at 18% opacity** to match system notifications, or brand color) + up to **4 custom action buttons** (shared with iPhone companion categories) + mandatory system **Dismiss** button at the bottom.
- **Double Tap:** Double-tapping executes the **first nondestructive action**. Place the most common response first (e.g., extend parking: *5 min*, *15 min*, *1 hr*).
- **Per-notification management:** Swiping left on Apple Watch offers *Mute 1 Hour* or *Turn off Time Sensitive*.

---

## 9. Controls (`controls`)

*(Introduced Jun 10, 2024 — Control Center, Lock Screen, and iPhone Action button via `WidgetKit` / `AppIntents`.)*

### 9.1 Supported Platforms & Types
- **Platforms:** Supported on **iOS, iPadOS, and macOS**. **Not supported** on watchOS, tvOS, or visionOS.
- **Types:**
  - **Control Button:** Performs an action, deep-links to an app area, or launches a **Locked Camera Capture** experience (`iOS 18+`).
  - **Control Toggle:** Switches between two states (e.g., on/off).

### 9.2 Anatomy & Context Rendering
Every control defines a **symbol** (SF Symbol or custom symbol), a **title**, and an optional **value** (current state):

| System Location | Elements Displayed |
| --- | --- |
| **Control Center** | Symbol; at larger sizes also displays Title and Value. |
| **Lock Screen** | **Symbol only** (symbol must be self-explanatory). |
| **Action Button (iPhone)** | Press shows verb-based hint text; press-and-hold displays **Symbol + Value (if present)** in the **Dynamic Island** using your brand tint color. |

### 9.3 Best Practices & Security Rules
1. **High-value app-less actions:** Prioritize actions useful without launching the app (e.g., starting a Live Activity directly from a control).
2. **Accurate live state:** Update controls on user interaction, on action completion, or remotely via push notifications—reflect in-progress states clearly.
3. **Self-explanatory symbols & dual toggle glyphs:** Because Lock Screen omits titles/values, the symbol must stand alone. Supply distinct on/off symbols for toggles (e.g., `door.garage.open` and `door.garage.closed`).
4. **Symbol animations (`Symbols` / `SymbolEffect`):**
   - Toggles: animate transitions between on and off states.
   - Durational buttons: **animate indefinitely** while the action executes and **stop** when complete.
5. **Brand tint color:** Applied automatically to active/on toggle symbols and to the Action button's Dynamic Island symbol + value.
6. **Configuration & Placeholders:**
   - If parameters are required (e.g., which smart light to toggle), prompt immediately on add via **`promptsForUserConfiguration()`** (always reconfigurable later).
   - Provide **placeholder title/value** text for gallery previews when live title/value is situational.
7. **Action button hint text (`controlWidgetActionHint(_:)`):** Construct with **verbs** explaining what press-and-hold does (e.g., *"Hold for Silent"*, *"Hold for Ring"*).
8. **Lock-screen privacy & authentication:**
   - Redact personal/security-sensitive **title and value** when locked; optionally redact **symbol state** as well (renders symbol in its **off** state).
   - Require device unlock/authentication via **`IntentAuthenticationPolicy`** for security-affecting actions (unlocking house doors, starting cars).

### 9.4 Locked Camera Experiences (`LockedCameraCapture`, iOS 18+)
- Camera apps can launch directly into capture from a Lock Screen / Control Center / Action button control while the device stays locked.
- **Any task beyond capture** (editing, posting, browsing library) requires authenticating and unlocking into the main app.
- **Share the exact same camera UI** between the locked capture extension and the main app for a seamless transition, and provide clear in-app instructions explaining how to add the control.

---

## 10. Playing Audio (`playing-audio`) & Feedback (`feedback`)

### 10.1 Core User Expectations
- **Silence (Ring/Silent switch):** Silences unexpected/nonessential sounds (ringtones, message tones, keyboard clicks, UI SFX, game soundtracks). Only explicitly user-initiated audio plays in silent mode (media playback, alarms, audio/video messaging).
- **Volume:** System volume controls govern all app audio (exception: iPhone ringer volume in Settings). Apps may adjust relative internal mix levels, **never overall system volume**.
- **Headphones:** Connecting headphones **reroutes automatically without interruption**; disconnecting headphones **pauses playback immediately**.

### 10.2 Audio Session Categories (`AVAudioSession.Category`)

| Category | Meaning & Example | Responds to Silent Switch | Mixes with Other Audio | Runs in Background |
| --- | --- | --- | --- | --- |
| **Solo ambient** | Nonessential sound that silences other audio (e.g., game with soundtrack). | **Yes** | No | No |
| **Ambient** | Nonessential sound that lets other audio play (e.g., game allowing user's own music). | **Yes** | **Yes** | No |
| **Playback** | Essential audio (e.g., audiobook, language learning app). | No | Optional (may or may not) | **Yes** |
| **Record** | Recording audio (e.g., voice notes; switch to `Playback` when playing back). | No | No | **Yes** (records) |
| **Play and record** | Simultaneous playback & recording (e.g., audio messaging, VoIP/video calling). | No | Optional (may or may not) | **Yes** (records & plays) |

### 10.3 Controls, Routing & Interruption Etiquette
- **Permit rerouting** (AirPlay, Bluetooth, stereo, car, Apple TV) unless a compelling reason prohibits it; use system **`MPVolumeView`** (customizable slider + output route picker).
- **External audio controls (Control Center / headphones):** Respond **only** when actively playing audio, in an explicit audio context, or connected to Bluetooth/AirPlay—otherwise don't steal controls or halt another app's audio. **Never repurpose** standard audio controls; ignore unsupported commands. Build custom player controls only for non-standard commands (e.g., custom skip intervals, contextual sports scores).
- **Deactivation etiquette:** Always flag temporary audio interruptions with **`notifyOthersOnDeactivation`** so interrupted apps know they can resume.
- **Handling interruptions (`Handling audio interruptions`, `shouldResume`):**
  - Customize interruption handling when needed (e.g., prevent incoming calls from interrupting active recording unless answered).
  - **iPad Smart Folio VoIP privacy rule:** Closing an iPad Smart Folio mutes the microphone and interrupts the session. A VoIP app **must end the call** and must **never auto-restart/unmute** when the Smart Folio reopens.
  - **Resumable vs. nonresumable:** Check `shouldResume` for active media apps (resume after phone call, don't resume if user started a different playlist). Games playing ambient audio without explicit user choice may resume automatically without checking `shouldResume`.

### 10.4 Platform Considerations & Feedback Rules
- **iOS / iPadOS:** Use **`Audio Services`** (`AudioToolbox`) for short system sounds and vibrations.
- **macOS:** Notification sounds **mix with other audio by default**.
- **tvOS:** Audio plays **only when user-initiated** (app/game interactions or calibration); tvOS plays **no sounds for alerts or notifications**.
- **visionOS (Spatial Audio):**
  - **Prefer playing sound:** Silent immersive experiences feel lifeless or broken—design custom sounds for custom UI elements. (Still never rely on sound alone—pair with visual cues for accessibility.)
  - **Now Playing behavior:** Auto-pauses when the Now Playing app's window closes; audio from non-Now-Playing apps can **duck** when the user looks away to another app.
  - **Soundscape primitives:** Combine pervasive **ambient audio** (anchors virtual worlds) with localized **audio sources** (originating from stationary/moving objects or app windows).
  - **Vary repetitive sounds:** Randomize pitch and volume at playback (like the virtual keyboard) instead of bundling duplicate audio files.
  - **Tracked vs. Fixed:** Prefer **tracked** sound (distance/direction respond to movement) for realism; use **fixed** sound (always oriented to wearer) for enveloping experiences like Mindfulness.
- **watchOS:**
  - **Recommended encoding:** **64 kbps HE-AAC**.
  - Embed the system **Now Playing view** (`Adding a Now Playing View`) so users control current/recent watch or iPhone audio without leaving your app.
  - **Feedback rule (`feedback`):** **Avoid indeterminate progress/loading indicators on watchOS**—they imply users must keep staring at the wrist. Reassure them they'll receive a notification on completion instead.

---

## Consolidated Anti-Patterns Checklist (All 10 Domains)

| Domain | Prohibited Anti-Pattern | Required HIG Alternative |
| --- | --- | --- |
| **Motion** | Blocking input until an animation finishes; relying solely on motion; 0.2 Hz oscillation or virtual world rotation in visionOS. | Make animations brief, interruptible, optional (paired with haptics/audio); use fades for relocation/direction shifts; honor all 5 Reduce Motion rules. |
| **Haptics** | Repurposing standard system haptic semantics; continuous haptics on Apple Pencil Pro; vibrating during camera/mic/gyro capture. | Use exact documented `UIFeedbackGenerator` / `NSHapticFeedbackPerformer` / `WKHapticType` meanings; keep app haptics short, discrete, optional, and synchronized. |
| **Accessibility** | Bare color-only status indicators; `< 4.5:1` small-text contrast; `< 28×28 pt` iOS targets; auto-dismissing timers; head-anchored visionOS UI; single confirmation for destructive Assistive Access actions. | Pair color with shape/icon; meet 4.5:1 / 3:1 (and target 7:1 custom); default 44×44 pt (iOS) / 60×60 pt (visionOS) with 12/24 pt padding; explicit dismissal; double-confirm in Assistive Access. |
| **VoiceOver** | Exposing decorative images; ungrouped image+caption pairs; silent dynamic layout changes; custom visionOS hand gestures assuming always-on input. | Hide decorative views; group related children (`shouldGroupAccessibilityChildren`); post `AccessibilityNotification`; support VoiceOver Rotor; respect visionOS Direct Gesture opt-in. |
| **Generative AI** | Disguising AI as human; vague *"Processing..."* spinners; auto-executing destructive/purchase actions; hallucinated unverified facts; mandatory feedback prompts; emotional ML attributions (*"Because you love..."*). | Clear AI disclosure; specific status copy (*"Summarizing key themes..."*); explicit confirmation; Edit/Undo/Retry/Adjust near output; factual attributions; non-AI fallbacks. |
| **Widgets** | Rasterizing text; `< 11 pt` text; mirroring widget chrome inside the app; opaque white-alpha assets in Vibrant mode; *"This widget shows..."* gallery copy; full-bleed full-color photos in Clear mode. | Native SwiftUI text (`>= 11 pt`, Large–AX5); opaque grayscale for Vibrant; action-verb gallery copy; 16/11 pt margins + `ContainerRelativeShape`; reserve full-color images for small media art. |
| **Live Activities** | Showing ads/promotions; exceeding 8h; padding next to TrueDepth camera; drawing edge-to-edge in Dynamic Island; duplicate push notifications; interactive controls in driving/CarPlay layouts. | Focused task updates `<= 8h`; snug against camera; inset containers/thick lines + 14 pt Lock Screen margin; `28×28 pt` limited-width layout; end immediately with 15–30 min custom dismissal. |
| **Notifications** | Using notifications for error messages; `Time Sensitive` for marketing; *"Open App"* action button; non-notification numbers in badges; fake custom badges; truncating body text manually. | Use Alerts for errors; explicit marketing opt-in + in-app settings; up to 4 useful actions (most common nondestructive first for watchOS double tap); unread count only on badges. |
| **Controls** | Ambiguous icons relying on hidden Lock Screen text; unredacted sensitive state on locked devices; unauthenticated security actions; bespoke locked camera UI. | Self-explanatory dual on/off symbols; `SymbolEffect` animations; redact title/value/off-state when locked; `IntentAuthenticationPolicy`; reuse main app camera UI (`LockedCameraCapture`). |
| **Audio** | Hijacking system volume; stealing headphone controls when idle; auto-unmuting VoIP after iPad Smart Folio reopen; indeterminate spinners on watchOS; failing to notify other apps on deactivation. | Mix relative levels only; pick accurate `AVAudioSession.Category`; set `notifyOthersOnDeactivation`; end VoIP on Smart Folio close; use 64 kbps HE-AAC on watchOS. |
