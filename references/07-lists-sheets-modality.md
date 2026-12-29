# Apple Human Interface Guidelines — Reference Report 07: Content Containers, Lists, Presentations, Modality, Status & Core UX Patterns

> **Primary Sources:** Live Apple HIG DocC JSON (`developer.apple.com/tutorials/data/design/human-interface-guidelines/<slug>.json`) cross-checked against the December 2026 HIG Markdown mirror (`Apple HIG Markdown mirror`, including all image captions, Do/Don't visual rules, WWDC video references, and full API links) plus Apple's live `Adopting Liquid Glass` (`documentation/technologyoverviews/adopting-liquid-glass`), `Foundations/Materials`, and `Components/Navigation and search/Search fields`.
>
> **Scope:** 24 core HIG pages across four domains — Content Containers & Lists (8), Presentation & Modality (6), Status & Feedback (6), and Core UX Patterns (4) — incorporating every platform difference (iOS, iPadOS, macOS, tvOS, visionOS, watchOS), typography/punctuation rule, visual metric, API contract, Liquid Glass (OS 26) update, and anti-pattern.

---

## Source Coverage & Platform Availability Matrix

| # | HIG Slug | Domain | iOS | iPadOS | macOS | tvOS | visionOS | watchOS | Latest HIG Change Log |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| 1 | `lists-and-tables` | Content / Layout | Yes | Yes | Yes | Yes | Yes | Yes | Jun 21, 2023 |
| 2 | `collections` | Content / Layout | Yes | Yes | Yes | Yes | Yes | No | — |
| 3 | `boxes` | Content / Layout | Yes | Yes | Yes | No | Yes | No | — |
| 4 | `disclosure-controls` | Content / Layout | Yes* | Yes* | Yes | No | Yes* | No | — |
| 5 | `labels` | Content / Layout | Yes | Yes | Yes | Yes | Yes | Yes | Jun 5, 2023 |
| 6 | `outline-views` | Content / Layout | No** | No** | Yes | No | No** | No | — |
| 7 | `column-views` | Content / Layout | No | No | Yes | No | No | No | — |
| 8 | `text-views` | Content | Yes | Yes | Yes | Read-only | Yes | Yes | Jun 5, 2023 |
| 9 | `modality` | Pattern / Presentation | Yes | Yes | Yes | Yes | Yes | Yes | Dec 5, 2023 |
| 10 | `sheets` | Presentation | Yes | Yes | Yes | Yes | Yes | Yes | **Mar 24, 2026** |
| 11 | `popovers` | Presentation | Compact→Sheet | Yes | Yes | No | Yes | No | — |
| 12 | `alerts` | Presentation | Yes | Yes | Yes | Yes | Yes | Yes | Feb 2, 2024 |
| 13 | `action-sheets` | Presentation | Yes | Yes | Yes† | Yes | No | Yes | — |
| 14 | `panels` | Presentation | No | No | Yes | No | No | No | — |
| 15 | `feedback` | Pattern / Status | Yes | Yes | Yes | Yes | Yes | Yes | — |
| 16 | `loading` | Pattern / Status | Yes | Yes | Yes | Yes | Yes | Yes | **Jun 9, 2025** |
| 17 | `progress-indicators` | Status | Yes | Yes | Yes | Yes | Yes | Yes | Sep 12, 2023 |
| 18 | `gauges` | Status | Yes | Yes | Yes | No | Yes | Yes | Sep 23, 2022 |
| 19 | `activity-rings` | Status | Yes | Yes | No | No | No | Yes | Mar 29, 2024 |
| 20 | `rating-indicators` | Status | No | No | Yes | No | No | No | Sep 23, 2022 |
| 21 | `settings` | Pattern | Yes | Yes | Yes | Yes | Yes | Inline/More | Jun 10, 2024 |
| 22 | `searching` (+ `search-fields`) | Pattern | Yes | Yes | Yes | Yes | Yes | Yes | **Jun 8, 2026** |
| 23 | `onboarding` | Pattern | Yes | Yes | Yes | Yes | Yes | Yes | Jun 10, 2024 |
| 24 | `launching` | Pattern | Yes | Yes | Yes | Yes | Yes | Yes | Jun 10, 2024 |

- `*` Disclosure controls on iOS, iPadOS, and visionOS are provided via SwiftUI `DisclosureGroup`; macOS also provides AppKit `NSButton.BezelStyle.disclosure` and `.pushDisclosure`.
- `**` AppKit `NSOutlineView` is macOS-only in the HIG Platform Considerations, though SwiftUI `OutlineGroup` and `List` hierarchical outlines work across Apple platforms.
- `†` SwiftUI `confirmationDialog` brings action sheet semantics to all platforms including macOS; UIKit `UIAlertController.Style.actionSheet` supports iOS, iPadOS, and tvOS.

---

## Cross-Cutting Liquid Glass (OS 26) Updates for This Domain

Synthesized from Apple's `Adopting Liquid Glass`, `Foundations/Materials` (updated Sep 9, 2025), `Sheets` (Mar 24, 2026), and `Searching` / `Search fields` (Jun 8, 2026):

| Surface / Component | Liquid Glass Visual & Behavioral Specification | Required Developer / Designer Action |
| :--- | :--- | :--- |
| **Layering rule (Content vs Controls)** | Liquid Glass forms a distinct **functional layer** floating above the content layer. **Never apply Liquid Glass in the content layer** (app backgrounds, list cells, cards). Use Standard Materials (`ultraThin`, `thin`, `regular`, `thick`) in the content layer. Exception: transient interactive elements inside content (Sliders, Toggles) temporarily transform their knob into Liquid Glass during interaction. | Use standard SwiftUI/UIKit/AppKit components; remove custom background views on chrome; reserve custom `.glassEffect(_:in:)` / `UIGlassEffect` / `NSGlassEffectView` sparingly and group with `GlassEffectContainer` for performance and fluid morphing. |
| **Liquid Glass Variants** | **Regular** (`glass.regular`): blurs and adapts luminosity to preserve legibility — mandatory for text-heavy floating views (**alerts, sidebars, popovers**). **Clear** (`glass.clear`): highly translucent — **only** over visually rich media (photos/videos); add a **35% opacity dark dimming layer** if underlying media is bright (skip if media is dark or AVKit controls supply dimming). | Never use `clear` Liquid Glass for alerts, popovers, or text-heavy sheets over arbitrary content. |
| **Lists, Tables & Forms** | **Larger row height and padding** to give content room to breathe. **Increased section corner radius** matching hardware and control curvature (`ConcentricRectangle`, `UICornerConfiguration`). **Section headers adopt title-style capitalization** — the system **no longer forces ALL CAPS** regardless of input string. | Update all section header strings to title-style capitalization. Use SwiftUI `Form` with `.formStyle(.grouped)` for automatic cross-platform metrics. Match top contextual menu actions to swipe actions for consistency. |
| **Sheets** | **Increased corner radius** concentric with display/controls. **Half sheets (medium detent)** are **inset from the edges of the display** with Liquid Glass translucency so underlying content peeks around the edges. Expanding a half sheet to **full height (large detent)** transitions it to a **more opaque appearance** to focus attention on the task. | Audit interior sheet edges so controls don't collide with rounder corners; verify peeking content outside inset half sheets looks intentional; **remove custom `UIVisualEffectView` / custom background views** on sheets. |
| **Action Sheets** | **Originates inline from the initiating control/button** instead of rising from the bottom edge of the display. While active, **allows interaction with other parts of the interface**. | Always specify the originating source: SwiftUI `confirmationDialog(_:isPresented:titleVisibility:presenting:actions:)`, UIKit `sourceView` / `sourceItem`, AppKit `beginSheetModal(for:completionHandler:)`. |
| **Popovers & Buttons** | Buttons **fluidly morph** into menus and popovers. Popovers use regular Liquid Glass with rounder concentric corners. | Audit popover content views and **remove custom `UIVisualEffectView` backgrounds** so popovers match system sheets/popovers. |
| **Inspectors & Split Views** | Sidebars and inspectors float in the Liquid Glass layer with fluid continuous resizing (especially iPadOS continuous window resizing). Hero content can mirror and blur beneath sidebars/inspectors via **background extension effect**. | Use `NavigationSplitView` + `.inspector(isPresented:content:)` (SwiftUI), `UISplitViewController.Column.inspector` (UIKit), `NSSplitViewController(inspectorWithViewController:)` (AppKit), and `backgroundExtensionEffect()` / `UIBackgroundExtensionView` / `NSBackgroundExtensionView`. |
| **Search** | iPhone: bottom toolbar search field slides upward with the keyboard; dedicated search tab (`Tab(role: .search)` / `UISearchTab`) automatically separates to the **trailing end** of the tab bar (standard tab or prominent button appearance). iPadOS/macOS: trailing end of top toolbar or top of sidebar. | Use semantic `Tab(role: .search)` / `UISearchTab` APIs rather than manual search tabs; verify upward keyboard animation on iOS. |
| **Accessibility & Compatibility** | Liquid Glass automatically adapts to user Liquid Glass look preference, Reduce Transparency, Increase Contrast, and Reduce Motion. tvOS Liquid Glass applies on **Apple TV 4K (2nd gen)+** on focus. Legacy opt-out key: `UIDesignRequiresCompatibility` in `Info.plist`. | Test custom colors, animations, and overlays under Reduce Transparency, Increase Contrast, and Reduce Motion. |

---

# PART I: Content Containers, Lists & Data Organization

## 1. Lists and Tables (`lists-and-tables`)

**Definition:** Present data in one or more columns of rows; represent grouped or hierarchical data and support selecting, adding, deleting, and reordering. Used both for information hierarchy navigation (e.g., iOS Settings, Mail in a split view) and productivity multicolumn/spreadsheet views with sortable attributes.

### Best Practices & Interaction Rules
- **Text-first container:** Prefer lists/tables for text — row-based format maximizes scannability and reading comfort. If items vary widely in size or are predominantly images, use a **Collection** instead.
- **Editability:** Let people edit (add, delete, reorder) when sensible; people value reordering even when adding/removing is disabled. On **iOS and iPadOS**, people must enter **edit mode** before selecting table items for batch editing.
- **Selection feedback differs by role:**
  - **Hierarchical navigation list:** Persistently highlight the selected row to clarify the active navigation path.
  - **Option-picker list:** Briefly highlight the row, then show a state indicator (e.g., a **checkmark**).
- **Succinct row content:** Keep item text short to minimize truncation and wrapping. For long text per item, avoid oversized rows — show item titles in the list and reveal full content in a detail view.
- **Truncation strategy:** In narrow or user-resizable tables, prefer **middle truncation (centered ellipsis)** when preserving both the start and end of an item makes items easier to distinguish.
- **Column headings:** Multicolumn tables must use descriptive column headings — nouns or short noun phrases, **title-style capitalization**, **no ending punctuation**. Single-column tables without column headings must provide a label or header for context.

### Styles & Row Anatomy
- **Platform-coordinated styles (`ListStyle`):**
  - **iOS / iPadOS:** Grouped / inset-grouped styles use headers, footers, and extra vertical spacing to separate logical groups; Liquid Glass adds **larger row heights/padding**, **rounder section corners**, and **title-style section headers** (no longer all-caps).
  - **watchOS:** **Elliptical style** makes rows appear to roll off a rounded surface while scrolling.
  - **macOS:** **Bordered style** uses **alternating row backgrounds** to improve horizontal tracking across wide/large tables.
- **Row layout:** Use built-in row configurations (e.g., `UIListContentConfiguration` on iOS, iPadOS, tvOS) for leading small image + brief label, headers, and footers. Match top contextual menu actions to row swipe actions (Liquid Glass guidance).

### Platform Considerations
- **iOS, iPadOS, visionOS:**
  - **Detail Disclosure (Info button) vs Disclosure Indicator (Chevron):**
    - *Caption rule:* **Info button** (`detailDisclosureButton`) shows more details/information about a row's content — it **does NOT support hierarchical navigation**.
    - *Caption rule:* **Disclosure indicator** (right-pointing chevron, `UITableViewCell.AccessoryType.disclosureIndicator`) drills into the next level of a hierarchy — it **does NOT show item details**.
  - **Section Index conflict:** **Avoid adding a vertical alphabet index** on the trailing edge of a table whose rows also display trailing controls (such as disclosure indicators or info buttons) — the co-located controls cause accidental activations.
- **macOS:**
  - Support **clicking column headings to sort**; clicking an already-sorted column reverses sort direction.
  - **Let people resize columns** to reveal clipped data or focus on key fields.
  - Use **alternating row colors** in wide/multicolumn tables.
  - Use an **Outline view** (not a flat table view) when data is hierarchical with expandable nested levels.
- **tvOS:**
  - Focused rows highlight, slightly scale up, and can gain rounded corners, potentially affecting adjacent images. Prepare artwork with safe clearance and **never add custom corner-rounding masks** to row-adjacent images.
- **watchOS:**
  - **Limit row count** when possible for quick scanning; for legitimately long lists (e.g., many podcast subscriptions), show the most relevant items first with a way to view more rather than hiding items silently.
  - **Vertical page-based navigation:** Swiping vertically between detail views of consecutive list rows works **only when detail views are short and non-scrolling**. Constrain detail view length if you want to support vertical paging.

### Developer APIs & Videos
- **SwiftUI:** `List`, `Tables`, `ListStyle`
- **UIKit:** `UITableView`, `UIListContentConfiguration`, `UITableViewCell.AccessoryType.disclosureIndicator`
- **AppKit:** `NSTableView`
- **WWDC:** *Stacks, Grids, and Outlines in SwiftUI* (WWDC20 10031)

---

## 2. Collections (`collections`)

**Definition:** Manages an ordered set of content in a customizable, highly visual layout — ideal for **image-based content** and items of varying sizes.

### Best Practices & Platform Rules
- **Standard layouts first:** Default to standard **horizontal row** or **grid** layouts. Avoid novel custom layouts that confuse users or draw undue attention away from content.
- **Not for dense text:** Prefer a scrollable **List/Table** for text-heavy data.
- **Easy targeting & padding:** Provide adequate padding around items so focus/hover effects remain clear and items never overlap.
- **Standard + custom interactions:** Default gestures are tap to select, touch-and-hold to edit, and swipe to scroll; add custom gestures only when required.
- **Mutation animations:** Use standard (or purposeful custom) animations for inserting, deleting, and reordering items.
- **iOS / iPadOS dynamic layout caution:** Avoid changing a collection's layout dynamically while a user is viewing/interacting with it unless directly triggered by an explicit user action; ensure transitions are easy to track.
- **Platform availability:** Supported on iOS, iPadOS, macOS, tvOS, visionOS. **Not supported in watchOS.**

### Developer APIs
- **UIKit:** `UICollectionView` | **AppKit:** `NSCollectionView`

---

## 3. Boxes (`boxes`)

**Definition:** Creates a visually distinct container (visible border and/or background color, optional title) for a group of logically related information and components.

### Best Practices, Content & Platform Rules
- **Keep boxes small relative to their container:** As a box approaches the size of its containing screen/window, it stops communicating grouping and crowds surrounding UI.
- **Avoid nested boxes:** Do not nest boxes inside boxes to form subgroups (borders feel busy and constrained). Use **padding and alignment** to group subgroups within a box.
- **Optional succinct title:** Use a title when clarifying the relationship helps (also helps VoiceOver users predict box contents).
- **Strict title formatting:**
  - Brief descriptive phrase in **sentence-style capitalization**.
  - **No ending punctuation** — **EXCEPT** when used in a **settings pane**, where you **append a colon (`:`)** to the title.
- **Platform specifics:**
  - **iOS / iPadOS:** Default appearance uses **secondary and tertiary background colors**.
  - **macOS:** Displays the box's title **above** the box by default.
  - **visionOS:** Supported (no additional considerations).
  - **tvOS / watchOS:** **Not supported.**

### Developer APIs
- **SwiftUI:** `GroupBox` | **AppKit:** `NSBox`

---

## 4. Disclosure Controls (`disclosure-controls`)

**Definition:** Reveal and hide details and functionality related to specific views or controls via progressive disclosure. Keep the most-used controls always visible at the top of the hierarchy and hide advanced options by default.

### Two Distinct Types

| Control Type | Scope / Association | Collapsed Arrow | Expanded Arrow | Key Rules & APIs |
| :--- | :--- | :--- | :--- | :--- |
| **Disclosure Triangle** | Shows/hides info/options associated with a **view or list of items** (e.g., Keynote export advanced options, Finder folder list hierarchy). | Points **inward** from the leading edge (right in LTR). | Points **down**. | Always provide a **descriptive label** indicating what is disclosed (e.g., "Advanced Options"). Clicking/tapping toggles state and expands/collapses the view. AppKit: `NSButton.BezelStyle.disclosure`. |
| **Disclosure Button** | Shows/hides functionality associated with a **specific control** (e.g., macOS Save sheet button next to "Save As" field expanding folder browser). | Points **down**. | Points **up**. | Place **near the content** it shows/hides to make the relationship clear. **Maximum ONE disclosure button per view** (multiple buttons cause confusion). AppKit: `NSButton.BezelStyle.pushDisclosure`. |

### Platform Considerations & APIs
- **iOS, iPadOS, visionOS:** Available via SwiftUI `DisclosureGroup`.
- **macOS:** Both AppKit bezel styles (`NSButton.BezelStyle.disclosure`, `NSButton.BezelStyle.pushDisclosure`) + SwiftUI `DisclosureGroup`.
- **tvOS / watchOS:** **Not supported.**
- **WWDC:** *Stacks, Grids, and Outlines in SwiftUI* (WWDC20 10031)

---

## 5. Labels (`labels`)

**Definition:** Static, uneditable text that people can read (and often select/copy) appearing in buttons, list rows (often paired with symbols/images), and views to provide context.

### Component Selection & Best Practices
- **Right text component:**
  - Short, uneditable text → **Label** (`Label` / `Text` in SwiftUI, `UILabel` in UIKit, non-editable `NSTextField` with `isEditable = false` in AppKit).
  - Short, editable text → **Text field**.
  - Long text (read-only or editable, multiline/styled) → **Text view**.
- **Typography:** Prefer **system fonts**; labels support **Dynamic Type** by default where available. Custom fonts must preserve legibility.
- **Selectability:** Make useful label text **selectable and copyable** (e.g., error messages, locations, IP addresses).

### System Semantic Label Colors (Visual Hierarchy)

| System Label Level | Intended Usage | iOS / iPadOS / tvOS / visionOS | macOS | Vibrancy Note (`Materials`) |
| :--- | :--- | :--- | :--- | :--- |
| **Label** (Primary) | Primary information | `label` | `labelColor` | Default highest contrast on all materials |
| **Secondary label** | Subheadings, footnotes, supplemental text | `secondaryLabel` | `secondaryLabelColor` | Works on all materials |
| **Tertiary label** | Unavailable items, inactive behaviors | `tertiaryLabel` | `tertiaryLabelColor` | Works on all materials (muted in visionOS) |
| **Quaternary label** | Watermark text | `quaternaryLabel` | `quaternaryLabelColor` | **Avoid on `thin` and `ultraThin` materials** (insufficient contrast) |

### Platform Considerations
- **macOS:** Implemented via `NSTextField` with `isEditable = false`.
- **watchOS:** Provides auto-updating **Date & Time** text components (configurable format, calendar, time zone) and **Countdown / Count-up Timer** text components (SwiftUI `Text`). System automatically adapts layout to fit available space and updates without app input; ideal for complications.

---

## 6. Outline Views (`outline-views`)

**Definition:** Presents hierarchical data in a scrolling list of cells organized into rows and one or more columns, with disclosure triangles on parent containers (e.g., macOS Finder List View). Frequently placed in the leading pane of a split view.

### Best Practices & Interaction Specifications
- **Hierarchical only:** Use a flat **Table** for non-hierarchical data.
- **Hierarchy in Column 1 only:** Expose parent/child disclosure hierarchy **strictly in the first (primary) column**; additional columns show supplemental attributes (Date Modified, Size, Kind).
- **Column headings:** Always include in multi-column outline views. Nouns or short noun phrases, **title-style capitalization**, **no punctuation (explicitly no trailing colon)**. Single-column outline views without a header need a surrounding label for context.
- **Sorting:** Support clicking column headers to toggle ascending/descending sort. Sorting the primary column sorts **within each hierarchy level** (e.g., top-level folders sorted, then children inside each folder sorted). Secondary behind-the-scenes sort keys are fine.
- **Column resizing:** Always allow users to resize columns.
- **Progressive expansion shortcut:** Clicking a disclosure triangle expands that folder only; **Option-clicking** expands the folder and **all of its subfolders**.
- **State persistence:** **Persist and restore expansion state** across sessions so users don't have to re-navigate deep trees.
- **Alternating row colors:** Recommended for wide/multi-column outline views to aid horizontal eye tracking.
- **Inline editing vs opening:** Support **single-click** to edit a cell's contents and **double-click** to perform the primary open action (e.g., edit filename vs open file). Allow reordering/adding/removing rows where useful.
- **Truncation:** Prefer **centered (middle) ellipsis** over clipping so both start and end remain recognizable.
- **Search integration:** Pair lengthy outline views with a toolbar search field.

### Platform Considerations & APIs
- **Platform availability (HIG):** macOS-specific component (`NSOutlineView`); HIG states *Not supported in iOS, iPadOS, tvOS, visionOS, or watchOS* (though SwiftUI `OutlineGroup` provides cross-platform SwiftUI outline data modeling).
- **WWDC:** *Stacks, Grids, and Outlines in SwiftUI* (WWDC20 10031)

---

## 7. Column Views (`column-views`)

**Definition:** Also called a **browser** (`NSBrowser`); navigates a deep hierarchy via a horizontal series of vertical columns where each column represents one hierarchy level. Parent items display a trailing triangle icon; selecting a parent populates the next column with its children.

### Best Practices & Platform Rules
- **When to use:** Deep hierarchies where users frequently jump back and forth across levels and **do not need column-based sorting** (unlike lists/tables/outlines).
- **Root in Column 1:** Always show the root level in the leftmost column so users can scroll left to restart from the top.
- **Leaf preview column:** When selecting a leaf item (no children), show a preview and metadata (e.g., Finder shows file preview, creation/modification dates, type, size) in the next column.
- **Resizable columns:** Allow resizing columns so long item names aren't clipped.
- **Platform availability:** **macOS only** (`NSBrowser`). On **iPadOS and visionOS**, use a **Split view** for hierarchical multi-column navigation.

---

## 8. Text Views (`text-views`)

**Definition:** Displays multiline, styled text of arbitrary height with scrolling when content overflows, optionally editable. Content is leading-aligned by default using the system `label` color.

### Best Practices & Platform Rules
- **When to use:** Long text, multiline editable text, or rich/styled text. Use a **Label** for short static text and a **Text field** for short editable text.
- **Legibility & accessibility:** Adopt **Dynamic Type**; verify readability with **Bold Text** and other accessibility settings even when mixing fonts, colors, or alignments.
- **Selectability:** Allow selection and copying for useful read-only text (error messages, serial numbers, IP addresses).
- **iOS / iPadOS:** Present the **appropriate virtual keyboard type** matching expected content when editable.
- **tvOS:** **Display-only.** Because tvOS minimizes text input, use **Text fields** (not Text views) for editable text.
- **macOS / visionOS / watchOS:** Standard support (no extra constraints).

### Developer APIs
- **SwiftUI:** `Text` | **UIKit:** `UITextView` | **AppKit:** `NSTextView`

---

# PART II: Presentation & Modality

## Quick-Reference Presentation Component Decision Matrix

| Need / Scenario | Recommended Component | Why / Alternatives |
| :--- | :--- | :--- |
| Critical, unexpected problem or irreversible confirmation | **Alert** | Interrupts immediately; max 3 buttons; works over any view (including popovers/sheets). |
| Clarifying choices directly resulting from a user-initiated action (e.g., Cancel composing → Delete Draft / Save Draft) | **Action Sheet** (`confirmationDialog`) | Expected response to intentional action; originates from source control in Liquid Glass. Not supported in visionOS (use alert/sheet/menu). |
| Scoped, self-contained task related to current context | **Modal Sheet** | Temporary focused task with explicit dismiss; single sheet at a time. |
| Supplementary tools/formatting affecting parent view simultaneously (iOS/iPadOS) | **Nonmodal Sheet** | Lets user interact with parent view without dismissing (e.g., Notes text formatting). |
| Small transient info/controls on wide screens (iPadOS/macOS/visionOS) | **Popover** | Anchored by arrow to source control; auto-saves on outside tap. On compact iOS width, adapt to a **Sheet**. |
| Floating inspector / repeated input-and-observe utility (macOS) | **Panel** (`NSPanel`) or Split View Inspector | Floats above windows; hides when app inactive; use **regular window** for static Info windows. |
| Complex/prolonged multistep flow or immersive media viewing | **Full-Screen Modal** (iOS/iPadOS), **New Window / Full Screen** (macOS), **Full Space** (visionOS) | Sheets become cumbersome and cause context loss for prolonged or deep hierarchies. |

---

## 9. Modality (`modality`)

**Definition:** A design technique presenting content in a separate, dedicated mode that prevents interaction with the parent view and requires an explicit dismissal action.

### When Modality Is Appropriate
1. Deliver critical information requiring immediate awareness/action.
2. Confirm or modify the user's most recent action.
3. Complete a distinct, narrowly scoped task without losing prior context.
4. Provide a focused/immersive experience or complex dedicated task (media viewing, photo/document editing).

### Core Best Practices
- **Use only with clear benefit:** Modality disrupts workflow and demands explicit dismissal; justify every modal barrier.
- **Keep modal tasks short and streamlined:** Complex modal tasks make users forget the suspended parent task.
- **Never build an "app within an app":** Avoid deep view hierarchies inside a modal. If subviews are unavoidable, enforce a **single linear path** and ensure navigation buttons can never be confused with the modal dismiss button.
- **Full-screen modal for in-depth tasks/media:** Minimizes distractions for video, photos, camera, markup, or photo editing. In **visionOS**, full-screen modal fills the app window in Shared Space, or expands immersively if transitioned to a Full Space.
- **Obvious dismissal following platform convention:**
  - **iOS, iPadOS, watchOS:** Top toolbar button (Cancel/Close) or swipe-down gesture.
  - **macOS, tvOS:** Explicit button inside the main content view.
- **Prevent accidental data loss:** Whether dismissed via gesture or button, if closing discards unsaved user content, intercept and ask for confirmation with a save/discard choice (e.g., an action sheet on iOS).
- **Clear task identity:** Always title the modal view (or provide explanatory text) naming the task so users retain their place.
- **One modal at a time (no stacking):** Never display multiple modal views simultaneously or stack sheets on sheets — increases cognitive load and looks disorganized. **Exception:** An **Alert** may appear on top of another modal view, but **never show more than one alert at a time**.

### Developer APIs & Videos
- **SwiftUI:** Presentation modifiers | **UIKit:** `UIModalPresentationStyle` | **AppKit:** Modal Windows and Panels
- **WWDC:** *Get to know the new design system* (WWDC25 356)

---

## 10. Sheets (`sheets`)

> **Recent HIG Update (March 24, 2026):** Updated sheet button placement and multi-step flow button rules.

**Definition:** Helps people perform a scoped task closely related to their current context (e.g., attaching a file, choosing a save location, composing an item).

### Modal vs. Nonmodal Anatomy
- **macOS, tvOS, visionOS, watchOS:** Always **modal** (blocks parent view until dismissed).
- **iOS and iPadOS:** Can be **modal** OR **nonmodal**. A nonmodal sheet lets people interact with the parent view while the sheet remains open (e.g., Notes formatting sheet stays open as users select different text spans and immediately reflects each selection's formatting).
- **Alternatives for supplementary nonmodal UI:** Nonmodal sheet (iOS/iPadOS), **Panel** (macOS), **Split view** (visionOS).

### Sheet Navigation & Dismissal Buttons (March 24, 2026 Rules)
Three standard button roles:
- **Cancel (or Close):** Dismisses sheet **without saving changes** (standard in most sheets).
- **Done:** Dismisses sheet **after completing a task or explicitly saving changes**.
- **Back:** Navigates to the previous step in a multi-step flow or parent view — **never dismisses the sheet**.

**Strict Button Pairing & Placement Rules (Do / Don't):**
- **DO pair Done with an exit/back alternative:** Always pair **Done** with **Cancel** (single view) or **Back** (subsequent/final steps).
- **DON'T show Done alone** in the top-trailing corner — implies completing the task is the only way out.
- **DON'T show all three buttons (Back + Cancel + Done) together** (e.g., Back top-left + Cancel & Done both top-right is explicitly prohibited).

#### iOS / iPadOS Toolbar Placement Table

| Flow Type / Step | Top-Leading Edge | Top-Trailing Edge |
| :--- | :--- | :--- |
| **Single-view sheet** | **Cancel** (or Close) | **Done** (when present) |
| **Multi-step — First step** | **Cancel** | **Done** *(inactive/disabled)* |
| **Multi-step — Subsequent step** | **Back** | **Done** *(inactive/disabled)* |
| **Multi-step — Final step** | **Back** | **Done** *(active/enabled)* |

### Detents, Grabber & Liquid Glass (iOS / iPadOS)
- **Detents** (resting heights, designed for iPhone; UIKit `detents`):
  - **Large** (automatic default): fully expanded sheet height.
  - **Medium**: ~half of fully expanded height. Adding `.medium` allows resting at both medium and large; specifying **only** `.medium` locks the sheet from expanding to full height.
  - **Custom detents:** One or more custom heights supported.
  - **When to use medium detent:** Progressive disclosure (e.g., Share sheet surfaces top actions immediately without resizing; scroll/drag expands for more). Omit medium detent when full height is needed from the start (e.g., Mail/Messages compose).
- **Grabber (`prefersGrabberVisible`):** Small horizontal indicator at the top edge of resizable sheets.
  - Signals drag-to-resize; **tapping it cycles through detents**.
  - **Critical for accessibility:** Enables **VoiceOver** users to resize sheets without seeing the screen.
- **Swipe to dismiss:** Always support vertical swipe-down dismissal. If there are unsaved changes when the swipe begins, intercept with an **action sheet** to confirm discard/save.
- **Liquid Glass treatment:** Rounder concentric corners; half sheets (medium detent) are **inset from the display edge** using Liquid Glass so underlying content peeks around them; expanding to full height transitions to a **more opaque appearance** to maintain focus. Remove custom `UIVisualEffectView` backgrounds.
- **iPadOS styles:** Prefer **Page sheet** or **Form sheet** (`UIModalPresentationStyle`) — centered default size over dimmed background for consistency.
- **Single sheet rule:** Display only **one sheet at a time** from the main interface. If an action inside Sheet A triggers Sheet B, close Sheet A before showing Sheet B (optionally re-open Sheet A after Sheet B closes).
- **Complex flows:** Use `UIModalPresentationStyle.fullScreen` (iOS/iPadOS), a new window or Full Screen (macOS), or a Full Space (visionOS) instead of a sheet.

### Platform Considerations
- **macOS:**
  - Cardlike rounded view floating centered on top of its dimmed parent window (e.g., Notes "What's New").
  - Choose a reasonable default size; users generally don't expect to resize sheets, though supporting resizing is helpful when expanding clarifies content.
  - **Window-modal, not app-modal:** Opening a sheet brings its parent window (and that document's modeless panels) forward, **but users must still be able to bring forward and interact with OTHER windows in the app** without dismissing the sheet first.
  - For repeated input-and-observe workflows (e.g., Find and Replace), use a **Panel**, not a sheet.
- **visionOS:**
  - Floats in front of and dims its parent window, becoming the interaction target.
  - **Don't emerge from the bottom edge of a window** — center it in the user's **field of view**.
  - Default size should preserve parent window context (avoid covering most/all of the window); optionally allow resizing.
- **watchOS:**
  - Full-screen view sliding over app content; semitransparent with a system material that blurs and desaturates covered content (do not remove/replace default modal sheet material).
  - Use **only** when a modal task requires a custom title or custom content; otherwise prefer an **Alert** or **Action sheet**.
  - Keep interactions brief and occasional; never use a sheet for hierarchical navigation.
  - **Top-leading dismiss button (Do/Don't):** Prefer the default **Cancel** button or an **SF Symbol**. **DON'T** use a custom **Back** button (misleads users into expecting hierarchical navigation) and **DON'T** use a text label that looks like a page/app title (e.g., "Page title" — users won't realize it dismisses the sheet).
- **tvOS:** Always modal; no additional platform-specific constraints.

### Developer APIs
- **SwiftUI:** `sheet(item:onDismiss:content:)`
- **UIKit:** `UISheetPresentationController` (`detents`, `prefersGrabberVisible`), `UIModalPresentationStyle`
- **AppKit:** `presentAsSheet(_:)`

---

## 11. Popovers (`popovers`)

**Definition:** A transient floating view appearing above other content when people click or tap a control or interactive area, anchored visually to its source.

### Best Practices & Interaction Rules
- **Small, scoped functionality:** Limit to a few related tasks (e.g., Calendar event date/time/calendar editor) because it disappears immediately after interaction.
- **Space-saving alternative:** Use popovers instead of persistent sidebars/panels when supplementary controls are only needed temporarily.
- **Arrow & positioning:** Point the popover's arrow **as directly as possible** to the triggering element. Avoid covering the triggering element or essential context the user needs to see while interacting.
- **Dismissal & Close buttons:**
  - Normally dismisses automatically when clicking/tapping outside its bounds or choosing an item (keep open if multiple selections are allowed until explicit dismiss or outside click/tap).
  - Include an explicit Close / Cancel / Done button **only** when confirmation/guidance adds clarity (e.g., exiting with vs without saving).
- **CRITICAL — Auto-save on nonmodal dismiss:** **Always save work** when a nonmodal popover closes via an outside click/tap (users may dismiss accidentally). **Only discard changes** when the user taps an explicit **Cancel** button.
- **One popover at a time:** Never show multiple popovers simultaneously or cascade one popover from inside another. Close the open popover before opening a new one.
- **Single-tap switch:** When multiple toolbar buttons open different popovers, let clicking/tapping Button B close Popover A and open Popover B in **one gesture**.
- **Layering rule:** **Never display another view on top of a popover — EXCEPT an Alert.**
- **Sizing & transitions:** Size tightly to fit content and anchor; system adjusts if needed. Animate size changes smoothly when toggling between condensed and expanded states so it doesn't look like a replacement popover.
- **Liquid Glass:** Uses **regular** Liquid Glass for text legibility; buttons fluidly morph into popovers. Remove custom `UIVisualEffectView` backgrounds inside popover content views.
- **Never for warnings:** People can miss or accidentally dismiss popovers — use an **Alert** for warnings.
- **Help copy:** Never use the word *"popover"* in user-facing help documentation; name the task or control directly (e.g., "Select the Show button," not "Select the Show button at the bottom of the popover").

### Platform Considerations
- **iOS / iPadOS:** **Avoid popovers in compact width size classes.** Reserve popovers for wide/regular views; dynamically adapt compact views to a full-screen modal view or **sheet**.
- **macOS (Detachable Popovers):** Popovers can be made **detachable** — dragging detaches the popover into a floating **panel** that stays visible while users interact elsewhere (e.g., Calendar event popover). Make **minimal visual changes** when detached to preserve context.
- **visionOS:** Supported (no additional considerations).
- **tvOS / watchOS:** **Not supported.**

### Developer APIs
- **SwiftUI:** `popover(isPresented:attachmentAnchor:arrowEdge:content:)`
- **UIKit:** `UIPopoverPresentationController`
- **AppKit:** `NSPopover`

---

## 12. Alerts (`alerts`)

**Definition:** A modal view delivering critical, immediate information (problems, unexpected data-loss warnings, purchase/action confirmations).

### Best Practices
- **Use sparingly:** Alerts interrupt workflow; overuse trains people to dismiss without reading.
- **Never purely informational if avoidable:** Don't interrupt with non-actionable status info — surface passive inline indicators instead (e.g., Mail shows an inline offline indicator users can inspect).
- **Skip alerts for common, undoable destructive actions:** Do not warn on routine deletions (deleting an email or moving a file to Trash) where data loss is the user's explicit intent and Undo exists. Reserve alerts for **uncommon, irreversible** destructive actions.
- **Never show an alert at app launch:** Present new info discoverably in the UI; for startup errors (e.g., offline), show cached/placeholder data plus a nonintrusive inline banner/label.

### Anatomy & Elements by Platform
- **All platforms:** Title + optional informative message + **up to 3 buttons**.
- **Text field:** Supported on **iOS, iPadOS, macOS, visionOS** — include **only** when user input is strictly required to resolve the situation (e.g., secure password field).
- **Icon & accessory view:** Supported on **macOS and visionOS**.
- **Suppression checkbox & Help button:** Supported on **macOS** only.

### Exact Copywriting, Capitalization & Punctuation Rules
- **Tone:** Direct, neutral, approachable — never oblique, accusatory, or minimizing severity.
- **Title:**
  - Must be specific and informative (what happened, context, why). Never vague ("Error", "Error 329347 occurred").
  - Keep short — **avoid wrapping past 2 lines**.
  - **Complete sentence** → **sentence-style capitalization + ending punctuation**.
  - **Sentence fragment** → **title-style capitalization + NO ending punctuation**.
- **Informative text:** Optional — include **only** if it adds value. Keep as short as possible, using **complete sentences, sentence-style capitalization, and ending punctuation**.
- **Don't explain buttons:** Clear alert copy and button labels should be self-explanatory. In rare cases needing guidance, use device-agnostic phrasing like *choose* and reference button titles **exact-case without quotation marks**.

### Button Titles, Placement, Default & Destructive Rules
- **Titles:** 1–2 words, verbs/verb phrases tied directly to the outcome ("View All", "Reply", "Ignore", "Erase", "Convert", "Clear", "Delete"). **Title-style capitalization, no ending punctuation.**
- **Avoid "OK" / "Yes" / "No":**
  - Never use **"Yes"** or **"No"**.
  - Use **"OK"** **only** in purely informational alerts — never in confirmation alerts (ambiguous whether "OK" means "proceed" or "I understand the warning").
  - Always use **"Cancel"** for a cancellation button.
  - For a single-button alert where that button is the default, use **"Done"** (not "Cancel").
- **Placement:**
  - **Horizontal button row:** Most likely / **default** button on the **trailing side** (right in LTR); **Cancel** on the **leading side** (left in LTR).
  - **Vertical button stack:** Most likely / **default** button at the **top**; **Cancel** at the **bottom**.
- **Subtle Destructive vs. Default Rule (Feb 2, 2024 HIG):**
  - Apply the **destructive** style to draw attention to a destructive action the user **did NOT deliberately choose** as their primary intent.
  - When a user **deliberately chooses** a destructive action (e.g., *Empty Trash*), the confirmation button does **not** need the destructive style because pressing `Return` to confirm their deliberate intent outweighs reaffirming destructiveness.
  - Always pair any destructive action with a **Cancel** button, and **never make Cancel the default button**.
  - To force users to read a critical alert instead of reflexively hitting `Return`, **make NO button the default button**.

### Keyboard & System Cancellation Shortcuts

| Cancel Action | Platforms |
| :--- | :--- |
| Exit to Home Screen | iOS, iPadOS |
| Press `Escape` (`Esc`) or `Command-Period` (`⌘.`) on attached keyboard | iOS, iPadOS, macOS, visionOS |
| Press `Menu` on remote | tvOS |

### Platform Considerations
- **iOS / iPadOS:**
  - Use an **Action sheet** (not an alert) when offering multiple choices related to an intentional action (e.g., canceling a Mail draft → Delete Draft / Save Draft / Keep Editing).
  - Keep titles/messages concise so alerts **avoid scrolling** (even at larger Dynamic Type sizes).
  - Uses **regular Liquid Glass** for high text legibility.
- **macOS:**
  - Automatically displays the app icon (can override with an alternative icon/symbol).
  - Supports **repeating alert suppression checkbox**, custom **`accessoryView`**, and **Help button**.
  - **Caution symbol (`exclamationmark.triangle`):** Use **sparingly** — only when extra attention is truly needed for *unexpected* data loss. **Do NOT use** for tasks whose sole purpose is removing/overwriting data (e.g., Save overwrite, Empty Trash).
- **visionOS:**
  - **Shared Space:** Appears in front of the app window, **slightly forward along the z-axis**; stays anchored to the window if the user moves the window without dismissing.
  - **Full Space:** Centered in the wearer's **field of view**.
  - **Accessory view exact specs:** **Maximum height `154 pt`**, **`16 pt` corner radius**.
- **tvOS / watchOS:** No additional considerations beyond platform anatomy.

### Developer APIs
- **SwiftUI:** `alert(_:isPresented:actions:)` | **UIKit:** `UIAlertController` | **AppKit:** `NSAlert`

---

## 13. Action Sheets (`action-sheets`)

**Definition:** A modal view presenting choices directly related to an action the user just initiated (SwiftUI: **confirmation dialog** across all platforms; UIKit: `UIAlertController.Style.actionSheet` on iOS, iPadOS, tvOS).

### Best Practices & Anatomy
- **Action sheet vs. Alert:** Use an action sheet for **clarifying choices tied to an intentional user action** (e.g., canceling a Mail draft → *Delete Draft* or *Save Draft*). Alerts are unexpected interruptions about problems/state changes.
- **Action sheet vs. Menu (iOS/iPadOS):** Action sheets appear *in response to an action* requiring clarifying choices; **Menus** appear when the user explicitly chooses to reveal options.
- **Use sparingly:** Still interrupts the workflow.
- **Single-line title:** Keep titles short enough for **one line** to avoid truncation or scrolling.
- **Optional message:** Omit unless strictly needed; title + action context is usually sufficient.
- **Destructive choices at the TOP:** Apply destructive style (`ButtonRole.destructive` / `UIAlertAction.Style.destructive`) and place destructive buttons at the **top** of the action sheet where they are most prominent.
- **Cancel button placement:** Provide a Cancel button whenever needed to reject potentially destructive actions. Place at the **bottom** of the action sheet (or **upper-left corner in watchOS**). SwiftUI `confirmationDialog` adds Cancel automatically.

### Liquid Glass (iOS 26 / iPadOS 26) Transformation
- **Originates from the source control** (inline popover-like morph from the initiating button) instead of rising from the bottom screen edge.
- **Non-blocking outside interaction:** While active in Liquid Glass, allows users to interact with other parts of the interface.
- **Mandatory source anchoring:** Always provide the originating element:
  - SwiftUI: `confirmationDialog(_:isPresented:titleVisibility:presenting:actions:)`
  - UIKit: `sourceView` / `sourceItem`
  - AppKit: `beginSheetModal(for:completionHandler:)`

### Platform Considerations
- **iOS / iPadOS:** **Avoid scrolling action sheets** — too many options slow decisions and cause accidental taps while scrolling.
- **watchOS:**
  - System-defined layout: title + optional message (top half) + stacked buttons (bottom half) + required Cancel button in upper-left corner.
  - Three button styles: **Default** (no special meaning), **Destructive** (destroys user data / destructive action), **Cancel** (dismisses without acting).
  - **Hard button limit:** **Maximum 4 buttons total, including the required Cancel button** (i.e., **at most 3 action choices**).
- **macOS / tvOS:** Supported via SwiftUI `confirmationDialog` (and UIKit on tvOS); no additional constraints.
- **visionOS:** **Not supported.**

### Developer APIs
- **SwiftUI:** `confirmationDialog(_:isPresented:titleVisibility:actions:)`
- **UIKit:** `UIAlertController.Style.actionSheet`

---

## 14. Panels (`panels`)

**Definition:** macOS-only floating utility window (`NSPanel`) floating above open document/main windows to provide supplementary controls, options, or info tied to the active window or current selection. Visually less prominent than main windows.

### Best Practices (Standard Panels)
- **Quick contextual adjustments:** Ideal for controls affecting the active selection, or repeated input-and-observe workflows (e.g., Find and Replace).
- **Inspector Panel vs. Info Window:**
  - **Inspector (Panel or Split View Inspector pane):** Dynamically updates to reflect whichever item is currently selected.
  - **Info Window (Regular Window — NOT a panel):** Permanently displays details for one fixed item regardless of selection changes.
- **Simple, direct controls:** Favor direct-manipulation controls (sliders, steppers) over text-entry or multi-step selection controls.
- **Title bar & naming:** Short title (noun or title-style noun phrase, e.g., "Fonts", "Colors", "Inspector") so users can drag and recognize it.
  - **Menu commands:** Never include the word *"panel"* — use "Show Fonts", "Show Colors", "Show Inspector".
  - **Help docs:** Refer by title ("Inspector") or append *"window"* when clarity helps ("Fonts window", "Colors window") — avoid confusing users by introducing "panel" as a separate window type.
- **Lifecycle & window management:**
  - **App active:** Bring all open panels to the front regardless of which window opened them.
  - **App inactive:** **Hide all open panels.**
  - **Window menu:** Commands to show/hide panels are allowed, but **never list panels in the Window menu's documents list**.
  - **Minimize button:** Generally **disable/hide** a panel's minimize button (panels appear only when needed and auto-hide when the app is inactive).

### HUD-Style Panels (`hudWindow`)
Dark, translucent floating panel for visual/media-centric workflows (e.g., QuickTime Player movie inspector).
- **Prefer standard panels.** Use a HUD **ONLY** when ALL applicable conditions hold:
  1. Media-oriented app presenting movies, photos, or slides.
  2. A standard panel would obscure essential visual content.
  3. **No standard controls needed** — except the **disclosure triangle**, most system controls clash with HUD styling.
- **Mode consistency:** Keep the same panel style when entering/exiting full-screen mode (don't flip a HUD into a standard panel or vice versa).
- **Color & size:** Use color sparingly (small high-contrast accents only); keep HUDs **small** so they never obstruct or compete with media.

### Platform Considerations & APIs
- **macOS only** (`NSPanel`, `NSWindow.StyleMask.hudWindow`). **Not supported on iOS, iPadOS, tvOS, visionOS, watchOS** (use modal/nonmodal sheets, split views, or `.inspector(isPresented:content:)` on other platforms).

---

# PART III: Status, Feedback & Progress Indicators

## 15. Feedback (`feedback`)

**Definition:** Informs users what is happening, what they can do next, the results of actions, and how to avoid mistakes. Match delivery intrusiveness to message significance (passive inline status vs disruptive alert).

### Best Practices & Platform Rules
- **Accessible multimodal delivery:** Combine **color, text, sound, and haptics** so users receive feedback regardless of mute state, gaze, or VoiceOver usage.
- **Inline contextual status:** Prefer passive status embedded near affected items (e.g., Mail toolbar displays last-updated timestamp and unread count without interrupting).
- **Alerts for critical actionable info only:** Overuse dulls impact.
- **Warn only for unexpected, irreversible data loss:** Never warn when data loss is the expected outcome (e.g., Finder doesn't warn on every Trash deletion).
- **Selective success confirmations:** Reserve explicit success feedback for high-stakes actions (e.g., Apple Pay transactions). Users assume ordinary actions succeed and only need to hear when they fail.
- **Explain failed commands:** Tell users when and *why* a command can't execute (e.g., Maps explaining directions can't share the same start and destination).
- **watchOS:** **Avoid indeterminate progress/loading indicators** — animated spinners force users to keep staring at their wrist. Reassure users they'll receive a **notification** when the task finishes instead.

### Developer APIs & Videos
- **UIKit:** Animation and haptics
- **WWDC:** *Designing Fluid Interfaces* (WWDC18 803), *Essential Design Principles* (WWDC17 802)

---

## 16. Loading (`loading`)

> **Recent HIG Update (June 9, 2025):** Updated guidance for downloading large assets in the background via Background Assets.

**Definition:** The ideal loading experience completes before users even notice it.

### Best Practices
- **Show something immediately:** Never show a blank screen while waiting — render **placeholder text, graphics, or animations (skeletons)** immediately and swap in live data as it arrives.
- **Non-blocking background loading:** Let users perform other actions while loading runs in the background (e.g., viewing next-level tips or in-game menus).
- **Unavoidably long waits:** Present interesting, accurately paced content (gameplay hints, tips, new-feature previews) — neither flashing too fast to read nor looping repetitively.
- **Background Assets framework:** Offload large downloads (game level packs, 3D models, textures) to download in the background immediately after install, during updates, or other nondisruptive times (`Background Assets`).
- **Showing progress:** If loading takes more than a moment or two, show a **determinate** progress indicator when duration is known, or **indeterminate** when unknown.
- **Games:** Standard system spinners can feel out of place in games — design **custom loading views/animations** matching the game's art style.
- **watchOS:** Avoid loading indicators whenever possible (display content immediately); if content genuinely needs 1–2 seconds, a loading indicator is still better than a blank screen.

### Developer APIs & Videos
- **Framework:** `Background Assets`
- **WWDC:** *Discover Apple-Hosted Background Assets* (WWDC25 325)

---

## 17. Progress Indicators (`progress-indicators`)

**Definition:** Transient visual indicators proving an app hasn't stalled during content loading or lengthy operations; appear only while active and disappear upon completion.

### Types & Visual Anatomy
- **Determinate** (known duration, e.g., file conversion):
  - **Progress bar:** Linear track filling from **leading to trailing**.
  - **Circular progress indicator:** Circular track filling **clockwise**.
- **Indeterminate** (unknown/unquantifiable duration, e.g., complex sync):
  - **Activity indicator (spinner):** Circular spinning graphic supported on **all platforms**.
  - **Indeterminate progress bar:** Horizontal completely filled bar cycling animated shades — **macOS only**.

### Best Practices
- **Prefer determinate over indeterminate:** Helps users decide whether to multitask, reschedule, or cancel.
- **Accurate, smooth pacing:** Even out progress advancement; jumping to 90% in 5 seconds and stalling on the final 10% for 5 minutes feels broken or deceptive.
- **Never freeze a progress indicator:** A stationary indicator signals a hung app. If stalled, display clear status feedback and recovery options.
- **Indeterminate → Determinate transition:** Switch an indeterminate **progress bar** to a determinate **progress bar** as soon as duration becomes computable.
- **NEVER morph circular ↔ bar:** Switching between a circular spinner and a horizontal bar disrupts layout and confuses users.
- **Succinct, meaningful labels:** Add context only when helpful; avoid vague filler words like *"loading"* or *"authenticating"*.
- **Consistent placement:** Keep progress indicators in predictable locations across screens and platforms.
- **User control (Cancel & Pause):**
  - Provide **Cancel** if halting has no negative side effects.
  - Add **Pause** alongside Cancel if halting loses work (e.g., partial download).
  - If canceling loses progress, show an **Alert** to confirm cancellation or resume.

### Platform Considerations
- **iOS / iPadOS — Refresh Content Controls (`UIRefreshControl`):**
  - Specialized activity indicator hidden by default above a scrollable list/table; revealed by pulling down to trigger immediate reload.
  - **Still perform periodic automatic refreshes** — never force users to manually pull-to-refresh for every update.
  - **Optional title:** Usually unnecessary (spinning animation is self-explanatory). Never explain *how* to refresh; include a short title **only** if it adds value (e.g., Podcasts showing last-updated time).
- **macOS:**
  - Supports both indeterminate **bar** and **circular spinner**.
  - Prefer a **spinner** for asynchronous background tasks (e.g., fetching mail) or tight spaces (inside a text field or beside a button).
  - **Don't label a spinning indicator** when triggered directly by the user.
- **watchOS:**
  - Renders in **white** over scene background by default; customizable via tint color. Supports linear bar, clockwise circular, and spinning activity indicator.
- **tvOS / visionOS:** Standard support (no extra constraints).

### Developer APIs
- **SwiftUI:** `ProgressView` | **UIKit:** `UIProgressView`, `UIActivityIndicatorView`, `UIRefreshControl` | **AppKit:** `NSProgressIndicator`

---

## 18. Gauges (`gauges`)

**Definition:** Displays a specific numerical value within a bounded range, optionally communicating minimum/maximum endpoints and semantic color gradients (e.g., temperature).

### Anatomy & Styles
- **Path shapes:** **Circular** or **Linear**.
- **Value indicators:**
  - **Standard style:** Displays a point indicator along the path at the current value.
  - **Capacity style:** Displays a fill along the path stopping at the current value.
- **Accessory variant:** Available for both circular and linear (standard and capacity); echoes watchOS complications and works well in **iOS Lock Screen widgets**.

### Best Practices
- **Succinct labels for current value + both endpoints:** Even when a style hides some labels visually, **VoiceOver reads the visible labels** to convey meaning.
- **Semantic gradients:** Fill the track with a meaningful gradient (e.g., blue-to-red for cold-to-hot temperature) to reinforce range semantics.

### Platform Considerations
- **macOS — Level Indicators (`NSLevelIndicator`):** In addition to SwiftUI `Gauge`, macOS defines level indicators with three roles:
  1. **Capacity** (default **green** fill):
     - **Continuous:** Translucent horizontal track filled with a solid bar — **prefer for large value ranges**.
     - **Discrete:** Row of equally sized separate rectangular segments matching total capacity; segments fill **completely, never partially** (avoid for large ranges where segments shrink too small).
     - **Dynamic / Tiered colors:** Change fill color at key thresholds (low/warning/critical) either across the entire bar or as a **tiered sequence** (e.g., red → yellow → green segments in one bar).
  2. **Rating:** See *Rating indicators* (`NSLevelIndicator.Style.rating`).
  3. **Relevance** *(rare)*: Shaded horizontal bar showing search result relevancy when sorting/comparing.
- **iOS, iPadOS, visionOS, watchOS:** Standard SwiftUI `Gauge` support.
- **tvOS:** **Not supported.**

### Developer APIs
- **SwiftUI:** `Gauge` | **AppKit:** `NSLevelIndicator`

---

## 19. Activity Rings (`activity-rings`)

**Definition:** Displays a single individual's daily progress toward **Move**, **Exercise**, and **Stand** goals (`HKActivityRingView` from HealthKit).

### Strict Semantic & Visual Rules
- **Relevant apps only:** Display in health/fitness apps (especially HealthKit contributors) — e.g., during live workout metrics or post-workout summaries.
- **Exclusive semantic meaning:** Use **ONLY** for Move, Exercise, and Stand progress. Never repurpose Activity rings for other metrics, and never depict Move/Exercise/Stand in a custom ring element.
- **Single-person only:** Never aggregate multiple people's data; always make clear *whose* progress is shown via label, photo, or avatar.
- **Unalterable visual treatment:**
  - **Never alter ring colors** (no filters, tinting, or opacity modifications).
  - **Always display on a pure black background.**
  - Prefer enclosing rings + black background in a **circle using corner radius** on the container view — **NOT a circular mask**.
  - Ensure black background stays visible around the outermost ring (add a thin black outer stroke if needed); **no gradients, shadows, or visual effects**.
  - Scale proportionally to fit surrounding UI; **adapt surrounding UI to the rings — never alter the rings to match your UI**.
- **Minimum margin rule:** Maintain an outer margin **no less than the distance between rings**; never crop, obstruct, or encroach upon this margin or the rings.
- **Exact RGB Colors for Associated Text Labels / Goal Values:**

| Ring | Exact RGB | Hex Equivalent |
| :--- | :--- | :--- |
| **Move** | `R: 250, G: 17, B: 79` | `#FA114F` |
| **Exercise** | `R: 166, G: 255, B: 0` | `#A6FF00` |
| **Stand** | `R: 0, G: 255, B: 246` | `#00FFF6` |

- **Separate from other ring graphics:** Use padding, dividers, labels, distinct color, and scale so non-Activity rings are never confused with Activity rings.
- **Notifications:** Never duplicate Activity app Move/Exercise/Stand notifications, and **never show Activity ring graphics inside notifications** (referencing unique app-specific progress in text is allowed).
- **Zero decoration or branding:** Never use Activity rings as decorative background art, in labels, in app icons, or in marketing materials.

### Platform Considerations
- **iOS (`HKActivityRingView`):** Automatically adapts based on Apple Watch pairing:
  - **Apple Watch paired:** Displays all **3 rings** (Move, Exercise, Stand).
  - **No Apple Watch paired:** Displays **Move ring only** (approximated from steps and workouts). Activity history may legitimately mix 3-ring and 1-ring days.
- **watchOS:** Always shows all **3 rings**.
- **iPadOS:** Supported (no additional considerations).
- **macOS, tvOS, visionOS:** **Not supported.**

### Developer APIs & Videos
- **HealthKit:** `HKActivityRingView`
- **WWDC:** *Track workouts with HealthKit on iOS and iPadOS* (WWDC25 322), *Build custom workouts with WorkoutKit* (WWDC23 10016), *Build a workout app for Apple Watch* (WWDC21 10009)

---

## 20. Rating Indicators (`rating-indicators`)

**Definition:** Horizontally arranged graphical symbols (default: **stars**) communicating a ranking level.

### Exact Specifications & Platform Rules
- **Whole symbols only:** **Never displays partial symbols** — rounds values to complete symbols.
- **Fixed spacing:** Symbols maintain uniform spacing and **do not stretch or shrink** to fill component width.
- **Inline editing:** In ranked lists, let users change an item's rating **inline** without navigating to a separate edit screen.
- **Custom symbols:** Only replace the default star if the replacement's ranking meaning is immediately obvious.
- **Platform availability:** **macOS only** (`NSLevelIndicator.Style.rating`). **Not supported in iOS, iPadOS, tvOS, visionOS, or watchOS.**

---

# PART IV: Core UX Patterns

## 21. Settings (`settings`)

**Definition:** Configuration options letting users customize an app or game while preserving an out-of-the-box experience that "just works."

### Three-Tier Placement Architecture

| Setting Tier | Where It Belongs | What Goes Here |
| :--- | :--- | :--- |
| **1. Task-Specific Options** | **Inline inside the task/view itself** (toolbars, menus, view controls) | Showing/hiding view parts, sorting/reordering collections, filtering lists. Avoid burying in Settings — it disconnects options from immediate visual feedback. *(In games, gameplay adjustments happen during play, not in Settings.)* |
| **2. General App Settings** | **In-app custom Settings area** | Infrequently changed app-wide options: interface style, window config, account details, game-saving behavior, keyboard mappings. |
| **3. System Settings** | **System-provided Settings app** | **Only the most rarely changed** app options (plus system-managed permissions: location, camera, mic, notifications, Siri, Search). Offer a deep-link button inside your app to open it directly if relevant. |

### Core Best Practices
- **Smart defaults first:** Pick defaults (including automatic device performance scaling for games) so most users never need to open Settings before enjoying the app.
- **Minimize total settings:** Too many options overwhelm users and bury useful controls.
- **Standard shortcuts:** Support **`Command-Comma` (`⌘,`)** with a physical keyboard (and **`Esc`** in games).
- **Auto-detect instead of asking:** Detect connected controllers, accessories, Dark Mode, etc. automatically rather than asking via settings.
- **Never duplicate systemwide settings:** Respect global accessibility, scrolling, and authentication preferences; offering custom duplicates confuses users about scope and implies system settings are ignored.

### Platform Considerations
- **macOS (Custom Settings Window):**
  - **Entry point:** Place **Settings…** in the **App menu**. **Avoid adding a Settings button to document/main window toolbars** (wastes prime command space). Put document-level options in the **File menu**.
  - **Window controls:** **Dim the minimize and maximize buttons** (`⌘,` reopens instantly; window auto-sizes per pane).
  - **Toolbar:** Use a **noncustomizable, always-visible toolbar** switching between **panes**, always highlighting the active toolbar button for spatial stability.
  - **Window title:** Dynamically update to match the **currently visible pane** (or `*App Name* Settings` if single-pane).
  - **State restoration:** **Reopen to the most recently viewed pane.**
- **watchOS:** Apps/games **do NOT add custom settings to the system Settings app**. Expose a few essential options at the **bottom of the main view** or via a **More menu**.
- **iOS, iPadOS, tvOS, visionOS:** Follow the 3-tier hierarchy (no additional constraints).

### Developer APIs
- **SwiftUI:** `Settings` | **Foundation:** `UserDefaults` | **AppKit:** Preference Panes

---

## 22. Searching (`searching` + `search-fields`)

> **Recent HIG Update (June 8, 2026 & June 9, 2025):** Updated Liquid Glass search placement, semantic search tabs, scope bars, and tokens.

**Definition:** Enables finding content across the device (Spotlight), within an app, and within an open document/file.

### Core Search UX Best Practices
- **Primary placement when search is key:** Give search prominent positioning (bottom toolbar on iPhone, dedicated search tab in tab-bar apps, trailing top toolbar on iPad/Mac).
- **Single unified app search location:** Prefer one clearly identified global search entry point; add local/inline search only when clearly distinct sections need view-scoped filtering (e.g., iOS Music library filtering songs/albums).
- **Instant results while typing:** Start searching immediately on keystroke so results continuously refine.
- **Communicate scope clearly:** Use descriptive placeholder text, a **scope bar**, or a title indicating what is being searched (e.g., current mailbox vs all mailboxes).
- **Suggestions & privacy:** Show recent searches before typing and predictive suggestions while typing (`searchSuggestions(_:)`). **Consider privacy** before surfacing search history onscreen, and always provide a way to **clear search history**.
- **Prioritize & categorize results:** Rank most likely matches at the top to minimize scrolling; group by category where helpful.

### Scope Bars & Tokens
- **Scope bar:** Filters between clearly defined search categories (e.g., *All Mailboxes* vs *Current Mailbox*). **Default to the broader scope** and let users narrow down.
- **Tokens:** Encapsulated, selectable/editable visual chips representing structured search filters (e.g., a contact in Mail, "Photos" attribute in Messages). **Pair tokens with search suggestions** so users discover available tokens.

### Platform Search Placement (Liquid Glass / OS 26 Specs)

| Platform | Entry Point Options | Concrete Placement & Behavior Rules |
| :--- | :--- | :--- |
| **iOS (iPhone)** | **1. Tab bar (`Tab(role: .search)` / `UISearchTab`)** | **Standard tab:** Uniform in tab bar; opens a discovery landing page (genres, categories, suggestions, e.g., Apple TV) with search field at top.<br>**Button appearance:** System separates it as a **distinct trailing button**; tapping focuses search and raises keyboard immediately for fast transient lookup, returning user to prior tab on exit. |
| **iOS (iPhone)** | **2. Toolbar (Bottom or Top)** | **Bottom toolbar (preferred when room exists):** Expanded field (e.g., Settings, Mail, Notes) or toolbar button; animates smoothly upward above the keyboard on focus.<br>**Top toolbar (navigation bar):** Toolbar button when bottom content must remain unobstructed (e.g., Wallet pass stack) or no bottom toolbar exists. |
| **iOS (iPhone)** | **3. Inline field** | Placed directly above the filtered list when visually binding search to a single local section (pin to top toolbar on scroll to stay distinct from global search). |
| **iPadOS & macOS** | **1. Trailing edge of top toolbar** | Standard for multi-column split-view apps (Mail, Notes, Voice Memos) or filtering detail view (Freeform); keeps detail selection visible. |
| **iPadOS & macOS** | **2. Top of sidebar** | Ideal for filtering deep sidebar navigation (e.g., Settings) cleanly separated from a rich detail view. |
| **iPadOS & macOS** | **3. Dedicated sidebar / tab item** | For browse-and-discover apps (Music, TV) needing full canvas for categories and suggestions. Consider auto-focusing the field on arrival **EXCEPT on iPad with virtual-keyboard-only** (avoid unexpectedly popping up the keyboard). |
| **iPadOS (Compact)** | **Adaptive resizing** | Search field resizes fluidly with windows; in compact width, relocate above the content list column (like Notes/Mail). |
| **tvOS** | **Dedicated search screen** | Keyboard at top + scope bar + customizable results grid below (`UISearchController`). Heavily prioritize **suggestions & recent searches** to minimize remote typing. |
| **watchOS** | **Full-screen input** | Tapping search field launches a full-screen text-input control; returns to search field only after tapping **Cancel** or **Search**. |

### Systemwide Search (Spotlight — iOS, iPadOS, macOS)
- Index app content with descriptive **metadata** via Core Spotlight (`Adding your app's content to Spotlight indexes`).
- Supply a **Spotlight File Importer plug-in (`CSImportExtension`)** for custom file types.
- Offer **Quick Look generators** for custom file types so Spotlight and other apps render previews.
- Prefer **system Open and Save views** (include built-in systemwide search/filter).
- Support launching contextual Spotlight searches from within the app based on current selection.

### Developer APIs & Videos
- **SwiftUI:** `searchable(text:placement:prompt:)`, `searchSuggestions(_:)`, `Tab(role: .search)`
- **UIKit:** `UISearchTab`, `UISearchController`, `UISearchBar`, `UISearchTextField`
- **AppKit:** `NSSearchField`
- **Core Spotlight:** `CSImportExtension`, Quick Look
- **WWDC:** *Design intuitive search experiences* (WWDC26 292), *Get to know the new design system* (WWDC25 356)

---

## 23. Onboarding (`onboarding`)

**Definition:** Helps new users start quickly; occurs **strictly AFTER launching completes** (never part of the launch screen). Ideally, apps are self-explanatory through experience alone; any onboarding must be **fast, fun, and optional**.

### Best Practices
- **Teach interactively:** Let people actually perform actions, test features, or try game mechanics safely rather than passively reading static slides.
- **Prefer contextual tips over monolithic flows:** Deliver just-in-time, single-task tips anchored near the relevant UI using **TipKit** instead of front-loading an upfront tour users must memorize.
- **Keep prerequisite flows brief and enjoyable:** Avoid walls of information or multi-step memorization.
- **Make tutorials optional & never nag:** If users skip a tutorial on first launch, **never re-present it on subsequent launches** — make it easy to revisit later via Help, Account, or Settings.
- **Focus on your app only:** Don't waste onboarding explaining standard OS/device gestures.

### Additional Content & Requests
- **Splash screen (only if necessary):** Brief, beautiful, at-a-glance graphic right after launch — never feels like a delay.
- **Bundle initial assets:** Don't block onboarding behind large post-launch downloads; ship enough bundled media/content to enable immediate interaction.
- **No EULA / licensing walls:** Let the App Store display agreements and disclaimers before download. If legally unavoidable inside onboarding, integrate smoothly without disrupting flow.
- **Defer setup & customization:** Use sensible defaults so users immediately engage without upfront configuration wizards.
- **Permission timing:** Integrate private data/resource permission prompts into onboarding **only** if the app genuinely cannot function without them (explaining the benefit first). Otherwise, defer permission prompts until the user first invokes the feature that needs them.
- **Defer ratings & purchases:** Let users experience and enjoy the app before asking for ratings, reviews, or purchases.

### Developer APIs & Videos
- **Framework:** `TipKit`
- **WWDC:** *Discoverable design* (WWDC21 10126), *Designing Award Winning Apps and Games* (WWDC19 802), *Love at First Launch* (WWDC17 816)

---

## 24. Launching (`launching`)

**Definition:** Spans from opening the app (including initial download) until the first interactive screen is ready; onboarding happens *after* launching ends.

### Best Practices
- **Launch instantly:** Target near-instant readiness — users rarely tolerate waiting more than a couple of seconds.
- **Granular state restoration:** Restore the user's previous state on relaunch (exact scroll positions, open windows, window geometry/locations) so they never retrace steps.
- **Launch Screen vs. Splash Screen (Strict Separation):**
  - **Launch Screen** *(required on **iOS, iPadOS, tvOS**; **not applicable** on macOS, visionOS, watchOS)*: Displayed instantaneously by the OS and immediately replaced by Screen 1. Its **sole purpose** is perceived speed and responsiveness.
  - **Splash Screen** *(optional, post-launch)*: A brief branded graphic shown at the start of **onboarding** (or immediately after launch completes if there is no onboarding).

### Strict Launch Screen Rules (iOS, iPadOS, tvOS)
- **Downplay it:** Not onboarding, not a splash screen, not artistic expression.
- **Mirror Screen 1 closely:** Nearly identical layout/chrome to your first screen to eliminate jarring flashes (if your app opens to a solid color first, the launch screen should be that exact solid color). Match current **device orientation** and **appearance mode (Light/Dark)**.
- **NEVER include text** — even if Screen 1 contains text! Launch screens are static and **cannot be localized**.
- **DON'T advertise or brand:** Never resemble an "About" window or splash screen; omit logos/branding unless they are a permanent fixed element of Screen 1.

### Platform Considerations
- **iOS / iPadOS:**
  - Launch in the device's **current orientation** if supporting both portrait and landscape.
  - Single-orientation apps launch in their fixed orientation; **landscape-only** apps must support **both left and right landscape orientations**.
- **tvOS:**
  - Unlike tvOS layered parallax images, the **launch screen is static**.
  - **Live-viewing apps:** Consider auto-playing new or recently watched live content after a few seconds of inactivity upon launch.
- **visionOS:**
  - **Launch in the Shared Space first** even for fully immersive apps — provides context while loading and offers a user-controlled button to enter a **Full Space**, respecting other running apps in the Shared Space.
- **macOS / watchOS:** No launch screen required; restore state and launch immediately.

### Developer APIs & Videos
- **Xcode / UIKit:** Specifying your app's launch screen, Responding to the launch of your app
- **WWDC:** *Optimizing App Launch* (WWDC19 423), *Love at First Launch* (WWDC17 816)

---

# PART V: Master Anti-Patterns Checklist

| Domain | Anti-Pattern (DO NOT DO) | Required HIG Alternative |
| :--- | :--- | :--- |
| **Materials / Liquid Glass** | Applying Liquid Glass to content-layer elements (list cells, cards, app backgrounds), or keeping legacy `UIVisualEffectView` inside sheets/popovers. | Restrict Liquid Glass to floating functional/navigation chrome; use Standard Materials in content; let system frameworks render sheet/popover backgrounds. |
| **Lists & Tables** | Putting a trailing alphabet index on a list whose rows have disclosure indicators or info buttons. | Omit the index or remove conflicting trailing row controls. |
| **Lists & Tables** | Using an info button (`detailDisclosure`) for hierarchical drill-down, or a chevron for item details. | Chevron = drill-down navigation; Info button = item details only. |
| **Lists & Tables** | Leaving ALL-CAPS section headers or assuming OS 26 auto-uppercases headers. | Author section headers in **title-style capitalization**. |
| **Boxes** | Nesting boxes inside boxes, or making a box nearly full-screen. | Keep boxes compact; use padding and alignment for internal subgroups. |
| **Disclosure Controls** | Putting two or more **disclosure buttons** in a single view. | Max **1** disclosure button per view. |
| **Sheets** | Showing a **Done** button alone, OR showing **Back + Cancel + Done** all at once. | Pair Done with Cancel (single view / step 1) or Back (subsequent/final steps). Never show all three. |
| **Sheets** | Stacking one modal sheet directly on top of another. | Close the first sheet before presenting the second. |
| **Sheets (watchOS)** | Replacing Cancel with a "Back" button or a text label resembling a page title. | Use default Cancel or an unambiguous SF Symbol. |
| **Popovers** | Discarding edits when a nonmodal popover closes from an outside tap, or using a popover on compact iPhone screens, or showing a warning in a popover. | Auto-save on outside dismiss (discard only on explicit Cancel); adapt compact widths to a Sheet; use an Alert for warnings. |
| **Alerts** | Showing alerts at launch, for non-actionable info, or for routine undoable deletions; using "Yes"/"No" or ambiguous "OK" in confirmation alerts; making Cancel the default button. | Use inline status/cached UI at launch; verb button titles ("Delete", "Erase"); Cancel non-default; no default button when reading is critical. |
| **Action Sheets** | Failing to set `sourceView`/`sourceItem` in Liquid Glass, letting iOS action sheets scroll, or exceeding 4 buttons on watchOS. | Anchor to triggering control; keep short/non-scrolling; max 3 choices + Cancel (4 total) on watchOS; destructive at top, Cancel at bottom (watchOS top-left). |
| **Panels (macOS)** | Using a panel for a static Info window, listing panels in Window menu's document list, enabling Minimize, or using HUD style with standard controls. | Regular window for Info; omit from document list; disable minimize; standard panel unless media-centric with no standard controls. |
| **Progress & Loading** | Showing blank screens while loading, switching circular spinner ↔ progress bar, showing indeterminate spinners on watchOS, or faking 90%→100% progress. | Show skeletons/placeholders; keep progress smooth and honest; upgrade indeterminate bar → determinate bar; notify on completion in watchOS. |
| **Activity Rings** | Recoloring rings, placing on non-black background, applying circular mask, using for non-Move/Exercise/Stand data, multi-user rings, or marketing/decorative use. | Exact system appearance on black background with corner-radius circle, margin ≥ ring gap, single user, exact RGB labels (`250,17,79` / `166,255,0` / `0,255,246`). |
| **Settings** | Duplicating systemwide settings (Dark Mode, accessibility), hiding view-local filter/sort toggles in Settings, or putting a Settings button in a macOS window toolbar. | Keep task controls inline; respect system settings; put macOS Settings in App menu (`⌘,`). |
| **Onboarding & Launching** | Turning the launch screen into a branded splash screen, putting text on a launch screen, blocking onboarding behind downloads/EULAs, or re-showing skipped tutorials. | Mirror Screen 1 without text/branding on launch screen; optional brief splash screen *after* launch; interactive/TipKit onboarding; never re-nag skipped tutorials. |
