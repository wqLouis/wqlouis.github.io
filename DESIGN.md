---
version: alpha
name: Muji Personal Site
description: Personal portfolio and blog with a Muji-inspired aesthetic — warm minimalism, natural materials, purposeful emptiness.
colors:
  # Light mode — "Paper & Ink" (sumi-e / rice paper)
  primary: '#b23a2f' # cinnabar seal red (印章) accent
  secondary: '#d3cec3' # paper edge / dry brush borders
  tertiary: '#8a857b' # muted earth tone
  neutral: '#f7f5f1' # rice-paper ground (background)
  surface: '#efece6' # paper sheet (panels, cards, nav)
  on-surface: '#33312c' # sumi ink text
  error: '#b23a2f'
  # Dark mode — Catppuccin Mocha
  dark-primary: '#cba6f7' # mauve accent
  dark-secondary: '#45475a' # surface1 borders
  dark-neutral: '#1e1e2e' # base background
  dark-surface: '#181825' # mantle panels
  dark-on-surface: '#cdd6f4' # text
typography:
  h1:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  h2:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  h3:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  body:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: 350
    lineHeight: 1.7
    letterSpacing: 0.01em
  body-small:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 350
    lineHeight: 1.6
    letterSpacing: 0.01em
  label:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 0.05em
  code:
    fontFamily: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.6
rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 12px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 64px
  section: 96px
components:
  nav-pill:
    backgroundColor: '{colors.surface}'
    borderColor: '{colors.secondary}'
    rounded: '{rounded.lg}'
    padding: 8px
  nav-item:
    textColor: '{colors.primary}'
    rounded: '{rounded.md}'
    padding: 8px
  nav-item-hover:
    borderColor: '{colors.primary}'
  card:
    backgroundColor: '{colors.surface}'
    borderColor: '{colors.secondary}'
    rounded: '{rounded.lg}'
    padding: 16px
  card-hover:
    borderColor: '{colors.primary}'
  button-outline:
    backgroundColor: transparent
    borderColor: '{colors.secondary}'
    textColor: '{colors.primary}'
    rounded: '{rounded.sm}'
    padding: 8px 16px
    fontSize: 12px
    letterSpacing: 0.05em
  button-outline-hover:
    borderColor: '{colors.primary}'
  code-block:
    backgroundColor: '{colors.surface}'
    borderColor: '{colors.secondary}'
    rounded: '{rounded.md}'
    padding: 16px
  tag:
    backgroundColor: transparent
    borderColor: '{colors.secondary}'
    textColor: '{colors.tertiary}'
    rounded: '{rounded.full}'
    padding: 2px 10px
    fontSize: 11px
    letterSpacing: 0.03em
  tooltip:
    backgroundColor: '{colors.primary}'
    textColor: '{colors.neutral}'
    rounded: '{rounded.md}'
    padding: 6px 12px
    fontSize: 12px
---

## Overview

A Muji-inspired personal website — warm minimalism meets functional design. Muji (Mujirushi Ryohin / "No Brand Quality Goods") is a Japanese design philosophy of extreme simplicity, natural materials, and purposeful emptiness.

The UI evokes unbleached paper, warm wood, and soft textiles. Every element serves a purpose; decorative flourishes are absent. The design whispers rather than shouts — a quiet, confident minimalism.

## Colors & Themes

The site has two distinct seasonal moods sharing one token set (`--background`, `--foreground`, `--border`, `--text`, `--accent` in `src/app.css`).

### Light — "Paper & Ink" (sumi-e)

Bright mode evokes an ink painting on rice paper: warm washi tones, sumi-ink text, and a single cinnabar seal-red accent. A fixed CSS overlay adds atmosphere:

- **Grain:** fine fractal-noise fibres multiplied over the page — the texture of unbleached paper.
- **Ink washes:** faint indigo-grey wash from the upper left, sepia from the lower right, and a distant-mountain band along the bottom edge — like diluted ink bleeding into wet paper.
- **Vignette:** soft darkening at the edges, as if the paper has aged.

- **Background (#F7F5F1):** neutral rice-paper ground — warm but not yellow.
- **Foreground/Surface (#EFECE6):** paper sheet for panels, cards, nav.
- **Border (#D3CEC3):** paper edge; dry-brush structural lines.
- **Text (#33312C):** sumi ink — warm, never pure black.
- **Accent (#B23A2F):** cinnabar seal red, used sparingly like a stamp on a finished painting.

### Dark — Catppuccin Mocha

Dark mode adopts the Catppuccin Mocha palette verbatim — clean, flat, no texture overlay.

- **Background (#1E1E2E):** Mocha `base`.
- **Foreground/Surface (#181825):** Mocha `mantle` for panels and elevated containers.
- **Border (#45475A):** Mocha `surface1` for subtle structural lines.
- **Text (#CDD6F4):** Mocha `text`.
- **Accent (#CBA6F7):** Mocha `mauve`, echoing the light mode's single-accent restraint.

## Typography

Inter is the sole typeface — clean, geometric, highly readable. The limited weight range (350 Regular, 400 Medium) maintains the restrained character.

- **Headings:** Inter 400 (Regular). Lowercase, generous letter-spacing. No bold weights.
- **Body:** Inter 350 (Regular, slightly lighter than standard). Comfortable reading at 15px with 1.7 line height.
- **Labels & metadata:** Inter 400. Compact with wide tracking for structure.
- **Code:** System monospace stack. Functional, unobtrusive.

No font size exceeds 32px. Hierarchy is communicated through weight, spacing, and position rather than size extremes.

## Layout & Spacing

A fluid-centered layout with generous whitespace. Content is constrained to a comfortable reading width (max ~1200px on desktop). The 8px grid provides rhythm.

- **Section spacing:** 64px on a phone, 96px (xl) on a desk — abundant vertical breathing room between major content blocks.
- **Home section headers:** the title sits on the column's left edge; a hairline runs from the title to the right edge on a desk and below it on a phone. Sections scroll with a little breathing room above them.
- **Card grids:** 1 column mobile, 2 tablet, 3 desktop — clean proportional grids.
- **Margins:** 20px on a phone, 32px on a desk.
- **Whitespace is a feature.** Empty areas are not gaps to fill — they are intentional pauses.

## Elevation & Depth

No shadows. No z-axis depth. Hierarchy is communicated through:

- **Tonal layering** — surface color vs. background color
- **Borders** — thin (1px), warm beige lines
- **Typography weight** — lighter weight for less important content

Depth through subtlety: cards are distinguished from the background by their cream surface, not by dropshadows.

## Shapes

Architectural restraint. Corners are minimal — just enough softness to feel approachable.

- **Cards:** 12px radius — soft but structured.
- **Buttons:** 4px radius — precise and minimal.
- **Tags:** Full pill shape (9999px).
- **Nav pill:** 12px radius — integrated, not floating.

No element uses a radius larger than 12px unless it's a pill shape.

## Components

- **Navigation:** One navigation with two faces, chosen by the shape of the screen. Landscape gets a single bottom-center pill containing icon links. Portrait gets one round button in the bottom-right corner that opens a wheel. No labels visible by default; aria-labels provide accessibility. Tooltips appear on hover. Border-only states communicate interaction. See **Mobile** below.
- **Buttons (outline):** Minimal outline style. On hover, the border shifts from secondary (beige) to primary (charcoal), providing clear but quiet feedback. On click, the border briefly flashes to a thicker/higher-contrast state before returning.
- **Cards:** Flat containers with a cream surface and warm beige border. No shadow, no tilt, no lift on hover. Border shifts to charcoal on hover for interactive cards. Image fills top portion. Title and description below.
- **Tags:** Minimal pill with muted earth-tone text and beige border. No background fill.
- **Code blocks:** Cream surface, beige border, compact monospace text. Language label in subtle letter-spaced uppercase. Copy button in top-right.
- **Tooltips:** Charcoal background with warm off-white text. Appear above navigation items on hover. Simple and functional.
- **Blog cards:** Flat bordered containers. On hover, border transitions from beige to charcoal. No shadow, no transform.

## Do's and Don'ts

- Do use generous whitespace — it is the primary design tool
- Do use the secondary (beige) for all borders by default; reserve primary (charcoal) for hover/active states
- Do use lighter font weights (350) for body text to create a delicate, airy feel
- Do keep all interactive feedback limited to border changes — no scaling, no shadows, no color fills
- Don't use shadows or elevation — flat is fundamental to the aesthetic
- Don't use pure black (#000) or pure white (#fff) — always add warmth
- Don't use decorative elements (emojis, gradients, background patterns, cursor effects)
- Don't use scale transforms or bounce animations — motion should be minimal
- Don't use more than one typeface — Inter is sufficient
- Don't use capitalized text unless it's a label — lowercase feels more natural and restrained
- Don't mix corner radii — cards use lg (12px), buttons use sm (4px)

## List Pages

The project and blog indexes share one visual language with the project detail pages (see `src/routes/projects/krkr-rs`). They are composed from four shared components in `src/lib/components/list/` — a shell, a header, a hairline row and a footer — so a list page can never drift from its siblings.

- **Shell** (`PageShell.svelte`) — the page wrapper: `min-h-screen w-full bg-bg text-text`, a `mx-auto w-full max-w-6xl px-6 py-20 md:px-10 md:py-28` content column, and the krkr-rs typeface override (`Helvetica Neue, Helvetica, Arial, Inter, system-ui, sans-serif`) together with its `#d76b3f` / `#f8f6f0` selection colours.
- **Header** (`PageHeader.svelte`) — the round back button (`size-9 rounded-full bg-text text-bg`, `hover:opacity-80`) and the title alone (`text-2xl md:text-3xl font-light tracking-wider`), closed by the hairline divider (`h-px w-full bg-border/60`). No kicker, no subtitle, no count: the list explains itself, the page only names itself.
- **Row** (`EntryRow.svelte`) — one row component for both lists, a hairline table row and never a card: `group grid grid-cols-12 items-center gap-y-2 border-b border-border/50 py-6 transition-colors hover:bg-fg/50 md:gap-y-0 md:py-8`. The clay index (`text-[11px] tracking-[0.18em] tabular-nums`) leads, the title carries the clay hover (`group-hover:text-[var(--accent-clay)]`), the description is clamped to two lines (`line-clamp-2 text-xs leading-relaxed text-text/75`) and the tags are pills (`rounded-full border border-border/60 px-2.5 py-0.5 text-[10px] tracking-widest text-text/70`). The date is micro meta on the right.
- **Footer** (`PageFooter.svelte`) — `border-t border-border/40 pt-8 pb-16 md:pt-12 md:pb-0` with a `flex flex-col gap-4 md:flex-row md:items-center md:justify-between` inner row: the "built with" line on the left (`text-xs font-light tracking-wide text-text/70`) and a short notice on the right (`text-[11px] leading-relaxed text-text/70`). It sits inside the centred column, so title, list and footer read as one block.

- **Return button** (`src/lib/components/ReturnButton.svelte`) — one component for every "back" affordance on the site (list pages, the krkr-rs hero, the blog post header). It is a 36px inverted circle on a mouse and 44px on a touch screen (`rounded-full bg-text text-bg`) that on hover extends to the right into a pill: the border takes the text colour (`hover:border-text`), the background falls back to the page default (`hover:bg-bg`) and the word "return" slides out (`opacity-0 group-hover:opacity-100`). The width animates through `max-w-9 → hover:max-w-28`, so nothing jumps.
- **Placeholder** (`EmptyState.svelte`) — an empty list says nothing at all: it is a band of diagonal clay stripes (`repeating-linear-gradient(45deg, transparent 0 14px, var(--accent-clay) 14px 15px)`) that fades out at both edges and sits on a `my-12` band. The stripes wipe in from the left when the page opens. No box, no icon, no words.

**Rules**

- The page is one vertically centred block: the shell wraps title, list and footer in a `my-auto` column inside a `min-h-screen` flex page, so the title always sits on the optical centre of the screen — never pinned to the top, never pushed down by the footer. Auto margins (not `justify-center`) are used so a long list can never clip its own head.
- A list is a hairline table — `mt-12 border-t border-text/25 md:mt-16` with `border-b border-border/50` rows — never a stack of bordered cards.
- Accent clay is reserved for the row index and hover text; the accent segment that opens the table is a single 1px line (`bg-[var(--accent-clay)]`).
- Hover feedback stays border and colour only — no `transition-all duration-300`, no scale, no shadow.
- A list page never leaves the `max-w-6xl` column: no `w-screen`, no `md:w-[70vw]` escape hatches.
- A list page carries exactly one piece of text in its header — the title. No eyebrow, no tagline, no count; the rows speak for themselves.
- Below 640px the row stacks (title / date / description / pills) inside the 12-column grid and every tap target stays at least 40px tall.
- The floating bottom navigation sits 48px above the viewport edge — the footer keeps an extra bottom padding on small screens so the navigation never covers the notice.
- A menu is never a child of its trigger. A button inside a button is not a button: the browser closes the outer one as soon as it reads the inner one, and the menu ends up somewhere else on the page. The menu is a sibling, positioned by the wrapper around the trigger.

## Projects Grid

The projects section of the front page is one plain grid (`src/lib/components/main/project-grid.svelte`) — one column on a phone, two on a tablet, three on a desktop, with a `gap-8` between the cards.

- The section never grows wider than the page: it sits in the same `w-[70vw]` column as the education and commercial sections — capped at `max-w-5xl` so the three cards keep their proportion on a large monitor instead of stretching — so its title lines up with the sections above it and the page never scrolls sideways.
- The card (`src/lib/components/main/card.svelte`) is a flat frame on the swiss grid: a `h-44` preview, the index in the corner, the name, a clamped two-line description, the stack as pills and the arrow in the top-right.
- A project without a preview shows its monogram on the swiss grid instead of an empty photo box, so no card looks unfinished. The grid is the same for every card, with or without a picture.
- Hover stays quiet: the border darkens, the title turns clay and the arrow moves a hair to the corner. Nothing scales, nothing lifts, nothing casts a shadow.
- The preview image may be `cover` (a screenshot fills the frame) or `contain` (a square logo keeps its whole shape on the grid).
- There is no reveal animation here: the section is the page's index and it has to be there the moment it is scrolled into view.

## Mobile

The site has one navigation with two faces. The face is chosen by the device, not by the orientation.

- **A touch device** gets the wheel: one round button in the bottom-right corner — 52px, 28px from the edge, plus whatever the safe area asks for. Rest on it for 380ms and the wheel opens; keep holding, slide onto the face you want and let go to take it. A short tap instead opens the sheet: the plain list of every action.
- **A device with a mouse** gets the bar: the same pill as before, centred 48px above the bottom edge, with a tooltip on every icon.
- A phone turned sideways is still a phone, and the bar does not fit in a phone held sideways — so the test is the pointer, not the shape of the screen.
- The switch is made with the `pointer-coarse:` and `pointer-fine:` variants and not with JavaScript. Both faces are in the document and the media query hides the one that does not belong, so the static HTML is already right and the page never flashes.
- **The navigation never drifts.** It does not ride the scroll, it does not hide on the way down and come back on the way up. It is a fixed thing in the corner and it stays there.

### The wheel

- The wheel is a **fan, not a full circle**. The button sits in the corner of the screen and everything below and to the right of it is off the screen, so the five faces stand on a 90° arc that runs from the left (9 o'clock) to the top (12 o'clock), 120px from the button.
- The faces are home, blogs, projects, theme and language. The repository and the mail address live in the sheet: the wheel is the short list, the sheet is the whole list.
- A face is a **circle on the bar's own surface** — the cream paper, the beige border, the muted text and the one soft shadow the bar has always had. It is the bar's button, cut out of the bar.
- A face is chosen by **angle, not by distance** — whichever wedge the finger points at is the one that lights up.
- **A face carries no label.** The icon is the face; a tooltip under it would be a second thing to read while the finger is still moving. The name stays where it belongs: on the sheet.
- **The language face opens a second ring that stands on the language face itself.** The three locales (EN, 简, 繁) are arranged on a short arc around the language button, so the face that opened them is the centre of the ring. The first ring fades to a quarter while the second one is open.
- Letting go over a face takes it. Letting go on the button or in the gap between two faces does nothing.
- **Letting go on the language face opens the second ring and lets it wait.** The ring stays open with the three locales standing around the language face, and a tap on one of them takes it. The wheel can be walked by finger and by tap, and the ring is the same in both.
- **A tap opens one thing, never two.** The browser sends a click after every tap, and when the tap opens the sheet that click lands on a row of the new sheet and takes an action the finger never asked for — the mail address most of all. The click that follows a gesture is swallowed, and only that one: the same spot, within six pixels.
- The wheel may only take its own five faces. Nothing else on the page can be reached through it.
- A short tick of vibration marks every change of face, a slightly longer one marks the choice. A phone may not have a motor and nothing breaks if it does not.

### The sheet

- A tap on the wheel button opens the sheet: a bottom panel with every action on it, 44px tall rows, the language row folding out into the three locales.
- **The language row opens on a spring of its own.** The three locales live in the sheet the whole time; the spring decides how much of them the sheet shows. The row grows from nothing to its measured height and folds back the same way.
- The button gets out of the way while the sheet is open — it is not a thing that hides behind a panel and then answers a tap from the place it used to be.
- The sheet is also the path a keyboard or a screen reader takes. The wheel is a gesture, and a gesture is not an interface.

### The motion

- **The wheel fans out of the button.** The faces travel from the button to their place over 340ms on the site's curve, 45ms apart, and they fold back the other way round when the finger lifts. The scrim fades in under them.
- **The second ring opens out of the language button** on the same curve, so the ring reads as something that grew from the button that opened it.
- **The sheet comes up on a spring** — it is pushed out of the bottom edge and it settles, the way a drawer settles and not the way a transition ends. The scrim fades in under it. The spring is the one from Svelte's motion module: stiffness 0.19, damping 0.85.
- **A fan has no tooltip.** Nothing opens under a face while the finger is still on it.
- **The theme fades.** Every colour on the page travels to its new value together — the ground, the ink, the borders, the drawn icons — over 250ms on the site's curve. A theme that changed in one step read as a cut; the text has to travel with the paper.

- Nothing else moves. The bar does not drift, the button does not pulse, and no face is scaled by the page.
- **A phone that asks for no motion gets none**: the reduced-motion query takes the travel out of the wheel and the slide out of the sheet, and the faces are simply there.

### The front page on a phone

- Every section is one column with a 20px margin on each side, so nothing ever leaves the screen. From `md` up the sections go back to the `70vw` column they share on a desk, capped at `max-w-5xl` so cards never outgrow their 320px width on a large monitor.
- The section titles all stand on the same left edge, on a phone as well as on a desk.
- The timelines keep their rule and their dots, but their text wraps instead of running off the side.
- The hero measures itself: below `sm` the greeting drops to 24px and the avatar to 64px, so the two stand next to each other on one line instead of the avatar floating away from a wrapped greeting.
- Nothing is scaled down or hidden to make a phone fit. The content is the same, it is only given a narrower column.

### List and project pages on a phone

- The list keeps its hairline rows; below `sm` each row stacks title, description, pills and the action, and the whole row stays the tap target.
- The project detail pages keep the same content and the same narrow 20px gutter as the front page. There is no second, shortened mobile copy.
- **The krkr-rs architecture diagram turns into a list below `lg`.** The 1080-unit drawing only exists on a desk; a phone gets the four layers as a plain vertical list with the pinned composition root at the end, and tapping a layer opens its description, type, units and flow in place. The diagram's physics does not run when the drawing is hidden.
- **Command blocks wrap on a phone.** Long build commands fold onto the next line instead of hiding their tail behind a sideways scroll; on a desk the block still scrolls if it needs to.
- **The footers keep room for the navigation.** The last line never sits under the wheel button or the bar; the page reserves at least 128px at the bottom.
- **The sheet is a modal.** It locks the page behind it, moves focus into the panel, keeps Tab inside, returns focus to the wheel button on close, and scrolls the locales into view when the expanded language list is taller than a short screen.
- **The wheel lets the page scroll past it.** A swipe that starts on the closed button scrolls the page and opens nothing; holding still opens the wheel and locks the page while the finger slides.
- Interactive text links in the footer and document body keep a 44px hit area on touch without changing their type size.

### Rules

- The wheel is a phone affordance. It only exists on a touch device and it is never shown where there is room for the bar.
- Every face is at least 40px across and no two of them overlap, from a 320px phone to a phone held sideways. The root faces are 44px; the three locale faces are 44px on a 90px arc around the language face.
- Nothing in the wheel or the sheet is scaled or lifted; the one soft shadow the bar has always had is all the depth there is.
- The safe area is respected: the button keeps 20px from the edge plus the system inset, the sheet respects the bottom and side insets, and the viewport uses `viewport-fit=cover`.
- Muted ink never drops below 70% opacity for small text and 75% for body copy — in either theme — so every label, tag and footer line clears 4.5:1. `text-border` is a border colour, never a text colour.

### Still to do

The mobile standard is written one surface at a time.

- **Navigation** — done.
- **Front page** — done.
- **List pages and project pages** — done, read on 320px, 390px, 768px, 844px landscape and 1440px.
- **Blog detail** — read on a phone: the fixed side rail is put away below `xl` and a thin reading-progress line sits under the sticky header; code blocks and tables wrap inside the column.
