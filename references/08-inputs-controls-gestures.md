# Apple Human Interface Guidelines — Reference Report 08: Selection & Input Controls, Forms, Gestures, Keyboards & Pointer Interaction

> **Scope:** Exhaustive live synthesis of 18 official Apple HIG documents (`text-fields`, `toggles`, `sliders`, `steppers`, `pickers`, `segmented-controls`, `combo-boxes`, `color-wells`, `token-fields`, `digit-entry-views`, `virtual-keyboards`, `entering-data`, `gestures`, `keyboards`, `pointing-devices`, `focus-and-selection`, `drag-and-drop`, `undo-and-redo`), including Liquid Glass updates (June 2025) and macOS touch-display updates (October 2026).

---

## 0. Master Cross-Platform Support Matrix

| HIG Topic / Component | iOS | iPadOS | macOS | visionOS | tvOS | watchOS | Primary Frameworks / APIs |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Text fields** | Yes | Yes | Yes | Yes | Yes (minimize) | Yes (only when needed) | `TextField`, `SecureField`, `UITextField`, `NSTextField` |
| **Toggles** | Switch (list rows only), Toggle Button | Switch (list rows only), Toggle Button | Switch, Mini Switch, Checkbox, Radio Button, Toggle Button | Yes | Yes | Yes | `Toggle`, `ToggleStyle`, `UISwitch`, `NSSwitch`, `NSButton.ButtonType.toggle` |
| **Sliders** | Linear (not for volume) | Linear (not for volume) | Linear (w/ or w/o ticks), Circular | Linear (prefer horizontal) | **No** | Discrete steps or continuous bar | `Slider`, `UISlider`, `NSSlider` |
| **Steppers** | Yes | Yes | Yes (+ Shift-click) | Yes | **No** | **No** | `UIStepper`, `NSStepper` |
| **Pickers** | Compact, Inline, Wheels, Automatic | Compact, Inline, Wheels, Automatic | Textual, Graphical (`NSDatePicker`) | Yes | SwiftUI `Picker` | Wheels, `navigationLink` (Digital Crown) | `Picker`, `DatePicker`, `UIDatePicker`, `UIPickerView`, `NSDatePicker` |
| **Segmented controls** | Single-choice, Momentary | Single-choice, Momentary | Single-choice, Multi-choice, Momentary (+ Spring Loading) | Yes (gaze tooltips for icons) | Yes (focus-selects) | **No** | `.segmented`, `UISegmentedControl`, `NSSegmentedControl` |
| **Combo boxes** | **No** | **No** | **Yes (macOS only)** | **No** | **No** | **No** | `NSComboBox` |
| **Color wells** | Yes | Yes | Yes (+ drag & drop) | Yes | **No** | **No** | `UIColorWell`, `UIColorPickerViewController`, `NSColorWell` |
| **Token fields** | **No** | **No** | **Yes (macOS only)** | **No** | **No** | **No** | `NSTokenField` |
| **Digit entry views** | **No** | **No** | **No** | **No** | **Yes (tvOS only)** | **No** | `TVDigitEntryViewController` |
| **Virtual keyboards** | Yes (+ Custom Input View & Extensions) | Yes (+ Custom Input View & Extensions) | **No** | Separate movable window (direct & indirect) | Linear (Siri Remote), Grid (other), Digit | Large screens only (else Dictation/Scribble/iPhone) | `keyboardType(_:)`, `textContentType(_:)`, `submitLabel(_:)`, `UIKeyboardType`, `UIKeyboardLayoutGuide` |
| **Entering data** | Yes | Yes | Yes (+ expansion tooltips) | Yes (AirPlay secure blur) | Yes (`isSecureDigitEntry`) | Yes | `SecureField`, SwiftUI `Input events` |
| **Gestures** | Standard + 3-finger + Shake | Standard + 3-finger + 4-finger + Shake | Standard (Trackpad/Mouse/Touch display) | Indirect (eye+hand) & Direct (touch) + System Overlays | Standard (Remote / Controller) | Standard + Double Tap (watchOS 11+) | SwiftUI `Gestures`, `UITouch`, AppKit gesture recognizers |
| **Physical keyboards** | Yes (+ FKA) | Yes (+ FKA) | Yes (+ FKA) | Yes (+ FKA, Cmd-hold overlay) | Yes | **No** | `KeyboardShortcut`, `isFullKeyboardAccessEnabled` |
| **Pointing devices** | Yes (basic) | Yes (Liquid Glass Highlight/Lift/Hover, Accessories, Band Select) | Yes (32 pointers, Mouse/Trackpad gestures, Touch hidden controls) | Yes (gaze-context switching, hides during gesture) | **No** | **No** | `UIPointerAccessory`, `UIBandSelectionInteraction`, `NSCursor`/SwiftUI Pointer |
| **Focus & selection** | **No** | Yes (Focus Groups, Halo, Highlight) | Yes (Focus Ring, Highlight) | Yes (Keyboard/Controller focus; Gaze = Hover effect) | Yes (Directional focus, 5 visual states) | **No** | `UIFocusHaloEffect`, `focusGroupIdentifier`, `UIFocusGroupPriority` |
| **Drag & drop** | Yes | Yes (+ multi-item sequential add & flocking) | Yes (+ Finder clippings, inactive window drag, badges, pointers) | Yes (3D/z-axis, drop into empty space via `NSUserActivity`) | **No** | **No** | UIKit Drag and drop, AppKit Drag and Drop, `NSUserActivity` |
| **Undo & redo** | Yes (Shake, 3-finger swipe) | Yes (3-finger swipe, Cmd+Z) | Yes (Edit menu, Cmd+Z / Shift+Cmd+Z) | Yes | **No** | **No** | `UndoManager` |

---

# PART I: SELECTION & INPUT CONTROLS

---

## 1. Text Fields (`text-fields`) & Entering Data (`entering-data`)

### 1.1 Purpose & Scope
- **Text field:** Rectangular area for entering or editing **small, specific pieces of text** (e.g., name, email address).
- **Anti-pattern:** Do not use a text field for large amounts of text — use a **text view** instead.
- **Core Data-Entry Principles (`entering-data`):**
  1. **Pre-gather information automatically:** Gather data from system settings or with permission (location, calendar) rather than asking users to type it.
  2. **Support all available input methods:** Typing, dictation, Scribble, paste, drag and drop, pickers/menus.
  3. **Offer choices over text entry:** Even when a keyboard is present, selecting from a picker, menu, or list is faster and less error-prone than typing.
  4. **Support drag-and-drop and paste** into fields wherever possible.

### 1.2 Visual Layout, Labels, Placeholders & Sizing
- **Placeholder text vs. Labels:**
  - Show placeholder text (e.g., `"Email"`, `"Password"`, `"username@company.com"`) when empty to communicate purpose.
  - Because placeholder text disappears as soon as typing begins, **also include a separate introductory label** to remind people of the field's purpose.
  - Prefill fields with reasonable default values where appropriate to reduce decision-making and speed entry.
- **Field sizing:** Match field width/size to the quantity of anticipated text so people can visually gauge expected input length.
- **Multi-field alignment & spacing:**
  - Stack multiple text fields **vertically** when possible.
  - **Evenly space** fields so each introductory label clearly associates with its field.
  - Use **consistent widths** by logical group (e.g., First/Last Name one width; Address/City another width).
- **Tab order:** Ensure tabbing moves focus in a logical sequence (the system attempts this automatically; customize only when layout order diverges from logical flow).

### 1.3 Line Breaks, Truncation & Expansion Tooltips
- **Default behavior:** Text extending beyond bounds is **clipped**.
- **Configurable alternatives:**
  - Wrap to a new line at the **character** or **word** level.
  - Truncate with an ellipsis (`…`) at the **beginning**, **middle**, or **end**.
- **Expansion tooltips (macOS, including iOS/iPadOS apps running on Mac):** Display full clipped/truncated text in a tooltip when the pointer rests over the field.

### 1.4 Validation, Formatters & Required Data
- **Dynamic validation:** Validate as soon as it makes sense so users don't have to hunt down mistakes after submitting a long form.
- **Context-dependent validation timing:**
  - **Email address:** Validate **when the user switches to another field** (on blur/end editing).
  - **Creating a username or password:** Validate **before the user switches to another field** (live/inline while typing).
  - **Digit-only / constrained fields:** Alert immediately if invalid characters are entered.
- **Number formatters:** Automatically restrict input to numeric values and format display (decimal places, percentages, currency). **Never assume exact visual presentation**, as formatting varies significantly by locale.
- **Required fields & progression:** Make it unmistakable that required data must be provided before proceeding — e.g., **keep a Next or Continue button disabled/unavailable** until all required fields contain valid input.

### 1.5 Secure Text Fields
- **Always** use a secure text field (`SecureField`) for sensitive data (passwords, secrets), obscuring characters with filled circles.
- **NEVER prepopulate a password field.** Always require manual entry or biometric/keychain authentication.
- **visionOS privacy:** System text fields show entered data to the wearer but automatically blur secure text fields when streaming via AirPlay.
- **tvOS:** Use `isSecureDigitEntry` on digit entry views (displays asterisks).

### 1.6 Platform Considerations (Text Fields)
| Platform | Specific Guidance |
| :--- | :--- |
| **iOS, iPadOS** | - Display a **Clear button** in the **trailing end** so users can erase contents with one tap instead of holding Delete.<br>- Use custom images or system buttons (e.g., Bookmarks) in field ends: **leading end** = field purpose/icon; **trailing end** = additional features (clear, bookmarking).<br>- Show the matching **virtual keyboard type** (`keyboardType(_:)` / `textContentType(_:)`). |
| **macOS** | - Use a **Combo Box** (`NSComboBox`) when pairing text input with a predefined list of choices.<br>- Consider **expansion tooltips** for clipped/truncated values. |
| **tvOS** | - Show appropriate keyboard type. **Minimize text entry**; prefer buttons or pickers because text entry on Apple TV is time-consuming. |
| **visionOS** | - Show appropriate keyboard type; secure fields auto-blur over AirPlay. |
| **watchOS** | - **Present a text field only when necessary.** Strongly prefer displaying a list of options rather than requiring text entry. |

---

## 2. Toggles (`toggles`)

### 2.1 Core Semantics & Accessibility
- **Rule:** A toggle chooses between **two opposing states** (e.g., on/off) that affect the state of content or a view.
- **Anti-pattern:** Never use a toggle to choose from a list of items or trigger general actions — use a **pop-up button** or standard button instead.
- **Obvious visual state differences (Color-Blindness Rule):** Make on/off differences unmistakable via color fill, showing/hiding background shape, or inner glyphs (checkmark/dot). **Never rely solely on color** to communicate state.
- **Clear context:** Surrounding context (e.g., list row) or an explicit label must identify what is being toggled.

### 2.2 Exact Decision Rules: Switch vs. Checkbox vs. Radio Button vs. Toggle Button

| Control Type | Platforms | When to Use | Labels & Layout | States Supported | Anti-Patterns / Hard Rules |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Switch** (`UISwitch`, `NSSwitch`, `.switch`) | iOS, iPadOS, macOS, visionOS, tvOS, watchOS | **iOS/iPadOS:** **ONLY inside a list row.**<br>**macOS:** Settings you want to **emphasize** (high visual weight; e.g., enabling/disabling a whole group of settings). Use **mini switch** (`ControlSize.mini` in `GroupedFormStyle`) for single-row settings or subordinate settings under a regular primary switch. | **iOS/iPadOS:** No separate toggle label needed (row provides context). Default green tint works best; custom accent tint only if contrast vs. off-state is clearly perceptible.<br>**macOS:** Window body only. | On, Off | - **iOS/iPadOS:** NEVER use a switch outside a list row.<br>- **macOS:** NEVER place in window frame, toolbar, or status bar.<br>- **macOS:** Don't gratuitously replace existing checkboxes with switches. |
| **Toggle Button** (`ToggleStyle`, `changesSelectionAsPrimaryAction`, `NSButton.ButtonType.toggle`) | All platforms | **iOS/iPadOS:** **Outside of a list** (e.g., Filter button in Phone app's top trailing corner).<br>**All platforms:** Toolbar or chrome toggle actions. | Use an **interface icon** (no explanatory text label on iOS/iPadOS). Indicate state by changing background appearance (e.g., adding/removing blue highlight). | On (highlighted/filled bg), Off (unhighlighted) | - **iOS/iPadOS:** Avoid supplying a text label explaining the toggle button's purpose; let icon + background state speak for itself. |
| **Checkbox** (`NSButton` checkbox style) | macOS | - Single on/off setting.<br>- **Multiple non-mutually-exclusive choices** in a set.<br>- **Hierarchy of settings** (visual alignment along leading edge + indentation clearly communicates parent/child dependencies). | Small rounded square with **title on trailing side** (may omit title in an editable checklist). Optional group introductory label baseline-aligned with the first checkbox. Window body only. | **On** (filled + checkmark), **Off** (empty), **Mixed** (filled + dash/hyphen, `allowsMixedState` — use on parent checkbox when subordinate checkboxes have differing states). | - NEVER place in window frame, toolbar, or status bar.<br>- Don't use checkboxes for mutually exclusive sets of >2 options (use radio buttons). |
| **Radio Button** | macOS | **Mutually exclusive choices** in groups of **2 to 5 options**. (Rarely: a pair of radio buttons for one setting when a single checkbox cannot clearly express the two opposing states.) | Small circular button followed by a label. When laid out **horizontally**, measure the **longest label** and apply that width consistently to every item. Window body only. | **Selected** (filled circle w/ white center dot), **Deselected** (empty circle). (Mixed dash state exists technically but is rarely useful — use a checkbox instead if mixed state is needed.) | - **> ~5 options:** Use a **pop-up button** instead (too many radio buttons overwhelm and waste space).<br>- **Single on/off setting:** Prefer a **checkbox** (presence/absence of checkmark is faster to read).<br>- **Multi-select:** Use **checkboxes**. |

---

## 3. Sliders (`sliders`)

### 3.1 Anatomy & Universal Rules
- **Anatomy:** Track + movable **thumb** between minimum and maximum values. Track fills with color between minimum value and thumb. Optional leading/trailing icons illustrate min/max meaning (e.g., small vs. large image icon).
- **Mandatory familiar directions:**
  - **Horizontal:** Minimum on **leading** side (0%), maximum on **trailing** side (100%).
  - **Vertical:** Minimum at **bottom**, maximum at **top**.
- **Pairing for precision:** When representing a **wide range of values**, consider supplementing a slider with a **text field** (shows exact value + direct entry) and a **stepper** (convenient whole-value increments).
- **Customization:** Track color, thumb image/tint, and min/max icons can be customized when it adds clarity and fits the app's design.

### 3.2 Platform Specifications (Sliders)
- **Not supported in tvOS.**

| Platform | Styles & Visual Specs | Platform-Specific Rules |
| :--- | :--- | :--- |
| **iOS, iPadOS** | Horizontal linear slider. | **Anti-pattern:** **NEVER use a standard slider to adjust audio volume.** Use a system **volume view** (includes volume slider + audio output route picker). |
| **macOS** | 1. **Linear slider** (with or without tick marks): **narrow lozenge thumb**, colored track fill from min to thumb, optional min/max icons.<br>2. **Circular slider** (with or without tick marks): **small circular thumb**, evenly spaced dots around circumference for tick marks. | - **Linear vs. Circular:** Use linear for fixed start/end ranges (e.g., opacity 0–100%). Use **circular** when values **repeat or continue indefinitely** (e.g., rotation 0–360°, or 4 spins = 1440°).<br>- **Live feedback:** Update affected content in real time while dragging (e.g., Dock icon Size).<br>- **Introductory label:** **Sentence-style capitalization** ending with a **colon** (`:`).<br>- **Tick marks & labels:** Use tick marks for scale clarity/precision. Don't label every tick unless necessary — min/max labels suffice for linear scales; add **periodic labels for nonlinear scales** (e.g., Energy Saver). Add a **tooltip** on thumb hover showing current value. |
| **visionOS** | Linear slider. | **Prefer horizontal sliders** — side-to-side gestures are easier than vertical gestures in spatial space. |
| **watchOS** | Horizontal track as either **discrete steps** or a **continuous bar** with tap buttons on each side (`-` / `+` by default). | Create custom side glyphs if needed to communicate purpose (replaces default plus/minus signs). |

---

## 4. Steppers (`steppers`)

- **Definition:** Two-segment control (`-` / `+`) to increase or decrease an incremental value.
- **Critical characteristic:** **A stepper does NOT display its own value.** It must sit immediately next to a field or label showing the current value so the affected value is unmistakable.
- **When to use Stepper vs. Slider vs. Text Field:**
  - **Stepper alone:** Small incremental adjustments requiring only a few taps/clicks.
  - **Stepper + Text Field:** When **large value changes** or specific numbers are likely across a wide range (e.g., Print dialog number of copies).
  - **Slider + Text Field + Stepper:** Wide continuous/numeric ranges where scrubbing, exact readout/typing, and single-unit nudging are all useful.
- **Platform Support:** Supported in iOS, iPadOS, macOS, visionOS (`UIStepper`, `NSStepper`). **Not supported in watchOS or tvOS.**
- **macOS Enhancement:** For large value ranges, consider supporting **Shift-click** to increment/decrement by a larger multiple (e.g., **10×** the default increment).

---

## 5. Pickers (`pickers`)

### 5.1 Selection Control Decision Matrix (List Length)
| List Size | Recommended Component | Why |
| :--- | :--- | :--- |
| **Short list** | **Pull-down button** | A picker adds too much visual weight for a few choices. |
| **Medium-to-long list** | **Picker** | Fast scrolling for distinct single or multipart values. |
| **Very large set** | **List or Table** | Can adjust in height and include a **section index** for rapid jumping. |

### 5.2 Universal Best Practices
- **Predictable, logical ordering:** Because many options are hidden until scrolled, order predictably (e.g., alphabetical countries). Values and order localize automatically to device language/location.
- **Show in context — avoid switching views:** Display below or adjacent to the edited field (typically at the bottom of a window or in a popover).
- **Date picker minute granularity:** Default is 60 values (0–59). You may increase the minute interval by any value that **divides evenly into 60** (e.g., 15-minute intervals: 0, 15, 30, 45).

### 5.3 Platform Specifications (Pickers)
- **iOS & iPadOS Date Picker Styles (`UIDatePicker`):**
  1. **Compact:** Inline button showing current value in the app's accent color. Tapping opens a **modal calendar + time editor popover**; users can make multiple edits before tapping outside to confirm. **Use when space is constrained.**
  2. **Inline:** For time-only: a button displaying value wheels; for dates/date+time: an inline calendar view embedded directly in the layout.
  3. **Wheels:** Scrolling wheels that also support direct data entry via built-in or external keyboards.
  4. **Automatic:** System chooses best style based on platform and mode.
- **iOS & iPadOS Date Picker Modes:**
  1. **Date:** Months, days, years.
  2. **Time:** Hours, minutes, optional AM/PM.
  3. **Date and time:** Dates, hours, minutes, optional AM/PM.
  4. **Countdown timer:** Hours and minutes up to **23 hours and 59 minutes**. (**Unavailable in Inline or Compact styles.**)
- **macOS (`NSDatePicker`):**
  - **Textual style:** Limited space; entering specific date/time values.
  - **Graphical style:** Browsing calendar days, selecting date ranges, or displaying a clock face.
- **tvOS:** Available via SwiftUI `Picker`.
- **visionOS:** No additional considerations beyond universal guidance.
- **watchOS (`Picker`, `DatePicker`):**
  - Navigated precisely via the **Digital Crown**.
  - Supports **wheels** style (lists, dates, times) with configurable **outline**, **caption**, and **scrolling indicator**.
  - **Longer lists:** Use **`navigationLink` style** — renders as a button showing current selection; tapping opens the full list, AND users can **scrub options directly with the Digital Crown without tapping the button**.

---

## 6. Segmented Controls (`segmented-controls`)

### 6.1 Anatomy & Behavior Modes
- **Definition:** Linear set of **2 or more segments**, usually **equal in width**, each acting as a button. Segments can hold text or images (and optional text labels beneath each segment or beneath the control).
- **Three Modes (NEVER mix modes in one control):**
  1. **Single-choice selection** (all supported platforms): Exactly one segment selected (e.g., text alignment; D/W/M/Y time scope).
  2. **Multiple-choice selection** (**macOS only**): Multiple segments active simultaneously (e.g., Bold + Italic + Underline).
  3. **Momentary action buttons** (`isMomentary` / `NSSegmentedControl.SwitchTracking.momentary`): Perform actions without retaining selection state (e.g., Reply, Reply All, Forward in macOS Mail).
- **Grouping advantage:** Preserves visual grouping regardless of view size or placement, making selection state legible at a glance.

### 6.2 Strict Limits & Content Rules
- **Segment count limits:**
  - **Wide interfaces (iPadOS / macOS / visionOS):** No more than **~5 to 7 segments**.
  - **iPhone (iOS):** No more than **~5 segments**.
- **Consistent sizing:** Keep segment widths equal and keep icon/title widths similar so some segments don't look cramped while others look empty.
- **Text OR Images — NEVER mix both** inside a single segmented control.
- **Segment labels:** Use **nouns or noun phrases** in **title-style capitalization**. Text-labeled segmented controls do **not** need introductory text.

### 6.3 Platform Considerations (Segmented Controls)
- **Not supported in watchOS.**
- **iOS, iPadOS:**
  - Good for switching between **closely related subviews** (e.g., Calendar's New Event sheet switching Event vs. Reminder).
  - **Anti-pattern:** Do NOT use for switching between completely separate top-level app sections — use a **Tab Bar** instead.
- **macOS:**
  - Use **introductory text** when needed to clarify icon/symbol controls; optionally add labels beneath each segment and **per-segment tooltips**.
  - **Main window view switching:** Use a **Tab View** in the main window area instead of a segmented control. Reserve segmented controls for **toolbars** and **inspector panes**.
  - **Spring loading:** Support Magic Trackpad spring loading (drag items over a segment and **force click** to activate it without dropping, then continue dragging).
- **tvOS:**
  - **Prefer a Split View** over a segmented control for content filtering.
  - **CRITICAL Focus Rule:** Segments become **selected immediately when focus moves to them** (not on click!). **Avoid placing other focusable elements close to segmented controls** to prevent accidental focus/selection errors.
- **visionOS:** When a person **looks at** an icon-based segmented control, the system automatically displays a **tooltip** containing the descriptive text you supply.

---

## 7. Combo Boxes (`combo-boxes`) — macOS Only

- **Platform Support:** **macOS only** (`NSComboBox`). Not supported in iOS, iPadOS, tvOS, visionOS, or watchOS.
- **Definition:** Combines a **text field** + **pull-down button** into a single control. Users can type a custom value OR choose from a predefined dropdown list.
- **Data Rule:** Custom values typed by the user are **NOT added** to the predefined list of choices.
- **Best Practices:**
  1. **Populate with a meaningful default value** from the list (doesn't have to be the first item) so users see an example of the hidden choices.
  2. **Use an introductory label** in **title-style capitalization** ending with a **colon** (`:`).
  3. Provide the most relevant/likely predefined choices.
  4. **Width constraint:** Ensure list items are **never wider than the text field** so the field does not truncate them when selected.

---

## 8. Color Wells (`color-wells`)

- **Platform Support:** iOS, iPadOS, macOS, visionOS (`UIColorWell`, `UIColorPickerViewController`, `NSColorWell`). **Not supported in tvOS or watchOS.**
- **Best Practice:** Prefer the **system-provided color picker** — it gives a consistent cross-platform experience (iOS/iPadOS/macOS) and lets users access **saved colors across all apps**.
- **macOS Specifics:**
  - Clicking a color well shows an **active highlight** confirming it's active, opens the color picker, and updates the well upon selection.
  - **Drag and drop:** Supports dragging colors **from one color well to another** and **from the color picker into a color well**.

---

## 9. Token Fields (`token-fields`) — macOS Only

- **Platform Support:** **macOS only** (`NSTokenField`). Not supported in iOS, iPadOS, tvOS, visionOS, or watchOS.
- **Definition:** A specialized text field that converts entered text into selectable, draggable **tokens** (e.g., email recipients in Mail compose). (For search-term tokens, see `search-fields`.)
- **Interaction & Best Practices:**
  - **Drag manipulation:** Users can select tokens and drag to reorder them or move them into another field.
  - **Token conversion triggers:** Default trigger is typing a **comma (`,`)**. Consider adding shortcuts like **Return** to also tokenize text.
  - **Suggestions dropdown:** Can present completion suggestions as the user types. **Customize the suggestion delay** — by default suggestions appear immediately, which can distract typists; delay to a comfortable cadence.
  - **Per-token context menus:** Add contextual menus to individual tokens for rich actions/info (e.g., Edit Name, Mark as VIP, View Contact Card).

---

## 10. Digit Entry Views (`digit-entry-views`) — tvOS Only

- **Platform Support:** **tvOS only** (`TVDigitEntryViewController`, TVUIKit). Not supported in iOS, iPadOS, macOS, visionOS, or watchOS.
- **Definition:** Full-screen view prompting users to enter a series of digits (e.g., PIN / passcode) using a **digit-specific virtual keyboard**, with optional title and prompt above the digits.
- **Best Practices:**
  1. **Always use secure digit fields** (`isSecureDigitEntry`, displays asterisks `*`) when requesting sensitive data.
  2. **Clearly state the purpose** using a descriptive title and prompt explaining why digits are required.

---

## 11. Virtual Keyboards (`virtual-keyboards`)

- **Platform Support:** iOS, iPadOS, tvOS, visionOS, watchOS. **Not supported in macOS.**
- **Fundamental Limitation:** Virtual keyboards **do NOT support keyboard shortcuts**.

### 11.1 All 12 System Virtual Keyboard Types (`UIKeyboardType` / `keyboardType(_:)`)
Always match keyboard type + semantic `textContentType(_:)` (which also improves AutoFill and autocorrection accuracy):

| Keyboard Type | Key Layout & Special Keys |
| :--- | :--- |
| **Default** | 26 letters, Shift, Delete, Numbers, Space, Return; typing suggestions above; Emoji & Dictation below. |
| **ASCII capable** | 26 ASCII letters, Shift, Delete, Numbers, Space, Return; typing suggestions above; Dictation below. |
| **ASCII capable number pad** | 10 digits (2–9 show phone letters) + Delete. |
| **Number pad** | 10 digits (2–9 show phone letters) + Delete. |
| **Decimal pad** | 10 digits (2–9 show phone letters) + Delete + **period (`.`)**. |
| **Phone pad** | 10 digits (2–9 show phone letters) + Delete + **`+*#` key**. |
| **Numbers and punctuation** | 10 numbers + 15 punctuation keys + secondary punctuation key + Delete, Letters, Space, Return; suggestions above; Dictation below. |
| **Name phone pad** | 26 letters + Shift, Delete, Numbers, Space, Return (optimized for entering names or phone numbers); suggestions above; Emoji & Dictation below. |
| **Email address** | 26 letters + Shift, Delete, Numbers, Space, **period (`.`)**, **at (`@`)**, Return; suggestions above; Emoji below. |
| **URL** | 26 letters + Shift, Delete, Numbers, **period (`.`)**, **slash (`/`)**, **`.com`**, Return; suggestions above; Emoji below. |
| **Twitter** | 26 letters + Shift, Delete, Numbers, Space, **at (`@`)**, **hash (`#`)**; suggestions above; Emoji & Dictation below. |
| **Web search** | 26 letters + Shift, Delete, Numbers, Space, **period (`.`)**, **Go**; suggestions above; Emoji & Dictation below. |

- **Return Key Customization:** Customize via `submitLabel(_:)` (SwiftUI) / `UIReturnKeyType` (UIKit) when clarifying intent (e.g., `Search`, `Done`, `Send`).

### 11.2 Custom Input Views vs. Custom Keyboards (Extensions)
| Mechanism | Scope | When to Use | Key Requirements |
| :--- | :--- | :--- | :--- |
| **Custom Input View** (`inputViewController` / `ToolbarItemPlacement`) | **In-app only** (replaces system keyboard while inside your app) | Domain-specific data entry (e.g., Numbers spreadsheet formula/numeric pad). | - Value must be obvious so users don't wonder why the standard keyboard is gone.<br>- **Play standard keyboard click sound** (`playInputClick()`, automatically respects Settings > Sounds). |
| **Custom Keyboard Extension** (iOS, iPadOS, tvOS) | **Systemwide** across apps (installed via Settings) | Novel text input method or unsupported language systemwide. | - **System security restriction:** Automatically **disabled** in **secure text fields** and **phone number fields**.<br>- Must provide an obvious way to switch keyboards (Globe key convention).<br>- **NEVER duplicate system Emoji/Globe or Dictation keys** (they already appear below the keyboard on modern devices and your app cannot control them).<br>- Provide any usage tutorial **inside your host app, NEVER inside the keyboard itself**. |

### 11.3 Platform Considerations & Liquid Glass Updates (Virtual Keyboards)
- **iOS, iPadOS:**
  - **Keyboard Layout Guide (`UIKeyboardLayoutGuide`):** ALWAYS integrate with the keyboard layout guide so the keyboard **never obscures** the active text field or primary action buttons below it.
  - **Custom Controls Above the Keyboard (Input Accessory View / Toolbar) — June 2025 Liquid Glass Guidance:**
    - Only place task-relevant controls above the keyboard (`inputAccessoryView` / `ToolbarItemPlacement`).
    - **Liquid Glass:** If other views in your app use **Liquid Glass**, or if your accessory view looks out of place above the keyboard, **apply Liquid Glass** to the container view for visual consistency.
    - Using a **standard toolbar** to host these controls **automatically adopts Liquid Glass**.
    - Use `UIKeyboardLayoutGuide` and standard padding for correct positioning.
- **tvOS:**
  - **Siri Remote:** Displays a **linear virtual keyboard**.
  - **Other input devices:** Displays a **grid keyboard** (content layout adapts automatically).
  - **Digit Entry View:** Displays a **digit-specific keyboard**.
- **visionOS:**
  - Supports **both direct (touching keys) and indirect (eye gaze + pinch)** gestures.
  - Appears in a **separate movable window** — you do **not** need to adjust app layouts for keyboard placement.
- **watchOS:**
  - Shows a virtual keyboard if the Apple Watch screen is large enough; otherwise falls back to **Dictation** or **Scribble** (or entry via a **nearby paired iPhone**).
  - You **cannot change the keyboard type** in watchOS, only `textContentType(_:)` (for suggestions).

---

# PART II: GESTURES, KEYBOARDS, POINTERS, FOCUS, DRAG & DROP, UNDO

---

## 12. Gestures (`gestures`)

### 12.1 Core Principles & Anti-Patterns
1. **Never rely on a single gesture:** Always support alternative inputs (voice, keyboard, Switch Control) for accessibility.
2. **Preserve standard expectations:** Never hijack tap/swipe for app-unique behaviors, and never invent a unique gesture for standard actions (activating a button, scrolling).
3. **Immediate, predictive feedback:** Respond smoothly in real time to communicate direct manipulation and how far/what direction completes the action.
4. **Communicate unavailable gestures:** Clearly distinguish locked objects or disabled buttons so users don't think the app froze.
5. **Custom Gestures — Strict Criteria:** Add only for frequent, specialized tasks not covered by standard gestures (e.g., games, drawing). Every custom gesture MUST be:
   - **Discoverable** (easy to explain in simple language/graphics; if not, redesign it)
   - **Straightforward to perform**
   - **Distinct** from other gestures
   - **Never the only way** to perform an important action (shortcut gestures **supplement**, never replace, standard UI controls like a Back button)
6. **NEVER conflict with system UI gestures** (e.g., edge swipes, watchOS edge swipe, visionOS hand-roll overlays). Only defer system gestures in specialized full-screen games or immersive spaces via official APIs.

### 12.2 Standard System Gestures Specification

| Standard Gesture | Supported Platforms | Common Action |
| :--- | :--- | :--- |
| **Tap** | iOS, iPadOS, macOS, tvOS, visionOS, watchOS | Activate a control; select an item. |
| **Swipe** | iOS, iPadOS, macOS, tvOS, visionOS, watchOS | Reveal actions and controls; dismiss views; scroll. |
| **Drag** | iOS, iPadOS, macOS, tvOS, visionOS, watchOS | Move a UI element. |
| **Touch (or pinch) and hold** | iOS, iPadOS, macOS, tvOS, visionOS, watchOS | Reveal additional controls or functionality. |
| **Double tap** | iOS, iPadOS, macOS, tvOS, visionOS, watchOS | Zoom in / zoom out; open an item on a Mac with a touch display; perform primary action on Apple Watch Series 9+ and Ultra 2+. |
| **Zoom** | iOS, iPadOS, macOS, tvOS, visionOS | Zoom a view; magnify content. |
| **Rotate** | iOS, iPadOS, macOS, tvOS, visionOS | Rotate a selected item. |

### 12.3 Platform-Specific Gesture Rules

#### iOS & iPadOS Additional Expected Gestures
| Gesture | System Action |
| :--- | :--- |
| **Three-finger swipe** | Swipe left = **Undo**; swipe right = **Redo**. |
| **Three-finger pinch** | Pinch in = **Copy** selected text; pinch out = **Paste** copied text. |
| **Four-finger swipe** *(iPadOS only)* | Switch between apps. |
| **Shake** | Initiate **Undo** / **Redo**. |

- **Simultaneous gestures:** Generally only appropriate in games (e.g., virtual joystick + fire buttons simultaneously).

#### macOS Trackpad & Touch Display Gestures *(Updated Oct 2026)*
On Mac (including Macs with touch displays or iPads via Sidecar), touch is a **secondary** input mode behind keyboard and pointing devices.

| Action | Trackpad | Touch Display |
| :--- | :--- | :--- |
| **Select** | Primary click | Tap |
| **Open** | Double click | Double tap |
| **Scroll** | Slide two fingers up or down | Slide one finger up or down |
| **Zoom** | Pinch | Pinch |
| **Rotate** | Move two fingers around each other | Move two fingers around each other |
| **Open context menu** | Secondary click | Touch and hold |
| **Drag** | Click and drag | Touch and hold, then drag |

- **macOS Touch Design Rules:**
  - **Keep layout and visual size of controls identical** when supporting touch — UI must stay stable when switching between pointer, keyboard, and touch.
  - **Enlarge tap targets, NOT the controls themselves** (standard framework controls configure optimal hit targets automatically).
  - **Expandable controls:** For small/dense controls, provide a temporary touch-resized variant on tap/hold that lingers briefly after finger lift. **Standard steppers, sliders, and dials gain this automatically.**
  - **Parity:** Never make touch the sole way to access features; conversely, provide touch equivalents for pointer-only actions (hover menus, Shift-drag).
  - **Custom gestures:** Must work on **both direct touch and trackpad** (using modifier keys where needed) and must not conflict with macOS system gestures.

#### visionOS Indirect vs. Direct Gestures & System Overlays
- **Indirect gestures (preferred for UI/standard controls):** Look at an object to target it, then manipulate from a comfortable resting hand position (e.g., pinch thumb + finger to tap). Comfortable at any distance.
- **Direct gestures (for close-up/infrequent use, e.g., virtual keyboard, spatial objects):** Physically touch interactive objects. Tiring if arms must remain raised.
- **Standard visionOS Direct Gestures:**
  | Direct Gesture | Common Use |
  | :--- | :--- |
  | **Touch** | Directly select or activate an object. |
  | **Touch and hold** | Open a contextual menu. |
  | **Touch and drag** | Move an object to a new location. |
  | **Double touch** | Preview an object/file; select a word in editing context. |
  | **Swipe** | Reveal actions/controls; dismiss views; scroll. |
  | **Two-hand pinch & drag together/apart** | Zoom in or out. |
  | **Two-hand pinch & drag in circular motion** | Rotate an object. |
- **Custom Gestures in visionOS:**
  - Requires **Full Space** + user permission for **ARKit hand tracking**.
  - **Ergonomics:** Avoid sustained raised arms or repetitive joint stress.
  - Avoid requiring specific body postures/movements, both hands (offer single-hand alternatives), or a **specific hand** (increases cognitive load; excludes hand-dominance/limb differences).
- **System Overlays (visionOS 2+):**
  - Looking at **palm facing up** reveals the **Home indicator**; turning the hand **palm facing down** reveals the **status bar**, and tapping opens **Control Center**. *(visionOS 1 upward-gaze Control Center remains an accessibility setting.)*
  - **Reserve the immediate area around a person's hand and wrist** — don't anchor app content there where it collides with the Home indicator.
  - **Avoid custom gestures using a rolling motion of the hand, wrist, and forearm** (reserved for system overlays; apps are unaware when overlays appear on top).
  - **Deferring overlays:** In a Full Space (e.g., immersive game with virtual gloves), use `persistentSystemOverlays(_:)` to require an explicit **tap** before showing the Home indicator. *(Apps compiled for visionOS 1 defer by default.)*

#### watchOS Double Tap (watchOS 11+ / Series 9+ / Ultra 2+)
- **Default behavior:** Scrolls through lists/scroll views, advances vertical tab views, and triggers the **first nondestructive custom action** in notifications.
- **Primary action API:** Assign to the single most common button/toggle in a **nonscrolling view** (e.g., Play/Pause in media controls) or Smart Stack widget/Live Activity via `handGestureShortcut(_:isEnabled:)` and `primaryAction`.
- **Anti-pattern:** **NEVER set a primary action in views containing lists, scroll views, or vertical tabs** — it conflicts with expected scrolling/navigation behavior.

#### tvOS
- Standard gestures via Siri Remote, compatible remote, or game controller touch surface.

---

## 13. Physical Keyboards & Shortcuts (`keyboards`)

- **Platform Support:** iOS, iPadOS, macOS, tvOS, visionOS. **Not supported in watchOS.**
- **Full Keyboard Access (FKA):** Supported in iOS, iPadOS, macOS, visionOS (`isFullKeyboardAccessEnabled`). Lets users navigate and activate windows, menus, controls, and gestures purely via keyboard.
- **CRITICAL iPadOS Rule:** Support built-in keyboard navigation for **text fields, text views, sidebars, collection views, and custom content views**, but **DO NOT implement manual keyboard navigation for standard controls** (buttons, segmented controls, switches) — leave control activation to **Full Keyboard Access**.
- **Repurposing Rule:** Never repurpose standard shortcuts unless the standard command genuinely makes no sense in your app (e.g., a non-text-editing app repurposing `Cmd+I` from Italic to Get Info).

### 13.1 Complete Standard macOS / iPadOS Keyboard Shortcut Table

| Primary Key | Shortcut | Standard Action |
| :--- | :--- | :--- |
| **Space** | `Cmd+Space` | Show or hide Spotlight search field. |
| | `Shift+Cmd+Space` | Varies. |
| | `Option+Cmd+Space` | Show Spotlight search results window. |
| | `Control+Cmd+Space` | Show Special Characters (Emoji & Symbols) window. |
| **Tab** | `Shift+Tab` | Navigate through controls in reverse direction. |
| | `Cmd+Tab` | Move forward to next most recently used open app. |
| | `Shift+Cmd+Tab` | Move backward through open apps (by recent use). |
| | `Control+Tab` | Move focus to next group of controls in a dialog or next table (when Tab moves cells). |
| | `Control+Shift+Tab` | Move focus to previous group of controls. |
| **Esc** | `Esc` | Cancel current action or process. |
| | `Option+Cmd+Esc` | Open Force Quit dialog. |
| **Eject** | `Control+Cmd+Eject` | Quit all apps (after saving) and restart. |
| | `Control+Option+Cmd+Eject` | Quit all apps (after saving) and shut down. |
| **F1–F12** | `Control+F1` | Toggle Full Keyboard Access on/off. |
| | `Control+F2` | Move focus to menu bar. |
| | `Control+F3` | Move focus to Dock. |
| | `Control+F4` / `Control+Shift+F4` | Move focus to active (or next) / previously active window. |
| | `Control+F5` | Move focus to toolbar. |
| | `Cmd+F5` | Turn VoiceOver on/off. |
| | `Control+F6` / `Control+Shift+F6` | Move focus to first (or next) / previous panel. |
| | `Control+F7` | Temporarily override current keyboard access mode in windows/dialogs. |
| | `F8` / `F9` / `F10` | Varies. |
| | `F11` | Show desktop. |
| | `F12` | Hide or display Dashboard. |
| **Punctuation** | `Cmd+` `` ` `` / `Shift+Cmd+` `` ` `` | Activate next / previous open window in frontmost app. |
| | `Option+Cmd+` `` ` `` | Move focus to window drawer. |
| | `Cmd+-` | Decrease size of selection. |
| | `Option+Cmd+-` | Zoom out (when screen zooming is on). |
| | `Cmd+{` / `Cmd+}` / `Cmd+\|` | Left-align / Right-align / Center-align selection. |
| | `Cmd+:` / `Cmd+;` | Display Spelling window / Find misspelled words in document. |
| | `Cmd+,` | **Open app's Settings window.** |
| | `Control+Option+Cmd+,` / `.` | Decrease / Increase screen contrast. |
| | `Cmd+.` | Cancel an operation. |
| | `Cmd+?` | Open app's Help menu. |
| | `Option+Cmd+/` | Turn font smoothing on/off. |
| | `Shift+Cmd+=` | Increase size of selection. |
| | `Option+Cmd+=` | Zoom in (when screen zooming is on). |
| **Numbers** | `Shift+Cmd+3` / `Control+Shift+Cmd+3` | Capture full screen to file / Clipboard. |
| | `Shift+Cmd+4` / `Control+Shift+Cmd+4` | Capture selection to file / Clipboard. |
| | `Option+Cmd+8` / `Control+Option+Cmd+8` | Toggle screen zoom / Invert screen colors. |
| **A** | `Cmd+A` / `Shift+Cmd+A` | Select all / Deselect all. |
| **B** | `Cmd+B` | Toggle Bold on selected text. |
| **C** | `Cmd+C` | Copy selection to Clipboard. |
| | `Shift+Cmd+C` | Display Colors window. |
| | `Option+Cmd+C` | Copy style of selected text. |
| | `Control+Cmd+C` | Copy formatting settings of selection to Clipboard. |
| **D** | `Option+Cmd+D` / `Control+Cmd+D` | Show/hide Dock / Display Dictionary definition of selected word. |
| **E** | `Cmd+E` | Use selection for Find. |
| **F** | `Cmd+F` / `Option+Cmd+F` / `Control+Cmd+F` | Open Find window / Jump to search field / Enter full screen. |
| **G** | `Cmd+G` / `Shift+Cmd+G` | Find next / Find previous occurrence. |
| **H** | `Cmd+H` / `Option+Cmd+H` | Hide active app windows / Hide all other apps' windows. |
| **I** | `Cmd+I` | Toggle Italic (or Display Info window in non-text apps). |
| | `Option+Cmd+I` | Display Inspector window. |
| **J** | `Cmd+J` | Scroll to selection. |
| **M** | `Cmd+M` / `Option+Cmd+M` | Minimize active window / Minimize all windows of active app to Dock. |
| **N** | `Cmd+N` | Open a new document. |
| **O** | `Cmd+O` | Display Open dialog. |
| **P** | `Cmd+P` / `Shift+Cmd+P` | Display Print dialog / Page Setup dialog. |
| **Q** | `Cmd+Q` | Quit the app. |
| | `Shift+Cmd+Q` / `Option+Shift+Cmd+Q` | Log out current user (with / without confirmation). |
| **S** | `Cmd+S` / `Shift+Cmd+S` | Save / Duplicate or Save As. |
| **T** | `Cmd+T` / `Option+Cmd+T` | Display Fonts window / Show or hide toolbar. |
| **U** | `Cmd+U` | Toggle Underline on selected text. |
| **V** | `Cmd+V` | Paste Clipboard at insertion point. |
| | `Shift+Cmd+V` | Paste As (e.g., Paste as Quotation). |
| | `Option+Cmd+V` | Apply copied style to selection. |
| | `Option+Shift+Cmd+V` | Paste and Match Style. |
| | `Control+Cmd+V` | Apply copied formatting settings to selection. |
| **W** | `Cmd+W` / `Shift+Cmd+W` / `Option+Cmd+W` | Close active window / Close file & its windows / Close all app windows. |
| **X** | `Cmd+X` | Cut selection to Clipboard. |
| **Z** | `Cmd+Z` / `Shift+Cmd+Z` | Undo previous operation / Redo. |
| **Arrows (Selection & Focus)** | `Shift+Left/Right` | Extend selection 1 character left/right. |
| | `Option+Shift+Left/Right` | Extend selection to start/end of current, then previous/next word. |
| | `Shift+Cmd+Left/Right` | Extend selection to beginning/end of current line (semantic unit). |
| | `Shift+Up/Down` | Extend selection to line above/below at nearest horizontal character boundary. |
| | `Option+Shift+Up/Down` | Extend selection to start/end of current, then next paragraph (Down includes paragraph terminator in cut/copy/paste). |
| | `Shift+Cmd+Up/Down` | Extend selection to beginning/end of document. |
| | `Control+Arrow` | Move focus to another value or cell within a view (e.g., table). |
| **Localized Input Sources** | `Control+Space` / `Control+Option+Space` | Toggle current & last input source / Switch to next input source. |
| | `Cmd+Right` / `Cmd+Left` | Switch keyboard layout to Roman script / system script. |

### 13.2 Custom Keyboard Shortcuts Rules
- **Modifier Key Hierarchy & Roles:**
  1. **Command (`⌘`):** Primary modifier for custom shortcuts.
  2. **Shift (`⇧`):** Secondary modifier complementing a related shortcut.
  3. **Option (`⌥`):** Use sparingly for power features / less-common commands.
  4. **Control (`⌃`):** **Avoid** — heavily reserved by the system (focus navigation, screenshots, input sources).
- **Mandatory Display Order:** Always list multiple modifiers in exact order: **`Control`, `Option`, `Shift`, `Command`** (`⌃⌥⇧⌘`).
- **Upper-character keys:** Omit `Shift` when using the upper character of a two-character key (write `Command-?`, **NOT** `Shift-Command-/`).
- **International keyboards:** Some locales require Option to type punctuation (e.g., French `Option+5` = `{`). If using modifiers other than `Command`, pair them **only with alphabetic keys**.
- **Modifier + Drag/Arrow conventions:** `Cmd+Drag` moves items as a group; `Shift+Drag-resize` constrains aspect ratio; holding an Arrow key nudges by smallest app-defined unit.
- **No unrelated modifier stacking:** Don't add a modifier to an existing shortcut for an unrelated command (e.g., never bind `Shift+Cmd+Z` to something unrelated to Undo/Redo).
- **Auto-localization & RTL:** Let the system localize keys and mirror shortcuts automatically in right-to-left layouts.

### 13.3 visionOS Physical Keyboard Specifics
- Holding `Command` opens a **flat shortcut overlay** grouped by menu categories (`File`, `Edit`, `View`) showing **only available commands with shortcuts** (no submenu titles).
- **Write self-contained, descriptive shortcut titles** (`discoverabilityTitle`) since submenu context is absent.
- Connecting a physical keyboard displays a floating **virtual keyboard overlay** with typing completion and controls.

---

## 14. Pointing Devices (`pointing-devices`)

- **Platform Support:** iOS, iPadOS, macOS, visionOS. **Not supported in tvOS or watchOS.**
- **Universal Rules:**
  - Never redefine systemwide trackpad/mouse gestures (e.g., Dock, Mission Control, Swipe between pages).
  - Keep modifier+drag semantics consistent across touch and pointer (e.g., `Option+Drag` duplicates either way).
  - Let pointer hover reveal auto-minimizing/auto-hiding controls (e.g., Safari minimized toolbar, full-screen video controls).

### 14.1 iPadOS Pointer System & Liquid Glass Effects
- **Default shape:** Arrow; automatically switches to **I-beam** over text-entry areas.
- **Multi-select marquee (Band Selection):** Clicking and dragging expands into a selection rectangle. Automatic in standard nonlist collection views; implement manually in custom views via `UIBandSelectionInteraction`.
- **Distinguishing pointer vs. touch:** Only differentiate when it adds real value (e.g., clicking a precise seek position on a video scrubber with pointer vs. dragging playhead).

#### Three System Content Effects (Updated with Liquid Glass)
| Effect | Visual Mechanism | Default / Recommended Use | Constraints |
| :--- | :--- | :--- | :--- |
| **Highlight** | Materializes a **Liquid Glass shape** between the pointer and the hovered control with subtle movement. | **Groups of controls in a Liquid Glass container:** bar buttons, tab bars, segmented controls, edit menus. | Custom bar buttons must have **contiguous hit regions** (gaps cause distracting highlight flicker between buttons). |
| **Lift** | Scales element up + adds **drop shadow** below + **soft specular highlight** on top + **subtle parallax** elevation. | **Standalone Liquid Glass controls**, app icons, Control Center buttons, small opaque elements. | Needs room to expand slightly without crowding neighbors. |
| **Hover** | Generic custom combination of **scale**, **tint**, and/or **shadow**; **does NOT transform default pointer shape**. | **Large elements** (e.g., cards, table rows with tint-only). | - **NEVER use shadow without scale** (looks elevated without coming closer).<br>- **NEVER use scale in tight layouts** (e.g., table rows would overlap neighbors) — use **tint only** there. |

#### iPadOS Hit Region Padding Specs & Accessories
- **Hit region padding:**
  - Elements **WITH a bezel:** **~12 points** of padding on all sides.
  - Elements **WITHOUT a bezel** (symbols, borderless buttons): **~24 points** of padding on all sides.
  - *(Too small = fiddly precision; too large = sticky/hard to pull pointer away.)*
- **Pointer Accessories (`UIPointerAccessory`):** Secondary small indicators attached to any pointer (e.g., resize axis arrows). Keep images simple; leverage **animated transitions** to show state changes (e.g., `plus` -> `circle.slash` when add becomes unavailable).
- **Custom Annotations vs. Instructions:** Contextual data annotations (e.g., X/Y coordinates, image width/height in Keynote) are great; **NEVER display instructional text** attached to a pointer. Avoid gratuitous/decorative pointer effects.

### 14.2 macOS Mouse & Trackpad Interactions
| Click / Gesture | Expected Behavior | Mouse | Trackpad |
| :--- | :--- | :---: | :---: |
| Primary click | Select or activate item | Yes | Yes |
| Secondary click | Reveal context menu | Yes | Yes |
| Scrolling | Move content up/down/left/right | Yes | Yes |
| Smart zoom | Zoom in/out on webpage/PDF | Yes | Yes |
| Swipe between pages | Navigate back/forward between pages | Yes | Yes |
| Swipe between full-screen apps | Navigate between full-screen apps/spaces | Yes | Yes |
| Mission Control | Activate Mission Control (2-finger double-tap mouse / 3- or 4-finger swipe up trackpad) | Yes | Yes |
| Lookup & data detectors | Force click 1 finger or 3-finger tap | No | Yes |
| Tap to click | Primary click via tap | No | Yes |
| Force click | Click + firm press for Quick Look / Lookup / variable-pressure controls (e.g., variable-speed scrub) | No | Yes |
| Zoom in/out | 2-finger pinch | No | Yes |
| Rotate | 2-finger circular motion | No | Yes |
| Notification Center | Swipe from right edge of trackpad | No | Yes |
| App Exposé | 3- or 4-finger swipe down | No | Yes |
| Apps (Launchpad/Apps list) | Pinch with thumb + 3 fingers | No | Yes |
| Show Desktop | Spread with thumb + 3 fingers | No | Yes |

### 14.3 Complete macOS Standard Pointers (32 Cursors)
| Pointer Name | Meaning / Usage | AppKit API | SwiftUI API |
| :--- | :--- | :--- | :--- |
| **Arrow** | Standard pointer for selecting/interacting | `arrow` | `default` |
| **Open hand** | Dragging to reposition content is possible | `openHand` | `grabIdle` |
| **Closed hand** | Actively dragging to reposition content | `closedHand` | `grabActive` |
| **Pointing hand** | Content beneath pointer is a URL/link | `pointingHand` | `link` |
| **Horizontal I beam** | Text selection/insertion in horizontal layout | `iBeam` | `horizontalText` |
| **Vertical I beam** | Text selection/insertion in vertical layout | `iBeamCursorForVerticalLayout` | `verticalText` |
| **Cross** | Precise rectangular selection (e.g., Preview) | `crosshair` | `rectSelection` |
| **Context menu** | Context menu available (usually shown while holding `Control`) | `contextualMenu` | — |
| **Disappearing item** | Dragged item disappears on drop without deleting original (e.g., Mail favorites bar) | `disappearingItem` | — |
| **Drag copy** | Duplicates dragged item on drop (`Option` held during drag) | `dragCopy` | — |
| **Drag link** | Creates alias on drop (`Option+Command` held during drag) | `dragLink` | — |
| **Operation not allowed** | Dragged item cannot be dropped here | `operationNotAllowed` | — |
| **Zoom in** | Magnify canvas/object | `zoomIn` | `zoomIn` |
| **Zoom out** | Zoom out of canvas/object | `zoomOut` | `zoomOut` |
| **Resize up / down / up-down** | Horizontal row divider can move up, down, or both | `rowResize` / `rowResize(directions:)` | `rowResize` / `rowResize(directions:)` |
| **Resize left / right / left-right** | Vertical column divider can move left, right, or both | `columnResize` / `columnResize(directions:)` | `columnResize` / `columnResize(directions:)` |
| **Resize N / S / E / W / NS / EW** | Window/frame edge resize (unidirectional at min/max limit, or bidirectional) | `frameResize(position:directions:)` | `frameResize(position:directions:)` |
| **Resize NE / NW / SE / SW / NE-SW / NW-SE** | Window/frame corner resize (unidirectional at limit, or bidirectional) | `frameResize(position:directions:)` | `frameResize(position:directions:)` |

### 14.4 macOS Touch Support for Hover-Revealed (Hidden) Controls *(Oct 2026)*
1. **Reserve for essential controls only:** Don't add touch reveal for static info (tooltips) or controls already replaced by touch gestures (e.g., carousel arrows replaced by swipe). Don't force hidden controls to stay permanently visible just for touch.
2. **Tap general location to reveal:** Show only relevant controls; auto-hide after use or after a few seconds of inactivity.
3. **Retain current selection:** Tapping to reveal a hidden control — and then tapping the revealed control — must NOT alter the existing selection.
4. **Mirror essential hidden controls in a Context Menu** (reachable via touch-and-hold; keep short).
5. **Sidebar exception:** Tapping a section header or row performs its normal click action AND reveals that item's hidden controls until touch moves outside the sidebar or pointer use resumes. Tapping directly on a hidden control's area **reveals it without activating it** (activates on second tap).
6. **Tabbed window exception:** Tapping anywhere in the window reveals the **selected tab's close button** until pointer use resumes (if closed via touch, immediately show close button on newly selected tab).

### 14.5 visionOS Pointing Device Behavior
- External pointer/keyboard works alongside eyes and hands.
- **Gaze determines pointer context:** Shifting eyes to another window seamlessly moves the pointer's context there. Moving the pointer focuses the element under it automatically.
- **Auto-hide during gestures:** While performing trackpad/mouse gestures, the pointer hides to reduce distraction and reappears at the user's current gaze location once moved.

---

## 15. Focus and Selection (`focus-and-selection`)

- **Platform Support:** iPadOS, macOS, tvOS, visionOS. **Not supported in iOS or watchOS.**
- **Focus vs. Selection:** Often simultaneous, EXCEPT when immediate selection causes a disruptive context shift (e.g., tvOS opens/activates on click, so focus and selection are separate steps).
- **Never move focus programmatically without user interaction.**
  - *Sole exception:* When using discrete directional input (keyboard, remote, controller) and the currently focused item disappears — move focus to an adjacent remaining item so the user doesn't lose their place. (For non-directional inputs, simply hide the focus indicator.)
- **Focus Scope by Platform:**
  - **iPadOS & macOS:** Support focus on **content elements** (list items, text fields, search fields); leave standard controls (buttons, sliders, toggles) to Full Keyboard Access.
  - **tvOS:** **Every onscreen interactive element** must be focusable via directional navigation.
- **Visual Style Rule:**
  - **Focus ring (halo):** Text fields, search fields, opaque full-bleed cell content (e.g., photos).
  - **Row/Item highlight:** Lists and collections — **focused:** white text + app accent-color background; **unfocused:** standard text + gray background (`UICollectionView`, `NSTableView`).

### 15.1 iPadOS Focus System (`iPadOS 15+`)
- **Focus Groups (`focusGroupIdentifier`):** Distinct areas (sidebar, grid, list).
  - **`Tab`:** Moves focus **between focus groups** in reading order (leading-to-trailing, top-to-bottom). Group vertical stacks explicitly if focus should traverse vertically before moving trailing.
  - **Arrow keys:** Move directionally **within the current focus group**.
  - **Primary item (`UIFocusGroupPriority`):** Increase an item's priority so it automatically receives focus when its group is entered.
- **Visual Indicators:**
  - **Halo effect (`UIFocusHaloEffect`):** Customizable outline inferred from item shape (refine with rounded rects or Bézier paths; adjust z-position/clipping so badges sit above it and parent views don't clip it).
  - **Highlighted appearance (`UICollectionViewCell` content configuration):** Tints item text/icon with app accent color automatically on selection (not technically a focus effect).

### 15.2 tvOS Directional Focus & 5 Visual States
- **Full-screen content:** Gestures manipulate content, NOT focus.
- **Avoid displaying a pointer** on tvOS menus/UI (only use in free-form gameplay if highly visible and integrated).
- **5 Focusable Element States** (supply high-res assets for scaled-up focused state and leave spacing to prevent crowding):
  1. **Unfocused:** Translucent bg infused with background colors, small shadow (close to surface), high-contrast text.
  2. **Focused:** **Scaled larger**, elevated drop shadow, illumination & animation, opaque white bg + black label.
  3. **Highlighted:** Same size as unfocused, slight elevation shadow, instant visual feedback when clicked (e.g., brief color inversion/animation).
  4. **Selected:** Same size as unfocused, small shadow, indicates active/chosen state (e.g., filled heart).
  5. **Unavailable:** Same size, **no shadow** (flat on surface), low-contrast text, cannot receive focus.

### 15.3 visionOS Distinction
- Uses the same focus system as iPadOS/tvOS for connected keyboards and game controllers.
- **Important:** Visual feedback when **looking at** a virtual object is the **hover effect** (Eyes), **NOT** the focus system.

---

## 16. Drag and Drop (`drag-and-drop`)

- **Platform Support:** iOS, iPadOS, macOS, visionOS (+ Universal Control between Mac & iPad). **Not supported in tvOS or watchOS.**

### 16.1 Move vs. Copy Semantics
| Scenario | Default Result | Modifier Override (Physical Keyboard) |
| :--- | :--- | :--- |
| **Same container** (e.g., within one document) | **Move** (removed from source) | Hold **`Option` at drop time** -> **Copy** (releasing `Option` before drop reverts to Move). |
| **Different container** (same app) | **Copy** (exists in both) | App-configurable only if clearly expected and safe from data loss. |
| **Different apps** | **Always Copy** | Always Copy. |

### 16.2 Visual Feedback, Flocking & Spring Loading
- **Drag initiation threshold:** Display a **translucent drag image** as soon as the user drags **~3 points**. Translucency differentiates it from the original and reveals drop targets underneath.
- **Dynamic drag image & Flocking:** May adapt drag preview to predict drop outcome (e.g., expanding photo to document size), without jarring constant changes. Use **drag flocking** to visually stack multi-item drags and fan/ungroup on drop.
- **Valid vs. invalid drop cues:**
  - **Valid:** Show insertion point or container highlight **only while hovering over it**; highlight **one destination at a time**; remove cue immediately on drag-away.
  - **Invalid:** Show no drop highlight OR an explicit not-allowed indicator (e.g., SF Symbol `circle.slash`).
  - **Failed / invalid drop:** Animate item snapping back to source (if visible) OR scaling up and fading out ("evaporating").
- **Spring Loading:** Dragging content over buttons or segmented controls activates them without dropping (e.g., dragging an event onto Month in Calendar):
  - **macOS (Magic Trackpad):** Force-click while holding dragged content.
  - **iPadOS:** Hover over the control while holding dragged content.

### 16.3 Data Fidelity, Acceptance & Post-Drop Selection
- **Multiple representations:** Offer alternatives ordered **highest to lowest fidelity** (e.g., PDF vector -> lossless PNG w/ transparency -> lossy JPEG; native chart -> chart image). Destinations pick the richest format they understand.
- **Relevant extraction:** Extract only needed fields (e.g., dropping a Contact into Mail's recipient field takes only name + email).
- **Auto-scroll:** Automatically scroll scrolling containers while dragging inside them; stop once pointer exits container (built into system text fields/views).
- **Slow transfers & triggered tasks:** Show progress indicators (and drop-location placeholders in lists/tables/collections) during slow transfers or triggered actions (e.g., printing). System may show an alert for long cross-app transfers.
- **Text styling:** Preserve source font/style if both source and destination support rich text styles; otherwise adopt destination's style.
- **Post-drop selection state:**
  - Keep dropped content **selected in the destination** so users can act on it immediately.
  - Same-container copy -> **deselect** original remaining copy.
  - Cross-container drag -> **deselect** original in source.
- **Undo & Safety:** Prefer making drag-and-drop undoable; ask confirmation if irreversible (e.g., Finder write-only folder) or provide a reversal action (e.g., cancel photo sharing).
- **Accessibility alternatives:** Provide menu commands (Copy/Move) and implement `accessibilityDragSourceDescriptors` / `accessibilityDropPointDescriptors` on iOS/iPadOS.

### 16.4 Platform Specifics (Drag & Drop)
- **iOS, iPadOS:** Support **multiple simultaneous drag activities** and **sequential item gathering** (start dragging one item, tap additional items to flock them into the active drag session before dropping).
- **macOS:**
  - **Finder drops & clippings:** Export re-openable files (e.g., `.ics`) or **clippings** (temporary Finder container, **unrelated to the Clipboard**).
  - **Background selection:** Allow dragging selected items from an **inactive window** without activating/raising that window; allow dragging an unselected item from an inactive window **without clearing** its background selection.
  - **Count badge:** Show a filled oval count badge for multi-item drags; update dynamically if a hovered destination only accepts a subset.
  - **Pointer feedback:** Use `dragCopy`, `dragLink`, `disappearingItem`, `operationNotAllowed`.
  - **Single-motion drag:** Let users select and drag a single item in one continuous motion without pausing.
- **visionOS:**
  - Pinch-and-hold to drag in **3D including along the z-axis**.
  - Associate draggable items with `NSUserActivity` so **dropping into empty space** launches the app/window to display/handle it (e.g., URL -> Safari, Quick Look item -> Quick Look).

---

## 17. Undo and Redo (`undo-and-redo`)

- **Platform Support:** iOS, iPadOS, macOS, visionOS (`UndoManager` — Foundation). **Not supported in tvOS or watchOS.**

### 17.1 Core Rules
1. **Make outcomes predictable:** Name the specific action being reversed:
   - **macOS menus:** Dynamic labels like `Undo Typing`, `Redo Bold`.
   - **iOS/iPadOS shake alert:** System automatically prepends `"Undo "` or `"Redo "` (including trailing space) — supply **1–2 concise descriptive words** (e.g., `"Name"` -> `"Undo Name"`, `"Address Change"` -> `"Redo Address Change"`).
2. **Make results visible:** If an undone/redone change occurred offscreen, **scroll to and highlight** the restored content so users don't think undo failed and repeat it.
3. **Unlimited stack:** Don't impose artificial limits on undo depth; users expect to undo everything back to opening or saving the document.
4. **Batch & full revert:** Consider grouping rapid incremental adjustments to a single attribute into one undo step, and offering a way to revert all changes since open/save.
5. **Dedicated UI buttons only when necessary:** Users rely on system gestures/menus/shortcuts. If your app truly needs onscreen Undo/Redo buttons, use **standard system symbols** and place them in a **toolbar**.

### 17.2 Platform Conventions
- **iOS, iPadOS:** **NEVER redefine** standard undo/redo gestures (**three-finger swipe left/right** and **shake**).
- **macOS:** Place Undo and Redo at the **top of the Edit menu** and support **`Cmd+Z`** and **`Shift+Cmd+Z`**.

---

## 18. Quick-Reference Anti-Patterns Checklist

| Domain | Anti-Pattern (DO NOT) | Correct Apple HIG Pattern |
| :--- | :--- | :--- |
| **Toggles** | Using a Switch outside a list row on iOS/iPadOS | Use a **Toggle Button** with an icon and background state highlight (no explanatory label). |
| **Toggles** | Putting switches, checkboxes, or radio buttons in a macOS toolbar or status bar | Keep them in the **window body** only. |
| **Toggles** | Using >~5 radio buttons or using a single radio button for on/off | Use a **pop-up button** for >5 mutually exclusive items; use a **checkbox** for single on/off. |
| **Toggles** | Relying solely on color to show toggle state | Combine fill/shape/glyph (checkmark/dot) changes for color-blind accessibility. |
| **Text Fields** | Prepopulating a password field | Always require manual entry, biometrics, or Keychain AutoFill. |
| **Text Fields** | Using only placeholder text without a label for complex forms | Include a persistent introductory label (placeholders disappear on typing). |
| **Sliders** | Using `UISlider` for audio volume on iOS/iPadOS | Use the system **volume view** (includes route picker). |
| **Steppers** | Displaying a stepper without an adjacent value readout | Always place immediately next to the value display (and pair with text field for wide ranges). |
| **Pickers** | Switching to a new screen/view just to show a picker | Show in context (popover, inline, or bottom of window). |
| **Pickers** | Using a picker for 2–4 choices or 500+ items | Pull-down button for short lists; List/Table with index for huge sets. |
| **Segmented Controls** | Mixing text & icons, or mixing selection & momentary actions | One content type and one tracking mode per control; ≤5 segments on iPhone (≤5–7 wide). |
| **Segmented Controls** | Using segmented control for top-level iOS sections or main macOS window views | Use **Tab Bar** (iOS/iPadOS) or **Tab View** (macOS main window). |
| **Virtual Keyboards** | Letting the keyboard cover the bottom field or submit button | Constrain layouts with **`UIKeyboardLayoutGuide`**. |
| **Virtual Keyboards** | Putting tutorial help inside a custom keyboard or duplicating Globe/Dictation keys | Put tutorials in the host app; never duplicate system bottom-bar keys. |
| **Gestures** | Making a custom gesture the sole way to perform an action, or conflicting with system gestures | Always offer UI/accessibility alternatives; respect edge swipes, 3-finger undo, visionOS palm/hand-roll overlays, watchOS list double-tap. |
| **Keyboards** | Manually wiring Tab/Arrow focus to buttons/switches on iPadOS | Support keyboard nav for content/text/sidebars; leave controls to **Full Keyboard Access**. |
| **Keyboards** | Using `Control` in custom shortcuts, wrong modifier order, or `Shift+Cmd+/` for `?` | Prefer `Cmd`; order `Control, Option, Shift, Command`; write `Cmd+?`. |
| **Pointers (iPadOS)** | Using Hover shadow without scale, scaling table rows, gaps between bar button hit regions, or instructional pointer text | Pair shadow with scale; tint-only in tight rows; contiguous bar button hit regions; 12pt (bezeled) / 24pt (borderless) padding; data annotations only. |
| **Focus** | Moving focus programmatically without user input, or showing a pointer in tvOS menus | Keep focus user-driven (except adjacent fallback on discrete delete); use directional focus on tvOS. |
| **Undo** | Undoing offscreen changes silently without visual confirmation | Scroll to and highlight the restored/changed content. |
