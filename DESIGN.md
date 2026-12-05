---
name: Kevin Pan
description: One keynote slide. A single sentence at slide scale, on true black or near-white, and nothing else.
colors:
  black-ground: "#000000"
  keynote-ink: "#f5f5f7"
  sub-grey: "#a1a1a6"
  quiet-grey: "#8e8e93"
  hairline: "rgba(245, 245, 247, 0.22)"
  track-graphite: "#1c1c1e"
  white-ground: "#fbfbfd"
  white-ink: "#1d1d1f"
  white-grey: "#6e6e73"
  white-hairline: "rgba(29, 29, 31, 0.2)"
  white-track: "#e8e8ed"
typography:
  display:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "clamp(2.75rem, 7.4vw, 8rem)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.034em"
  body-lead:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "clamp(1.0625rem, 1.5vw, 1.4375rem)"
    fontWeight: 400
    lineHeight: 1.42
    letterSpacing: "-0.005em"
  title:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  body:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.4
rounded:
  focus: "4px"
  pill: "999px"
  circle: "50%"
spacing:
  edge-x: "clamp(1.25rem, 3.2vw, 3.5rem)"
  edge-y: "clamp(1.25rem, 3.2vw, 2.75rem)"
  lead-gap: "clamp(1.75rem, 3.4vw, 3rem)"
  foot-gap: "2.5rem"
  link-gap: "clamp(1.125rem, 2.3vw, 2.25rem)"
  touch-target: "2.75rem"
components:
  link-exit:
    textColor: "{colors.sub-grey}"
    typography: "{typography.label}"
    padding: "0.375rem 0"
  link-exit-hover:
    textColor: "{colors.keynote-ink}"
  link-exit-coarse:
    padding: "0.6875rem 0.5rem"
    height: "{spacing.touch-target}"
  link-role:
    textColor: "{colors.sub-grey}"
    typography: "{typography.label}"
  link-role-hover:
    textColor: "{colors.keynote-ink}"
  link-role-coarse:
    padding: "0.875rem 0 0.5rem"
  theme-switch:
    width: "{spacing.touch-target}"
    height: "{spacing.touch-target}"
  theme-switch-track:
    backgroundColor: "{colors.track-graphite}"
    rounded: "{rounded.pill}"
    width: "2.625rem"
    height: "1.5rem"
  theme-switch-knob:
    backgroundColor: "{colors.keynote-ink}"
    rounded: "{rounded.circle}"
    size: "1.125rem"
  presenter-title:
    textColor: "{colors.keynote-ink}"
    typography: "{typography.title}"
---

# Design System: Kevin Pan

## Overview

**Creative North Star: "One Slide"**

The whole site is a single Apple keynote slide in the Black theme. One sentence, set at slide scale, carries the design; everything else is presenter furniture at the slide's edges. True black ground, off-white ink, two greys, no accent colour, no ornament, no imagery. The White theme is the same slide re-themed (near-white ground, near-black ink), reached through a persisted toggle whose change dissolves the whole slide the way Keynote dissolves between slides.

Density is extreme in one direction: almost nothing on the page, and what is there is very large or very small with nothing in between. The slide fills the viewport (header, centred body, footer on a three-row grid) and never scrolls at desktop or phone sizes. One self-hosted variable grotesk speaks every voice, the hierarchy made from size, weight and grey alone. The confirmed visual rejection is the previous site's world: cream paper, a literary serif, a typewriter mono and a gold accent, which read as old-book and retro to the owner.

**Key Characteristics:**
- One sentence at slide scale (up to 8rem) is the design; nothing competes with it.
- Monochrome: ground, ink, two greys. No accent hue in either theme.
- One typeface, Schibsted Grotesk, for every role.
- Presenter furniture lives at the edges: name and toggle top, role and five exits bottom, on one shared margin.
- Motion is a keynote "build": legible from the first frame, it sharpens and settles; theme change is a whole-slide dissolve.

## Colors

A keynote monochrome: true black or near-white ground, one ink, greys for everything secondary, and no accent at all.

### Neutral (Black theme, default)
- **Keynote Black** (black-ground): the slide itself, page and `html` background, and the browser theme colour. Pure black, as Keynote's Black theme ships it.
- **Keynote Ink** (keynote-ink): the headline, the presenter name, link hover, focus ring, the toggle knob, and the selection fill (selection inverts ink and ground).
- **Sub-line Grey** (sub-grey): the sub-line under the headline, the exit links at rest, and the inline company link in the role line.
- **Quiet Grey** (quiet-grey): the role line and the toggle's sun/moon glyphs; the furthest-back voice on the slide.
- **Hairline** (hairline): the toggle track's inset edge, the scrollbar thumb, and the resting underline of the inline company link. Ink at 22% alpha.
- **Graphite Track** (track-graphite): the toggle track fill.

### Neutral (White theme)
- **Keynote White** (white-ground): the slide in the White theme and its browser theme colour. Near-white, never pure `#fff`.
- **White Ink** (white-ink): every ink role from the Black theme.
- **White Grey** (white-grey): both secondary voices (sub-line, links, role, glyphs). In the White theme the two greys collapse into one.
- **White Hairline** (white-hairline) and **White Track** (white-track): the toggle's edge and fill.

### Named Rules
**The No Accent Rule.** There is no brand hue. Emphasis is made by moving a grey up to ink, never by adding colour. A new surface that needs "a colour for the button" uses ink.

**The Mirror Rule.** Every colour role exists in both themes and is switched only through the custom properties on `:root` and `:root[data-theme="light"]`. No component hard-codes a theme value.

## Typography

**Display Font:** Schibsted Grotesk (with ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, sans-serif)
**Body Font:** Schibsted Grotesk (same stack)

**Character:** A sober, slightly newsroom grotesk that sets like a keynote face at large sizes but is not one of the overused defaults. Its serifed capital I is load-bearing: it keeps "AI" from reading as "Al" in the headline. Self-hosted as one variable woff2 per subset (latin, latin-ext), weights 400 to 900, `font-display: swap`, latin preloaded.

### Hierarchy
- **Display** (700, 7.4vw clamped 2.75rem to 8rem, 1.1 leading, -0.034em): the headline only, capped at 13em wide so it breaks into three lines at desktop width.
- **Body lead** (400, 1.5vw clamped 1.0625rem to 1.4375rem, 1.42 leading, -0.005em): the sub-line, in grey, max 62ch, `text-wrap: pretty`; each sentence forced onto its own line from 60rem up.
- **Title** (600, 1.0625rem, 1.2 leading, -0.01em): the presenter name, top-left.
- **Body** (400, 1rem, 1.5 leading): the base setting for the document.
- **Label** (400, 0.9375rem, 1.4 leading): the footer: role line and link text.

### Named Rules
**The Slide-Scale Rule.** The display size is tied to the viewport (7.4vw), not to a type scale step, because the sentence is sized like a slide headline. It is set at 1.1 leading with tight tracking on purpose; this is the one place in the system where leading drops below 1.2. Do not go tighter: at 0.98 the descenders of g and y touched the i-dots on the next line (owner caught it).

**The One Face Rule.** Every voice is Schibsted Grotesk. Hierarchy comes from size, weight (400, 600, 700) and grey, never from a second family, italics, or uppercase labels.

## Layout

The page is one slide: `body` is a full-viewport grid (`min-height: 100svh`) of three rows (auto, 1fr, auto). The top row is the presenter bar, the middle row centres the headline and sub-line vertically, the bottom row is the footer. All three share one left edge set by the edge-x and edge-y insets, each taking the larger of the inset or the device safe-area inset.

The headline and sub-line are left-aligned, never centred. The body block gets extra vertical breathing room (`clamp(3rem, 9vh, 6rem)` above, `clamp(2.5rem, 7vh, 5rem)` below). The sub-line sits lead-gap below the headline.

The footer puts role at the left and the five links at the right on one baseline, wrapping with a foot-gap of 2.5rem between groups and link-gap between links. Below 40rem the footer stacks (role above links, 0.5rem gap) and the links stay a wrapping row with a tighter 0.25rem by 1.25rem gap; all five fit on one line at 375 to 390px. On coarse pointers every link grows to a 2.75rem minimum target while the visual rhythm is kept by a negative inline margin, and the inline company link in the role line gets a taller hit area through vertical padding that does not move the line.

Breakpoints in use: 40rem (narrow footer), 60rem (sub-line splits into two set lines), and `pointer: coarse` (touch targets).

## Elevation & Depth

The slide is flat. There are no cards, panels, or layered surfaces; depth is conveyed only by grey value (ink in front, sub-grey behind it, quiet-grey furthest back). The single shadow in the system belongs to the toggle knob, a small physical cue that it is a part that moves.

### Shadow Vocabulary
- **Knob lift** (`box-shadow: 0 1px 3px rgba(0, 0, 0, 0.3)`): the theme switch knob only.
- **Track edge** (`box-shadow: inset 0 0 0 1px` hairline): the switch track's hairline outline; a border, not elevation.

### Named Rules
**The Flat Slide Rule.** Nothing on the slide floats. A new element earns its place through position and grey value, not through a surface, border box, or shadow.

## Shapes

Almost no shapes: text sits directly on the ground. The only drawn geometry is the theme switch (a full pill track, 999px, with a circular knob) and the focus ring's gently rounded corners (4px). Link underlines are a 1px rule drawn from a background gradient, not a border. The favicon is a plain dot on a rounded black square.

## Components

### Exit Links
Plain text that brightens. The five links (LinkedIn, X, Scholar, Writing, GitHub) are the page's primary action and look like nothing until touched. There is no email link, by the owner's decision; do not add a contact address or mailto link.
- **Rest:** sub-grey label text, no underline, 0.375rem block padding.
- **Hover / Focus:** ink, and a 1px underline draws left to right under the word (`background-size` 0 to 100%, 0.45s on the shared ease-out; colour change 0.25s).
- **Touch:** on coarse pointers a 2.75rem minimum target, 0.6875rem by 0.5rem padding, centred text, and the underline inset to match the padding.

### Inline Role Link
The company name inside the role line is a link, set apart from the exit links because it sits in a sentence.
- **Rest:** sub-grey text (one step brighter than the quiet-grey role line) with a 1px hairline underline at 0.3em offset.
- **Hover / Focus:** text and underline both go to ink (0.25s).
- **Touch:** on coarse pointers, 0.875rem top and 0.5rem bottom padding enlarge the hit area without shifting the line.

### Theme Switch
An iOS-style switch, the only control on the slide, sitting at the top-right edge.
- **Shape:** a 2.75rem hit area holding a 2.625rem by 1.5rem pill track and a 1.125rem circular knob; negative margins keep its visible edge on the slide margin.
- **Colour:** track fill and inset hairline from the theme; knob in ink; a moon glyph shows in the Black theme, a sun in the White theme, both 12px inline SVG in quiet grey.
- **State:** `role="switch"`, `aria-checked` true for Black. The knob slides 1.125rem (0.45s ease-out) and the track recolours (0.4s). Hidden until the script runs, so it never appears without working.
- **Behaviour:** writes the choice to `localStorage`, applied pre-paint by an inline head script, and updates the browser theme colour. Where View Transitions are supported and motion is allowed, the change is a 0.55s whole-slide dissolve; otherwise instant.

### Presenter Title
The name, top-left, at the title role in ink: small and semibold, like the presenter line on a keynote slide. It is the page's `h1` but deliberately not its largest text.

### Focus Ring
2px solid ink outline, 4px offset, 4px radius, on every focusable element.

### Load Build (signature motion)
One keynote build on load, only under `prefers-reduced-motion: no-preference`. Everything is legible from the first frame. The headline comes into focus (opacity 0.45 to 1, 8px blur to sharp, 0.35rem rise, 1.15s); the sub-line (0.2s delay) and footer (0.35s delay) settle in (opacity 0.5 to 1, 0.25rem rise, 0.9s). Easing throughout is `cubic-bezier(0.16, 1, 0.3, 1)`.

## Do's and Don'ts

### Do:
- **Do** let one sentence carry the slide: display at 7.4vw (2.75rem to 8rem), 700, 1.1 leading, -0.034em.
- **Do** keep everything on the one shared edge inset, left-aligned, with presenter furniture at the top and bottom edges only.
- **Do** make emphasis by moving grey to ink; a link's hover is ink plus a drawn 1px underline.
- **Do** define every colour role in both themes through the `:root` custom properties, with the White ground at near-white (`#fbfbfd`), not pure white.
- **Do** keep motion legible from the first frame (start at 0.45 opacity or higher) and switch it off entirely under reduced motion.
- **Do** give every touch target at least 2.75rem on coarse pointers without changing the visual rhythm.

### Don't:
- **Don't** add an accent colour, gradient, or tinted surface; the system is monochrome in both themes.
- **Don't** add a second typeface, a serif or a mono; that is the replaced cream-paper, literary world the owner rejected.
- **Don't** use Geist or Mona Sans; both were tried and rejected as overused.
- **Don't** centre the name over a row of links, or put content in cards or boxes; the slide is flat text on ground.
- **Don't** add imagery, ornament, or icons beyond the switch's sun and moon.
- **Don't** hide content behind its entrance animation; nothing starts invisible.
