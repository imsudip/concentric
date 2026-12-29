# Apple Web Design Language Specification (Marketing, Product & Landing Pages)

> **Scope & Provenance:** This specification documents how Apple designs and engineers its **editorial, marketing, and product landing pages** (`apple.com`, flagship product pages such as `apple.com/iphone-18-pro/`, `apple.com/macbook-pro/`, and `developer.apple.com`), as distinct from Apple's native OS Human Interface Guidelines (iOS, macOS, visionOS, etc.).
>
> **Evidence Labeling Convention:**
> - **`[Verified Live Apple.com Spec]`** — Values extracted directly from Apple's live production SiteKit (`--sk-*`) and Apple Components (`ac-*`) stylesheets: `globalheader.css`, `ac-localnav/9/styles/ac-localnav.built.css`, `ac-globalfooter/8/en_US/styles/ac-globalfooter.built.css`, `/v/iphone-18-pro/e/built/styles/overview.built.css`, and `developer.apple.com/assets/styles/global.dist.css` + `dark-mode.css`.
> - **`[Design-System Pattern]`** — Documented editorial conventions, layout choreography, and cross-page architectural practices observed across Apple's marketing properties and WebKit design guidance.

---

## 1. Core Editorial Philosophy (Apple.com vs. Native App HIG)

Apple's native HIG optimizes for **task efficiency, persistent controls, and user-authored content density**. Apple's web marketing design system (**SiteKit / `ac-*`**) optimizes for the inverse: **cinematic pacing, single-message-per-viewport focus, and hardware-as-hero storytelling** `[Design-System Pattern]`.

| Dimension | Native OS HIG (iOS / macOS App) | Apple.com Web Marketing / Landing Page |
| :--- | :--- | :--- |
| **Primary Goal** | Tool utility, rapid manipulation, persistent state | Narrative persuasion, emotional clarity, deliberate pacing |
| **Chrome Density** | Persistent toolbars, tab bars, sidebars, inspectors | Ultra-minimal chrome (`44px` global nav + `52px` local ribbon); zero sidebars |
| **Canvas Strategy** | System-grouped inset lists, adaptive light/dark UI | Full-bleed **story bands** alternating Light (`#FFFFFF` / `#F5F5F7`) and Dark (`#000000` / `#161617`) |
| **Information Rate** | High density; scan and act immediately | **One idea per scroll beat**; generous negative space (`100px–180px` section breathing room) |
| **Typography Role** | Functional hierarchy (11pt–34pt Dynamic Type) | Monumental editorial contrast (`96px` / `80px` hero display vs. `17px` body and `12px` legal) |
| **Color Usage** | Semantic accents, tinted controls, vibrancy materials | Near-achromatic canvas (`#FFFFFF`, `#F5F5F7`, `#000000`, `#1D1D1F`) so **product photography provides 90%+ of visual color** |
| **Interactive Density** | Many concurrent actions per screen | Usually **1–2 actions per section** (one primary pill CTA + one secondary outline pill or chevron link) |

### Alternating Story Band Rhythm `[Verified Live Apple.com Spec]` + `[Design-System Pattern]`
Live inspection of Apple's flagship product pages (`<section>` class sequences on `/iphone-18-pro/`) reveals an intentional band alternation using `.theme-dark`, `.theme-light`, and `.background-alt`:
1. **Flagship "Pro" pages** open on pure black (`#000000`) with alternating `.theme-dark.background-alt` (`#161617` / `#1D1D1F`) bands for dramatic studio hardware photography, then pivot to a light `.background-alt` (`#F5F5F7`) band near the bottom for purchase incentives, trade-in, and product-lineup comparison.
2. **Consumer / Entry / Editorial pages** (e.g., `apple.com` homepage, standard iPhone, MacBook Air, iPad) alternate pure white (`#FFFFFF`) and light warm-cool gray (`#F5F5F7`) bands, using occasional `#000000` sections to spotlight display quality, night photography, or silicon performance.
3. **Rule of thumb:** Never stack two identical flat-colored sections with ambiguous boundaries; change surface tone (`#FFFFFF` ↔ `#F5F5F7`, or `#000000` ↔ `#161617`) or separate with full-bleed edge-to-edge photography.

---

## 2. Navigation Chrome on the Web

Apple's web chrome consists of exactly **three standardized tiers**: Global Navigation (`globalheader`), Local Product Ribbon (`ac-localnav`), and Structured Global Footer (`ac-globalfooter`).

### 2.1 Global Navigation Bar (`#globalnav`) `[Verified Live Apple.com Spec]`
Extracted from `/api-www/global-elements/global-header/v1/assets/globalheader.css`:

- **Height:**
  - Desktop (`>= 834px`): `--r-globalnav-height: 44px`
  - Mobile / Narrow Tablet (`<= 833px`): `--r-globalnav-height: 48px`
- **Container & Alignment:**
  - `.globalnav-content`: `max-width: 1024px; margin: 0 auto; width: 100%;`
  - Horizontal safe padding: `padding-inline: max(22px, env(safe-area-inset-left/right))`
  - `.globalnav-list`: `display: flex; justify-content: space-between; margin: 0 -8px; height: 44px; list-style: none;`
- **Surface & Translucency (Frosted Glass):**
  - Backdrop blur: `--globalnav-backdrop-filter: saturate(180%) blur(20px)`
  - Light translucent background: `rgba(250, 250, 252, 0.8)` (or `0.92` fallback / `#fafafc` when flyout menu is open)
  - Dark translucent background: `rgba(22, 22, 23, 0.88)` (`#161617` when flyout menu is open)
- **Link Typography & Colors:**
  - Desktop nav links (`.globalnav-link`): `12px`, `line-height: 1`, `font-weight: 400`, `letter-spacing: -0.01em`, `SF Pro Text`, horizontal padding `8px`, `white-space: nowrap`.
  - Light ink: `rgba(0, 0, 0, 0.8)` default → `#000000` hover (`--r-globalnav-color-secondary: #333336`).
  - Dark ink: `rgba(255, 255, 255, 0.8)` default → `#FFFFFF` hover (`--r-globalnav-color-secondary: #E8E8ED`).
  - Color transition: `transition: color 0.32s cubic-bezier(0.4, 0, 0.6, 1)`.
- **Link Budget & Desktop Flyout:** `[Design-System Pattern]`
  - Minimalist single-row structure: Apple mark (leading) + top-level categories + Search icon + Bag icon (trailing). Never wraps to two lines; no multi-tier dropdowns with hover tunnels—instead uses a full-width downward curtain flyout (`--r-globalnav-flyout-close-delay: 0.12s`, `--r-globalnav-flyout-spacing: 88px`) with background scrim blur.
- **Mobile Drawer Behavior (`<= 833px`):** `[Verified Live Apple.com Spec]`
  - Collapses to a `48px` bar showing only the leading brand mark + trailing Search, Bag, and animated 2-line hamburger toggle.
  - Opening expands `.globalnav-content` to `height: calc(100dvh - var(--globalnav-preceding-element-height, 0px))` over solid `#fafafc` (light) or `#161617` (dark).
  - Mobile drawer links jump to large display scale: `28px`, `line-height: 1.142857` (`32px`), `font-weight: 600`, `letter-spacing: 0.007em`, `SF Pro Display`, with `48px` leading inset and `80ms` staggered opacity reveal (`0.24s cubic-bezier(0.4, 0, 0.6, 1)`).

### 2.2 Local Sticky Product Ribbon (`#ac-localnav`) `[Verified Live Apple.com Spec]`
Extracted from `/ac/localnav/9/styles/ac-localnav.built.css`:

- **Height:**
  - Desktop (`> 734px`): `--r-localnav-height: 52px` (scaled by `var(--r-localnav-text-zoom-factor)`; stacked two-line variant: `63px` / `66px`).
  - Mobile (`<= 734px`): `--r-localnav-height: 48px`.
- **Container:**
  - `.ac-ln-content`: `max-width: 980px; margin: 0 auto;`
  - Horizontal padding: `22px` desktop (`--r-localnav-content-padding: 22px`), `16px` mobile (`<= 734px`), respecting `env(safe-area-inset-*)`.
- **Layout Anatomy:**
  - **Leading (Left):** Product title (`.ac-ln-title`): `21px` desktop (`line-height: 1.142857` / `24px`, `font-weight: 600`, `letter-spacing: 0.011em`, `SF Pro Display`), dropping to `19px` on mobile (`line-height: 1.263158` / `24px`, `letter-spacing: 0.012em`). Color: `rgb(0, 0, 0)` at `0.88` opacity (light) or `rgb(255, 255, 255)` at `0.92` opacity (dark).
  - **Trailing (Right):** Horizontal list of 2–5 short anchor links (e.g., *Overview*, *Tech Specs*, *Compare*) at `12px` `SF Pro Text` + a single compact primary pill CTA (`.ac-ln-button` using compact button tokens: `padding: 4px 11px`, `font-size: 12px`, `border-radius: 980px`, `#0071e3` blue pill).
- **Sticky Behavior & Hairline Bottom Border on Scroll:**
  - At scroll `y = 0`, sits directly beneath `#globalnav`; as the user scrolls past `#globalnav`, `#ac-localnav` acquires `.ac-ln-sticking` and pins to `top: 0`.
  - Stuck surface switches smoothly (`0.24s cubic-bezier(0.28, 0.11, 0.32, 1)`) to `backdrop-filter: saturate(180%) blur(20px)` with `rgba(250, 250, 252, 0.8)` (or `0.92` high-opacity) in light mode and `rgba(22, 22, 23, 0.88)` in dark mode.
  - `.ac-ln-background::after` renders a `1px` hairline divider: constrained to the `980px` content column at rest, expanding to `width: 100%; inset-inline-start: 0` when `.ac-ln-sticking` is active.
- **Mobile Collapse (`<= 734px`):** Secondary anchor links tuck into a chevron-triggered accordion tray below the `48px` bar, while the product title and the compact primary CTA pill remain **always visible** in the sticky bar.

### 2.3 Multi-Column Structured Footer (`#ac-globalfooter`) `[Verified Live Apple.com Spec]`
Extracted from `/ac/globalfooter/8/en_US/styles/ac-globalfooter.built.css`:

- **Container & Surface:**
  - Background: `--footer-background: rgb(245, 245, 247)` (`#f5f5f7`) on light pages; `#1d1d1f` / `#161617` on dark pages.
  - `.ac-gf-content`: `max-width: 980px; margin: 0 auto; padding: 0 22px` (`16px` mobile).
- **Four-Zone Vertical Stack:**
  1. **Legal Footnotes / Disclaimers (`.ac-gf-sosumi`):** `12px`, `line-height: 1.33337` (`16px`), `font-weight: 400`, `letter-spacing: -0.01em`, `SF Pro Text`. Ordered numbered list (`<ol>`) matching superscript references in marketing claims; underlined links; `padding: 17px 0 11px`; bottom `1px solid var(--footer-section-border-color)`.
  2. **Breadcrumbs (`.ac-gf-breadcrumbs`):** Leading `14px × 18px` Apple mask icon + chevron-delimited trail (`Home > iPhone > iPhone 18 Pro`), `rgba(0, 0, 0, 0.72)` light / `rgba(255, 255, 255, 0.8)` dark, darkening to `0.88` / `0.92` on hover.
  3. **5-Column Directory Grid (`.ac-gf-directory`):** Desktop distributes up to 5 balanced columns (`display: flex`; each column may stack 2–3 sub-sections vertically). Section titles at `12px` Semibold (`rgba(0, 0, 0, 0.88)` light / `rgba(255, 255, 255, 0.92)` dark); links at `12px` Regular (`rgba(0, 0, 0, 0.72)` light / `rgba(255, 255, 255, 0.8)` dark) with `0.8em` item spacing.
     - **Mobile Collapse (`@media (max-width: 833px)`):** Each directory section header converts into a full-width interactive `<button>` accordion (`flex-basis: auto`) separated by `1px` hairlines with an animated `+` / `×` chevron indicator, dramatically reducing footer scroll length on phones.
  4. **Mini-Shop & Legal Bar (`.ac-gf-footer`):** "More ways to shop" line with hairline separator (`margin-bottom: 16px; padding-bottom: 19px`), followed by Copyright, horizontal legal links (`Privacy Policy | Terms of Use | Sales and Refunds | Legal | Site Map`), and Country/Region selector.

---

## 3. Web Typography System

### 3.1 Exact Font Stack & Optical Cutoff `[Verified Live Apple.com Spec]`
Apple's live SiteKit CSS explicitly separates **Display** and **Text** font stacks rather than relying solely on a single generic `-apple-system` declaration:

```css
/* Display Stack — used in SiteKit for >= 19px (all headlines, eyebrows, intros, callouts) */
font-family: "SF Pro Display", "SF Pro Icons", "Helvetica Neue", "Helvetica", "Arial", sans-serif;

/* Text Stack — used in SiteKit for <= 17px (body, subbody, buttons, captions, nav, footer) */
font-family: "SF Pro Text", "SF Pro Icons", "Helvetica Neue", "Helvetica", "Arial", sans-serif;
```

> **Cross-Platform / Non-Apple Site Adaptation `[Design-System Pattern]`:** Because Apple self-hosts licensed `SF Pro` webfont slices on `apple.com/wss/fonts`, third-party sites replicating this system cannot legally self-host SF Pro and should prepend system keywords so Apple devices render SF Pro natively while non-Apple platforms fall back cleanly:
> ```css
> --font-display: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Inter", "Helvetica Neue", Arial, sans-serif;
> --font-text: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Inter", "Helvetica Neue", Arial, sans-serif;
> ```
> Always pair with `-webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; font-synthesis: none;` on dark/high-contrast surfaces.

### 3.2 Critical Optical Tracking Discovery (`SF Pro Display` vs. `SF Pro Text`) `[Verified Live Apple.com Spec]`
A widely repeated misconception is that *all* Apple headings simply use negative letter-spacing. Live SiteKit CSS reveals Apple's actual **optical tracking curve** (compensated for the different intrinsic sidebearings of SF Pro Display vs. SF Pro Text):
- **`SF Pro Text` (`12px–17px`):** Has wider native glyph spacing for small-screen legibility, so SiteKit applies **negative tracking** (`-0.01em` at `12px`, `-0.016em` at `14px`, `-0.022em` at `17px`).
- **`SF Pro Display` (`19px–96px`):** Has tighter native sidebearings, so SiteKit applies **slightly positive tracking** at small display sizes (`+0.012em` at `19px`, `+0.011em` at `21px`, `+0.009em` at `24px`, `+0.007em` at `28px`, `+0.004em` at `32px`), hits **neutral `0em` at `40px`**, and goes **progressively negative** at hero sizes (`-0.003em` at `48px`, `-0.005em` at `56px`, `-0.009em` at `64px`, `-0.015em` at `80px` and `96px`).
- **Rule for Third-Party Neo-Grotesque Fonts (e.g., Inter / Helvetica Neue):** If using a single non-optical font family (without separate Display/Text masters), keep `14px–17px` body near `-0.01em` to `0em`, and progressively tighten display headings (`>= 32px`) from `-0.015em` down to `-0.03em` at `64px–96px`.

### 3.3 Complete Responsive Type Scale (Desktop / Tablet / Mobile) `[Verified Live Apple.com Spec]`
All values below are extracted verbatim from Apple's live `global.dist.css` and `iphone-18-pro/overview.built.css`. Breakpoints: **Desktop (`> 1068px`)**, **Medium / Tablet (`<= 1068px`)**, **Small / Mobile (`<= 734px`)**.

| Role / SiteKit Class | Font Family | Weight | Desktop (`> 1068px`) Size / LH / Tracking | Tablet (`<= 1068px`) Size / LH / Tracking | Mobile (`<= 734px`) Size / LH / Tracking |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Standalone Super Hero** `.typography-headline-standalone` | SF Pro Display | `600` | `96px` / `1.0417` (`100px`) / `-0.015em` | `80px` / `1.05` (`84px`) / `-0.015em` | `48px` / `1.0835` (`52px`) / `-0.003em` |
| **Super Hero** `.typography-headline-super` | SF Pro Display | `600` | `80px` / `1.05` (`84px`) / `-0.015em` | `64px` / `1.0625` (`68px`) / `-0.009em` | `48px` / `1.0835` (`52px`) / `-0.003em` |
| **Hero / Elevated Headline** `.typography-headline-elevated` | SF Pro Display | `600` | `64px` / `1.0625` (`68px`) / `-0.009em` | `48px` / `1.0835` (`52px`) / `-0.003em` | `40px` / `1.10` (`44px`) / `0em` |
| **Media Hero** `.typography-media-hero-headline-reduced` | SF Pro Display | `600` | `56px` / `1.0714` (`60px`) / `-0.005em` | `48px` / `1.0835` (`52px`) / `-0.003em` | `28px` / `1.1429` (`32px`) / `+0.007em` |
| **Section Headline (H1)** `.typography-headline` | SF Pro Display | `600` | `48px` / `1.0835` (`52px`) / `-0.003em` | `40px` / `1.10` (`44px`) / `0em` | `32px` / `1.125` (`36px`) / `+0.004em` |
| **Subsection Headline (H2)** `.typography-section-headline` | SF Pro Display | `600` | `40px` / `1.10` (`44px`) / `0em` | `32px` / `1.125` (`36px`) / `+0.004em` | `28px` / `1.1429` (`32px`) / `+0.007em` |
| **Super Eyebrow** `.typography-eyebrow-super` | SF Pro Display | `600` | `32px` / `1.125` (`36px`) / `+0.004em` | `28px` / `1.1429` (`32px`) / `+0.007em` | `24px` / `1.1667` (`28px`) / `+0.009em` |
| **Hero Eyebrow / Tile Title** `.typography-eyebrow-elevated` / `.typography-product-tile-headline` | SF Pro Display | `600` | `28px` / `1.1429` (`32px`) / `+0.007em` | `24px` / `1.1667` (`28px`) / `+0.009em` | `21px` / `1.1905` (`25px`) / `+0.011em` |
| **Section Eyebrow** `.typography-eyebrow` | SF Pro Display | `600` | `24px` / `1.1667` (`28px`) / `+0.009em` | `21px` / `1.1905` (`25px`) / `+0.011em` | `21px` / `1.1905` (`25px`) / `+0.011em` |
| **Reduced Eyebrow** `.typography-eyebrow-reduced` | SF Pro Display | `600` | `21px` / `1.1905` (`25px`) / `+0.011em` | `21px` / `1.1905` (`25px`) / `+0.011em` | `19px` / `1.2105` (`23px`) / `+0.012em` |
| **Elevated Body Intro** `.typography-intro-elevated` | SF Pro Display | `400` | `24px` / `1.3334` (`32px`) / `+0.009em` | `21px` / `1.3810` (`29px`) / `+0.011em` | `21px` / `1.3810` (`29px`) / `+0.011em` |
| **Body Intro / Lead** `.typography-intro` | SF Pro Display | `400` (`600` in `.typography-ps-intro`) | `21px` / `1.3810` (`29px`) / `+0.011em` | `21px` / `1.3810` (`29px`) / `+0.011em` | `19px` / `1.4211` (`27px`) / `+0.012em` |
| **Standard Body** `.typography-body` | SF Pro Text | `400` (`600` emphasis) | `17px` / `1.4706` (`25px`) / `-0.022em` | `17px` / `1.4706` (`25px`) / `-0.022em` | `17px` / `1.4706` (`25px`) / `-0.022em` |
| **Tight Body / Card Subhead** `.typography-body-tight` | SF Pro Text | `400` / `600` | `17px` / `1.2354` (`21px`) / `-0.022em` | `17px` / `1.2354` (`21px`) / `-0.022em` | `17px` / `1.2354` (`21px`) / `-0.022em` |
| **Reduced Body / Subbody** `.typography-body-reduced` | SF Pro Text | `400` | `14px` / `1.4286` (`20px`) / `-0.016em` | `14px` / `1.4286` (`20px`) / `-0.016em` | `14px` / `1.4286` (`20px`) / `-0.016em` |
| **Caption / Footnote / Sosumi** `.typography-caption` | SF Pro Text | `400` | `12px` / `1.3334` (`16px`) / `-0.01em` | `12px` / `1.3334` (`16px`) / `-0.01em` | `12px` / `1.3334` (`16px`) / `-0.01em` |

### 3.4 Font Weight & Inline Hierarchy Rules `[Verified Live Apple.com Spec]` + `[Design-System Pattern]`
- **Weight Discipline:** Headings almost exclusively use **`600` (Semibold)** — NOT `300` Light and rarely `800`/`900` Heavy (`700` Bold is occasionally used on key numeric specs or product wordmarks). Body copy uses **`400` (Regular)**, with **`600` (Semibold)** applied to inline lead-in phrases inside paragraphs.
- **Lead-In High-Contrast Trick (Signature Apple Copy Pattern):** In product-story paragraphs (`.typography-ps-intro`, `21px` Semibold), the entire paragraph is muted gray (`#6E6E73` light / `#86868B` dark) while **only the key benefit phrase is `<strong>` in primary ink (`#1D1D1F` light / `#F5F5F7` dark)**. This lets scanners read only the bolded highlights while still preserving seamless narrative prose.
- **Footnote Superscripts:** `--sk-footnote-font-size: 0.6em; --sk-footnote-offset-top: -0.5em;`.

---

## 4. Color Palette & Surface Rhythm

All hex/RGB tokens below are **`[Verified Live Apple.com Spec]`** extracted from SiteKit `--sk-*` and `developer.apple.com/assets/styles/dark-mode.css`.

### 4.1 Light Surface Tokens (`.theme-light` / Default)

| Semantic Role | SiteKit Token | Exact Value | Usage |
| :--- | :--- | :--- | :--- |
| **Primary Canvas** | `--sk-body-background-color` | `#FFFFFF` (`rgb(255, 255, 255)`) | Default page canvas, white cards on gray bands |
| **Elevated / Chrome Surface** | `--sk-fill-secondary` | `#FAFAFC` (`rgb(250, 250, 252)`) | Translucent global/local nav (`rgba(250, 250, 252, 0.8)` / `0.92`) |
| **Alternate Section / Bento Tile** | `--sk-fill-gray` / `--sk-fill-tertiary` | `#F5F5F7` (`rgb(245, 245, 247)`) | Alternate bands (`.background-alt`), bento tiles on white, global footer |
| **Subtle Control Platter** | `--sk-fill-gray-quaternary` | `#E8E8ED` (`rgb(232, 232, 237)`) | Segmented `tabnav` platter, soft neutral pill chips |
| **Hairline Border / Divider** | `--sk-fill-gray-tertiary` | `#D2D2D7` (`rgb(210, 210, 215)`) or `rgba(0, 0, 0, 0.16)` | Section dividers, table rules, card hairlines |
| **Primary Ink (Headlines & Body)** | `--sk-body-text-color` / `--sk-headline-text-color` | `#1D1D1F` (`rgb(29, 29, 31)`) | Never pure `#000000` for body text; softer editorial contrast (~17.1:1 on `#FFF`) |
| **Secondary Ink (Subheads / Muted)** | `--sk-fill-gray-secondary` | `#6E6E73` (`rgb(110, 110, 115)`) | Captions, secondary descriptions, eyebrow subtext (~5.0:1 on `#FFF` — WCAG AA safe!) |
| **Tertiary / Caption Ink** | `--glyph-gray-secondary` | `#86868B` (`rgb(134, 134, 139)`) | Large display muted text (`>= 21px` bold) and metadata (note: `#86868B` is ~3.6:1 on white, so use `#6E6E73` for small `12px–17px` body!) |
| **Inline Link Blue** | `--sk-body-link-color` | `#0066CC` (`rgb(0, 102, 204)`) | Text links with trailing chevron (`>`), outline button text/border (~5.5:1 on `#FFF`, ~5.0:1 on `#F5F5F7`) |
| **Primary Pill CTA Fill** | `--sk-button-background` / `--sk-fill-blue` | `#0071E3` (`rgb(0, 113, 227)`) | Primary action pill buttons (`Buy`, `Learn more`) with `#FFFFFF` text (~4.7:1) |
| **Primary Pill CTA Hover / Active** | `--sk-button-background-hover` / `-active` | `#0076DF` (or `#0077ED` in older revisions) / `#006EDB` | Subtle luminance lift on hover, slight deepen on press |
| **Focus Ring** | `--sk-focus-color` | `#0071E3` (`2px solid`, `offset: 1px` / `3px`) | Keyboard `:focus-visible` indicator |

### 4.2 Dark Surface Tokens (`.theme-dark`)

| Semantic Role | SiteKit / Dark Token | Exact Value | Usage |
| :--- | :--- | :--- | :--- |
| **Primary Dark Canvas** | `--sk-body-background-color` / `--dark` | `#000000` (`rgb(0, 0, 0)`) | True OLED black for flagship hero sections and cinema media |
| **Dark Alternate Section** | `--sk-fill-secondary` / `--fill-secondary` | `#161617` (`rgb(22, 22, 23)`) | Alternating dark sections (`.theme-dark.background-alt`), sticky dark nav (`rgba(22, 22, 23, 0.88)`) |
| **Elevated Dark Bento Tile** | `--sk-fill-gray` / `--fill-tertiary` | `#1D1D1F` (`rgb(29, 29, 31)`) | Feature cards, bento tiles on `#000000` canvas |
| **Dark Control Platter** | `--sk-fill-gray-quaternary` | `#333336` (`rgb(51, 51, 54)`) | Dark `tabnav` pill tray, neutral dark badge scrim |
| **Dark Hairline Divider** | `--sk-fill-gray-tertiary` | `#424245` (`rgb(66, 66, 69)`) or `rgba(255, 255, 255, 0.24)` | Subtle dark dividers, table borders |
| **Dark Primary Ink** | `--sk-body-text-color` / `--glyph-gray` | `#F5F5F7` (`rgb(245, 245, 247)`) | High-legibility off-white (avoids pure-white halation on `#000`) |
| **Dark Secondary Ink** | `--glyph-gray-secondary-alt` | `#A1A1A6` (`rgb(161, 161, 166)`) | Muted body copy on dark (~8.1:1 on `#000`, ~6.9:1 on `#161617`) |
| **Dark Muted / Label Ink** | `--glyph-gray-secondary` | `#86868B` (`rgb(134, 134, 139)`) | Subtitles, non-emphasized lead-in prose (~5.8:1 on `#000`, ~4.9:1 on `#161617`) |
| **Dark Inline Link Blue** | `--sk-body-link-color` / `--glyph-blue` | `#2997FF` (`rgb(41, 151, 255)`) | Inline links and outline pill buttons on dark surfaces (~6.8:1 on `#000`) |
| **Dark Primary Pill CTA** | `--sk-button-background` | `#0071E3` (blue) or `#F5F5F7` w/ `#000` text (`.button-neutral`) | High-emphasis CTA remains `#0071E3` blue; neutral dark CTA flips to `#F5F5F7` fill |
| **Semantic Status Accents** | `--fill-orange` / `--fill-green` / `--fill-red` | `#F56300` (New badge / eyebrow) / `#03A10E` (Eco) / `#FF3037` (Dark error) | Used strictly for badges ("New"), environmental metrics, or validation |

### 4.3 Gradient Headlines & Specular Highlights Discipline `[Design-System Pattern]`
- **Sparing Hero-Only Usage:** Gradient-clipped text (`background: linear-gradient(...); -webkit-background-clip: text; -webkit-text-fill-color: transparent;`) is reserved exclusively for **1–3 word hero callouts or silicon/AI feature highlights** (e.g., Apple Intelligence, M-series chip titles, Titanium finish callouts) on dark `#000000` or `#161617` sections.
- **Never on Body Text or Links:** Never apply gradients to paragraphs, captions, navigation, or primary CTA buttons.
- **Tonal Palette:** Use smooth 2–3 stop luminous gradients anchored to the hardware finish or brand feature (e.g., metallic warm titanium, soft cyan-to-violet for AI) with high peak luminance so WCAG contrast against `#000000` stays `>= 4.5:1` across every letter.

---

## 5. Grid, Spacing, Breakpoints & Section Cadence

### 5.1 Responsive Breakpoints `[Verified Live Apple.com Spec]`
Apple's SiteKit uses **four canonical viewport tiers** (plus `833px` specifically for global navigation and footer accordion collapse):

| Tier Name | CSS Media Query | Typical Devices | Editorial Container Width |
| :--- | :--- | :--- | :--- |
| **XLarge (Wide Desktop)** | `@media (min-width: 1441px)` | 24"–27"+ displays, ultrawide | `980px` text / `1260px`–`1680px` wide bento/media |
| **Large (Standard Desktop)** | `@media (min-width: 1069px) and (max-width: 1440px)` | MacBook Air/Pro, 1280–1440px laptops | `980px` editorial / `1068px`–`1260px` wide / `87.5vw` fluid |
| **Medium (Tablet)** | `@media (min-width: 735px) and (max-width: 1068px)` | iPad Portrait/Landscape, small laptops | `692px` editorial / `87.5vw` fluid (`~692px–934px`) |
| **Small (Mobile)** | `@media (max-width: 734px)` | iPhone (`320px–430px` up to `734px`) | `87.5vw` (or `100%` with `16px–22px` horizontal padding; min `320px`) |
| **Chrome Collapse** | `@media (max-width: 833px)` | GlobalNav hamburger + Footer accordions | `100%` with `16px–22px` safe-area-aware padding |

### 5.2 Container Widths & 12-Column Grid `[Verified Live Apple.com Spec]`
- **Base CSS Grid:** `--sk-cssgrid-columns: 12` with inner column and row gutters defaulting to `24px` (`--sk-cssgrid-column-gutter-inner-large: 24px`, `--sk-cssgrid-row-gutter-inner-large: 24px`), tightening to `16px–20px` on small viewports.
- **Canonical Container Widths:**
  - **`980px`** — Classic editorial content column, localnav, globalfooter, and centered reading prose (optimal `~55–68ch` measure when inset to 8–10 of 12 columns).
  - **`1024px`** — Global navigation bar content max-width (`.globalnav-content`).
  - **`1068px` / `1260px`** (`--p-width: 1068px` / `1260px` or `87.5vw` capped at `1260px–1680px`) — Modern wide product sections, Bento Grids, and full-width highlight galleries.
  - **`100%` (Full-Bleed Viewport)** — Hero photography/video, edge-to-edge scrolling galleries (which start aligned to the left `87.5vw` / `1260px` grid edge and bleed off the right viewport edge).

### 5.3 Vertical Spacing Rhythm & Typography Margins `[Verified Live Apple.com Spec]` + `[Design-System Pattern]`
Apple's SiteKit codifies typographic vertical spacing via `em`-relative custom properties so spacing scales proportionally with font size:

```css
/* Verified Live SiteKit Typographic Spacing Tokens */
:root {
  --sk-default-stacked-margin: 0.4em;
  --sk-headline-plus-headline-margin: 0.4em;      /* Eyebrow -> Headline */
  --sk-headline-plus-first-element-margin: 0.8em; /* Headline -> Intro/Body (1.0em–1.6em for elevated intro) */
  --sk-paragraph-plus-element-margin: 0.8em;      /* Paragraph -> Paragraph / CTA */
  --sk-paragraph-plus-headline-margin: 1.6em;     /* Paragraph -> Next sub-headline */
}
```

- **Section-to-Section Cadence `[Design-System Pattern]`:**
  - **Desktop (`> 1068px`):** `120px`–`180px` vertical padding per major story section (`padding-block: 140px` typical; `80px–100px` for compact utility bands).
  - **Tablet (`<= 1068px`):** `96px`–`120px` vertical section padding.
  - **Mobile (`<= 734px`):** `64px`–`88px` vertical section padding.
  - **Header-to-Content Gap:** `48px`–`72px` between a section's centered/left-aligned headline block and the Bento Grid or media showcase below it.
- **Concentric Corner Radii `[Verified Live Apple.com Spec]`:**
  Frequency analysis of Apple's live `iphone-18-pro/overview.built.css` confirms a strict radius hierarchy:
  - **Large Bento Cards / Media Stage Tiles:** `28px` (desktop) → `22px` (mobile/compact tiles).
  - **Medium Cards / Block Super Buttons / Modals:** `18px` (medium cards) / `12px` (`.button-super.button-block`, embedded widgets, inline video thumbs).
  - **Small Controls / Compact Block Inputs:** `10px` (`.button-elevated.button-block`), `8px` (`.button-block`), `6px` / `5px` (small chips/compact blocks).
  - **Full Pills & Circular Controls:** `980px` / `999px` (pill CTAs, `tabnav` platters, carousel pill bars), `50%` (circular `+` expand buttons, `36px` paddlenav arrows, play/pause buttons).
  - **Concentricity Rule:** When a pill or inner element sits inside a `28px` card with `p` padding, ensure `R_inner = max(8px, R_outer - p)` (e.g., `tabnav` outer height `44px` full pill containing `36px` active indicator pill with `4px` platter padding).

### 5.4 Bento Grid & Feature Tile Anatomy `[Verified Live Apple.com Spec]` + `[Design-System Pattern]`
Apple popularized the modern web **Bento Grid** (macOS/iPhone/M-series feature summaries and horizontal highlight galleries):
- **Grid Structure:** 12-column CSS Grid with `20px–24px` gutters (`gap: 20px` or `24px`), mixing asymmetric spans:
  - Full-width feature banner (`grid-column: span 12`)
  - 2-column split (`span 6` + `span 6`) or asymmetric (`span 7` + `span 5` / `span 8` + `span 4`)
  - 3-column row (`span 4` × 3) collapsing to 2 columns on tablet (`<= 1068px`) and 1 column (or horizontal snap-scroll carousel!) on mobile (`<= 734px`).
- **Tile Surface & Padding:**
  - Light mode: `#F5F5F7` tile on `#FFFFFF` section, OR `#FFFFFF` tile on `#F5F5F7` (`.background-alt`) section — **zero heavy drop shadow**; separation comes from surface contrast alone.
  - Dark mode: `#1D1D1F` or `#161617` tile on `#000000` section (or subtle `1px solid rgba(255,255,255,0.08)` rim when needed).
  - Internal padding: `32px`–`40px` desktop, `24px` mobile, with `border-radius: 28px` (`22px` mobile) and `overflow: hidden`.
- **Media Bleed & Caption Placement:**
  - Product photography or looping video either **bleeds full-frame behind the card** (with subtle top/bottom dark gradient scrim `linear-gradient(to bottom, rgba(0,0,0,0.45), transparent 40%)` so overlaid white text remains legible) OR sits cleanly flush against the bottom/side edge while copy anchors top-left.
  - Card copy stays ruthlessly short: Eyebrow (`14px–17px` Semibold) + Headline (`24px–32px` Semibold, max 2–3 lines).
- **Modal `+` Expand Button (Progressive Disclosure):**
  - Complex feature details never bloat the Bento tile. Instead, Apple places a circular **`36px × 36px`** (or `40px`) button pinned to the bottom-right corner (`inset-block-end: 20px; inset-inline-end: 20px`) containing a crisp `+` icon (`#1D1D1F` dark-gray circle with white `+` on light cards, or `#333336` / `rgba(255,255,255,0.18)` frosted circle on dark/media cards).
  - Clicking opens a centered **Modal Feature Drawer** (`role="dialog"`, `border-radius: 28px`, `max-width: 1068px` or `816px`, backdrop blur scrim, top-right circular `×` close button, `Escape` key + focus trap) containing deep technical storytelling without cluttering the main scroll narrative.

---

## 6. Interactive Elements on Landing Pages

### 6.1 CTA Hierarchy: Pill Buttons vs. Inline Chevron Links `[Verified Live Apple.com Spec]`
Apple's SiteKit defines an exact, disciplined 3-tier CTA hierarchy (extracted verbatim from `global.dist.css`):

| CTA Tier | SiteKit Class | Exact Specs (Padding, Radius, Type) | Colors (Light / Dark) | When to Use |
| :--- | :--- | :--- | :--- | :--- |
| **1. Primary Filled Pill** | `.button` (default) / `.button-elevated` / `.button-super` / `.button-compact` | **Compact (localnav):** `4px 11px`, `12px` SF Pro Text<br>**Standard (`.button`):** `9px 16px`, `14px` SF Pro Text, `min-width: 60px`<br>**Elevated (Hero/Section):** `12px 22px`, `17px` SF Pro Text, `min-width: 70px`<br>**Super:** `18px 31px`, `17px` SF Pro Text, `min-width: 90px`<br>**Radius:** `border-radius: 980px`, `border: 1px solid transparent` | **Primary Blue:** `#0071E3` bg, `#FFFFFF` text; hover `#0076DF`; active `#006EDB`<br>**Neutral (`.button-neutral`):** Light `#1D1D1F` bg / `#FFF` text; Dark `#F5F5F7` bg / `#000` text | Primary conversion or main section action (`Learn more`, `Buy`, `Pre-order`) |
| **2. Secondary Outline Pill** | `.button-secondary` | Identical padding/font scale to `.button` / `.button-elevated`; `border: 1px solid` | **Light:** transparent bg, `#0066CC` text & border; hover fills `#0076DF` w/ `#FFFFFF` text<br>**Dark:** transparent bg, `#2997FF` text & border; hover fills `#0076DF` w/ `#FFFFFF` text | Paired immediately beside a Primary Pill (`Learn more` filled + `Buy` outline) |
| **3. Inline Text Link + Chevron** | `.more` / `.icon-after.icon-chevronright` | `17px` or `21px` inline text, `font-weight: 400`, trailing chevron glyph `>` (`padding-inline-start: 0.24em; top: -0.08em`), underline **only on hover** (not under the chevron icon) | **Light:** `#0066CC`<br>**Dark:** `#2997FF` | Editorial links, secondary paths (`Watch the film`, `Compare all models`), text-block exits |

- **Disabled State:** `--sk-link-disabled-opacity: 0.42` (`pointer-events: none`).
- **Button Spacing:** Pair at most **2 CTAs** side-by-side separated by `14px–18px` (`--sk-button-margin-horizontal: 14px` standard, `18px` elevated). Never place 3+ pills in a row.

### 6.2 Carousels, Dotnav, Paddlenav & Mandatory Play/Pause Controls `[Verified Live Apple.com Spec]`
Extracted from Apple's flagship product CSS (`.dotnav`, `.paddlenav`, `.play-pause-button`):
- **Floating Frosted Control Capsule (Highlights Gallery):**
  - Centered beneath or anchored sticky at the bottom of a highlight carousel: a pill-shaped frosted glass tray (`backdrop-filter: saturate(180%) blur(20px)`, `border-radius: 999px`) holding **Dotnav indicators** paired beside a separate circular **Play / Pause / Replay button**.
  - **Timed Dot Indicators (`.dotnav`):** Inactive dots are compact circles (`8px`, `rgba(255,255,255,0.36)` on dark / `rgba(0,0,0,0.36)` on light); the **active dot morphs horizontally into a progress pill track** (`~48px` wide) whose fill animates smoothly over the slide's duration (`--sk-dotnav-timed-track-color: rgba(255,255,255,0.8)`).
  - **Mandatory Play/Pause Control (`.play-pause-button`):** WCAG 2.2.2 requirement! Every auto-advancing carousel or looping ambient hero video provides an explicit, keyboard-focusable circular Play/Pause toggle (`36px–44px` hit target) with dynamic `aria-label` ("Pause" / "Play" / "Replay").
- **Directional Paddles (`.paddlenav`):**
  - Circular `36px × 36px` (`--sk-paddlenav-diameter: 36px`) previous/next buttons (`rgba(210,210,215,0.64)` light / `rgba(51,51,54,0.8)` dark) with `rgba(0,0,0,0.56)` arrow icon (`0.64` on hover), placed below-right of horizontal card galleries (not obscuring card photography on mobile). Disabled state fades cleanly without shifting layout.

### 6.3 Tabbed Feature Switchers (`.tabnav`), Comparison Grids & Modals `[Verified Live Apple.com Spec]`
- **Segmented Pill Switcher (`.tabnav`, `role="tablist"` / `role="tab"`):**
  - Outer platter: `--tabnav-height: 44px; --tabnav-platter-padding: 4px; border-radius: 999px;`
  - Platter background: `rgb(232, 232, 237)` (`#E8E8ED`) light / `rgb(51, 51, 54)` (`#333336`) dark, optional `blur(20px)`.
  - Sliding active pill indicator: `--tabnav-inner-height: 36px;`, background `#1D1D1F` w/ `#FFFFFF` text (light) or `#F5F5F7` w/ `#000000` text (dark), translating smoothly via `transform` over `320ms` (`--tabnav-motion-indicator-transform-duration: 320ms`).
  - Tab labels: `14px` `SF Pro Text`, `line-height: 18px`, `padding-inline: 16px`, horizontal scroll fade mask (`22px` gradient) if tabs overflow on narrow mobile screens.
- **Comparison Tables / Lineup Grids `[Design-System Pattern]`:**
  - Clean vertical columns (2–4 models on desktop, 2 side-by-side swipeable or `<select>`-driven columns on mobile), product image + color swatch dots (`12px` circles with `1px` inset shadow for light finishes) + "New" orange eyebrow (`#F56300`) + title + 1-line price + Primary Pill CTA + chevron link.
  - Below a single `1px solid #D2D2D7` hairline, stacked spec rows with **icon + large concise metric** (`48MP`, `Up to 29 hrs`) + 1–2 line muted caption (`#6E6E73`). Never dense spreadsheet borders or zebra-striping.
- **Ambient Auto-Play Video:**
  - Always `muted`, `playsinline`, poster-framed, lazy-loaded via `IntersectionObserver`, and paired with a visible circular **Play/Pause button** in the corner (paused automatically when `prefers-reduced-motion: reduce` is active).

---

## 7. Motion, Scroll Choreography & Accessibility on the Web

### 7.1 Motion Curves & Timing Tokens `[Verified Live Apple.com Spec]`
Extracted directly from Apple's live `globalheader.css`, `ac-localnav.built.css`, and `iphone-18-pro/overview.built.css`:

| Curve / Duration | Exact CSS Value | Where Apple Uses It |
| :--- | :--- | :--- |
| **Signature Apple Ease (Deceleration)** | `cubic-bezier(0.28, 0.11, 0.32, 1)` (`240ms`–`400ms`) | Localnav sticky backdrop & color transitions, modal reveals, smooth editorial entrances |
| **Chrome & UI Standard Ease** | `cubic-bezier(0.4, 0, 0.6, 1)` (`240ms`–`320ms`) | Globalnav link hover color (`320ms`), flyout open/close (`240ms` + `80ms` delay) |
| **Soft Viewport Entrance Ease-Out** | `cubic-bezier(0, 0, 0.5, 1)` (`600ms`–`800ms`) | Scroll-triggered headline & card fade-up reveals (`translateY(24px–40px) -> 0`, `opacity: 0 -> 1`) |
| **Smooth Symmetric Ease-In-Out** | `cubic-bezier(0.45, 0, 0.55, 1)` | Carousel slide shifts, progress indicators |
| **Micro-Spring Pop (Icons/Badges)** | `cubic-bezier(0.33, 1, 0.68, 1)` / subtle overshoot `cubic-bezier(0.34, 1.56, 0.64, 1)` | Subtle scale response on interactive `+` modal triggers or play/pause buttons |

### 7.2 Scroll Choreography Architecture `[Design-System Pattern]`
- **Viewport Reveals:** Elements enter **once** as they cross ~15–20% into the viewport (`IntersectionObserver`), rising gently (`20px–40px`) while fading from `0` to `1` opacity. Cards in a Bento row stagger by `60ms–100ms` — never sluggish (`> 250ms` stagger feels broken).
- **Sticky Scroll Scenes (Scrollytelling):** A tall outer track (`height: 200vh–350vh`) holds a `position: sticky; top: 0; height: 100vh;` stage. Scroll progress (`0..1`) scrubs hardware frame sequences (`<canvas>` image sequence or keyframe-interpolated video), scales a hero display from full-bleed into a device frame, or crossfades 2–3 sequential feature callouts.
- **Performance Discipline:** Animate **only compositor-friendly properties** (`transform`, `opacity`, `clip-path`). Never animate `height`, `top`, `width`, or `box-shadow` on scroll. Limit active `backdrop-filter` layers to distinct chrome/control surfaces (WebKit guideline: excessive stacked blurs degrade scroll frame rates).

### 7.3 Accessibility Requirements (`prefers-reduced-motion`, Focus, Contrast, Landmarks) `[Verified Live Apple.com Spec]`
Apple treats accessibility as a first-class engineering contract across every marketing page:

1. **Strict `prefers-reduced-motion` Fallbacks (Verified in `overview.built.css` & `global.dist.css`):**
   - When `@media (prefers-reduced-motion: reduce)` matches:
     - **Disable** scroll-linked spatial transforms, parallax, hero scaling, and sticky multi-viewport scrubbing (collapse sticky tracks to static vertical flow `height: auto; position: relative;` showing key product frames immediately).
     - **Disable** auto-playing carousels and ambient looping videos (render crisp static poster frames with manual Play button still available).
     - Keep only instant or gentle non-spatial state feedback (e.g., color/opacity hover transitions).
2. **Additional Preference Media Queries (Verified Live on `apple.com`):**
   - `@media (prefers-contrast: more)`, `@media (prefers-reduced-transparency)`, and `@media (inverted-colors)` — Apple explicitly replaces translucent frosted surfaces (`backdrop-filter`) with opaque high-contrast fills (`#FAFAFC` / `#161617`) and sharpens borders when these preferences are enabled!
3. **Keyboard Focus Outlines (Verified Live SiteKit Tokens):**
   ```css
   :focus-visible {
     outline: 2px solid var(--sk-focus-color, #0071e3);
     outline-offset: var(--sk-focus-offset, 1px); /* 3px for pill/card containers */
   }
   ```
   - Uses `:focus-visible` (never suppressing keyboard focus with `outline: none` without a visible replacement) and maintains `>= 3:1` contrast against both light and dark surfaces (`#0071e3` or `#ffffff` inside dark platters).
4. **Semantic Landmarks & ARIA (Verified Live on `/iphone-18-pro/`):**
   - Strict single `<main role="main">`, `<nav role="navigation">` with distinct `aria-label` ("Global", "Local", "Breadcrumbs"), `<footer role="contentinfo">`, `<section>` landmarks, `role="tablist"` / `role="tab"` / `role="tabpanel"` for segmented switchers, `role="dialog"` with focus trap for `+` feature modals, `role="progressbar"` for timed carousels, and `.visuallyhidden` (`clip: rect(1px, 1px, 1px, 1px)`) labels for icon-only controls.
5. **WCAG Contrast Verification:**
   - Primary body `#1D1D1F` on `#FFFFFF` = **17.1:1** (AAA); on `#F5F5F7` = **15.7:1** (AAA).
   - Secondary body `#6E6E73` on `#FFFFFF` = **5.0:1** (AA); on `#F5F5F7` = **4.6:1** (AA).
   - Dark primary `#F5F5F7` on `#000000` = **19.3:1** (AAA); on `#161617` = **16.5:1** (AAA).
   - Dark link `#2997FF` on `#000000` = **6.8:1** (AA+); Light link `#0066CC` on `#F5F5F7` = **5.0:1** (AA).

---

## 8. Landing Page Anti-Patterns (What Apple.com NEVER Does)

| Anti-Pattern | Why It Breaks the Apple Web Aesthetic | The Apple.com Alternative |
| :--- | :--- | :--- |
| **Cluttered Hero Banners** | Stacking eyebrows, 4-line paragraphs, trust logos, email inputs, and 3 buttons over a busy photo destroys focal hierarchy. | Product name + 3–6 word punchline + 1–2 CTAs + unobstructed hero product visual. |
| **Multiple Competing CTAs** | Giving 3–4 colored buttons equal visual weight causes decision paralysis and visual noise. | Max 2 actions per block: 1 Primary Blue Pill (`#0071E3`) + 1 Secondary Outline Pill or Inline Chevron Link (`>`). |
| **Loud Drop Shadows & Heavy Borders** | Thick borders (`2px solid #ccc`) and muddy shadows (`0 20px 40px rgba(0,0,0,0.3)`) look dated and cheap. | Separate surfaces via **tonal contrast** (`#FFFFFF` vs. `#F5F5F7`, `#000000` vs. `#1D1D1F`) and `1px` hairlines (`#D2D2D7` / `#424245`). |
| **Thin / Ultra-Light Gray Body Text** | `font-weight: 300` at `#999` fails WCAG contrast and looks fragile on non-Retina screens. | Body is always `17px` `font-weight: 400` in `#1D1D1F` (or `#6E6E73` secondary); headings are `font-weight: 600`. |
| **Wall-of-Text Paragraphs** | 8-line paragraphs spanning `1200px` wide kill editorial pacing and scannability. | Restrict prose to `2–4` lines inside an `~55–65ch` measure (`<= 680px`), with Semibold lead-in phrases. |
| **Auto-Playing Carousels / Videos Without Pause** | Violates WCAG 2.2.2 and causes sensory fatigue / motion sickness. | Always include an explicit, keyboard-accessible Play/Pause button and halt auto-play under `prefers-reduced-motion: reduce`. |
| **Rainbow / Multi-Accent Palettes** | Using 5 different button colors across sections dilutes brand authority and competes with product imagery. | Strictly achromatic architecture + single interactive blue (`#0071E3` / `#0066CC` light; `#2997FF` dark); let photography supply color. |
| **Scroll-Jacking / Hijacked Wheel Physics** | Overriding native browser scroll inertia feels sluggish and hostile on trackpads and touchscreens. | Keep 100% native scrolling; drive visual progress passively from native `scrollY` / CSS scroll-driven timelines inside `position: sticky` stages. |
| **Dumping Specs Directly Into Bento Cards** | Crowding 150 words and tables inside a visual tile ruins Bento rhythm. | Keep Bento tiles to a visual + 1–2 line headline; move deep details into a `+` triggered Modal Feature Drawer. |

---

## 9. Copy-Paste Starter Token Sheet (`apple-web-tokens.css`)

Ready-to-use CSS custom properties synthesized directly from Apple's live SiteKit architecture (`[Verified Live Apple.com Spec]`):

```css
:root {
  /* Typography Stacks */
  --font-display: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Helvetica Neue", Helvetica, Arial, sans-serif;
  --font-text: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Helvetica Neue", Helvetica, Arial, sans-serif;

  /* Light Surfaces & Ink */
  --surface-primary: #ffffff;
  --surface-elevated: #fafafc;
  --surface-alt: #f5f5f7;
  --surface-platter: #e8e8ed;
  --border-hairline: #d2d2d7;
  --ink-primary: #1d1d1f;
  --ink-secondary: #6e6e73;
  --ink-tertiary: #86868b;

  /* Interactive Accents (Light) */
  --link-color: #0066cc;
  --btn-bg: #0071e3;
  --btn-bg-hover: #0076df;
  --btn-bg-active: #006edb;
  --btn-ink: #ffffff;
  --focus-ring: #0071e3;

  /* Chrome & Glass */
  --globalnav-h: 44px;
  --localnav-h: 52px;
  --glass-bg: rgba(250, 250, 252, 0.8);
  --glass-blur: saturate(180%) blur(20px);

  /* Layout & Radii */
  --container-editorial: 980px;
  --container-nav: 1024px;
  --container-wide: 1260px;
  --grid-gutter: 24px;
  --radius-bento: 28px;
  --radius-card-sm: 18px;
  --radius-control: 12px;
  --radius-pill: 980px;

  /* Motion */
  --ease-apple: cubic-bezier(0.28, 0.11, 0.32, 1);
  --ease-chrome: cubic-bezier(0.4, 0, 0.6, 1);
  --ease-reveal: cubic-bezier(0, 0, 0.5, 1);
}

.theme-dark {
  --surface-primary: #000000;
  --surface-elevated: #161617;
  --surface-alt: #161617;
  --surface-card: #1d1d1f;
  --surface-platter: #333336;
  --border-hairline: #424245;
  --ink-primary: #f5f5f7;
  --ink-secondary: #a1a1a6;
  --ink-tertiary: #86868b;
  --link-color: #2997ff;
  --glass-bg: rgba(22, 22, 23, 0.88);
}

@media (max-width: 833px) {
  :root { --globalnav-h: 48px; }
}

@media (max-width: 734px) {
  :root {
    --localnav-h: 48px;
    --radius-bento: 22px;
    --grid-gutter: 16px;
  }
}

@media (prefers-reduced-transparency: reduce), (prefers-contrast: more) {
  :root { --glass-bg: #fafafc; --glass-blur: none; }
  .theme-dark { --glass-bg: #161617; --glass-blur: none; }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```
