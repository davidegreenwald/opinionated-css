# Scaffold

Copy-paste starters for a new stylesheet. Two parallel versions — **SCSS** and
**plain CSS** — same layers, class names, and responsive patterns. They differ
only in token mechanics (`$vars` vs custom properties) and file joining (`@use`
vs `<link>`/sections).

Replace token values and component blocks with the project's own. Keep the layer
order, the comment headers, the type system, and the intrinsic-responsive
patterns. Mixins live at the top of `_objects.scss` (no separate tools file).

---

## SCSS scaffold

### `style.scss` — entry

```scss
// <project>.com — stylesheet entry
// Layers run low specificity → high. Cascade order = this @use order.

@use "settings";   // tokens + type system — emits no CSS
@use "elements";   // bare tags: reset + thin baseline
@use "objects";    // mixins + reusable layout primitives
@use "components";  // named UI blocks
```

### `_settings.scss` — tokens + type system

```scss
// Settings ====================================================================
// Single source of truth. SCSS $vars compile to static literals (no runtime
// lookup). Promote a token to a :root custom property ONLY when it must change
// at runtime (dark mode, JS).

@use "sass:math";

// Color -----------------------------------------------------------------------
$color-ink:    #333;       // body text — dark grey, not pure black (Latin)
$color-accent: #91a7fb;
$color-line:   #e8e8e8;    // hairline borders
$color-focus:  #0b67d6;    // focus ring

// Type: one ratio drives the type scale AND the spacing rhythm ----------------
$font-body:    -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
$font-heading: $font-body; // one typeface by default; swap only with intent

$ratio:     1.5;   // Perfect Fifth — desktop scale (equals body line-height)
$ratio-min: 1.2;   // gentler mobile scale so headings don't overwhelm phones
$text-min:  1rem;     // body 16px on small screens
$text-max:  1.125rem; // body 18px on large screens

// Fluid range — the viewport window the scale interpolates across (no breakpoints)
$fluid-min-vw: 22rem; // 352px
$fluid-max-vw: 80rem; // 1280px

// Utopia clamp(): interpolate min→max across the viewport. Keeps a rem term so
// 200% zoom still works (WCAG 1.4.4). — utopia.fyi/blog/clamp
@function fluid($min, $max) {
  $slope: math.div($max - $min, $fluid-max-vw - $fluid-min-vw);
  $intercept: $min - $slope * $fluid-min-vw;
  @return clamp(#{$min}, #{$intercept} + #{$slope * 100}vw, #{$max});
}

// One fluid step: min uses the gentle ratio, max uses the editorial ratio.
@function step($n) {
  @return fluid($text-min * math.pow($ratio-min, $n),
                $text-max * math.pow($ratio, $n));
}

$step-0: step(0); // body   16 → 18px
$step-1: step(1); // h3     ~22 → 27px
$step-2: step(2); // h2     ~26 → 41px
$step-3: step(3); // h1     ~31 → 61px

// Spacing scale — same ratio, anchored to one line of rhythm ------------------
$space-x-small: 0.5rem;
$space-small:   1rem;
$space-medium:  1.5rem;   // ONE line at line-height 1.5 = the rhythm unit
$space-large:   2.25rem;  // 1.5 × rhythm
$space-x-large: 3.375rem; // 1.5² × rhythm

// Measure: comfortable line length — 45–75 chars, ~66 ideal (Bringhurst/Latin)
$measure: 66ch;
```

### `_elements.scss` — reset folded in, each tag once

```scss
// Elements ====================================================================
// Each bare tag declared ONCE: reset + thin baseline together. Keep minimal —
// real styling lives in objects/components.

@use "settings" as *; // any partial reading tokens must @use settings

*,
*::before,
*::after {
  box-sizing: border-box; // paulirish.com/2012/box-sizing-border-box-ftw/
}

body {
  margin: 0;
  font-family: $font-body;
  font-size: $step-0;
  line-height: 1.5;                          // unitless; WCAG 1.4.12 floor
  color: $color-ink;
  font-variant-ligatures: common-ligatures;  // legibility — MDN font-variant-ligatures
  text-wrap: pretty;                          // fewer orphans in body copy
  // Sticky footer without media queries. min-block-size, NEVER height: 100vh —
  // height clips overflow on long pages (content past the viewport gets cut off).
  min-block-size: 100vh;
  display: grid;
  grid-template-rows: auto 1fr auto;
}

// Headings: scale from the modular steps; tight line-height; balanced wrapping
h1 { margin: 0; font-family: $font-heading; font-size: $step-3; line-height: 1.1; text-wrap: balance; }
h2 { margin: 0; font-family: $font-heading; font-size: $step-2; line-height: 1.1; text-wrap: balance; }
h3 { margin: 0; font-family: $font-heading; font-size: $step-1; line-height: 1.2; text-wrap: balance; }

p { margin: 0; } // spacing is owned by the .flow object, not the tag

a {
  color: inherit;          // reset — link colour is set per context in components
  text-decoration: underline; // in-content default (WCAG 1.4.1); nav/wordmark opt
                              // out via the `nav-link` mixin and reveal on hover/focus
}

// Fluid media: never overflow the container. Declared per element (not a grouped
// selector list) for readability — gzip collapses the repetition. Set aspect-ratio
// per component to also reserve the box and prevent CLS.
img     { max-inline-size: 100%; block-size: auto; display: block; }
picture { max-inline-size: 100%; block-size: auto; display: block; }
svg     { max-inline-size: 100%; block-size: auto; display: block; }
video   { max-inline-size: 100%; block-size: auto; display: block; }

ul {
  margin: 0;        // reset — lists are unstyled by default;
  padding: 0;       //         a component opts back into markers
  list-style: none;
}

ol {
  margin: 0;
  padding: 0;
  list-style: none;
}

// Focus: never remove the indicator outright. Show a ring for keyboard users only.
:focus-visible { outline: 3px solid $color-focus; outline-offset: 2px; }
:focus:not(:focus-visible) { outline: none; } // suppress the pointer-click ring
```

### `_objects.scss` — mixins + layout primitives

```scss
// Objects =====================================================================
// Mixins live here, next to where they're used. Reusable, content-agnostic
// layout. No component specifics.

@use "settings" as *;

// Shared base for boxed surfaces. Mixin duplication is performance-irrelevant:
// gzip/brotli collapse the repeated declarations. Prefer mixins over @extend,
// which can reorder selectors unexpectedly.
@mixin surface {
  padding: $space-medium;
  background: #fff;
  border: 1px solid $color-line;
  border-radius: 0.5rem;
}

// Navigation links: no underline at rest — the nav bar / wordmark / footer-list
// context already signals they're links. Reveal it on hover AND keyboard focus so
// the cue is never pointer-only. In-content/prose links keep the elements-layer
// underline; only navigation opts out via this mixin.
@mixin nav-link {
  text-decoration: none;

  &:hover,
  &:focus-visible { text-decoration: underline; }
}

// Responsive embed (iframe). Reserve the box (no CLS) and reflow with width.
// Fixed-RATIO (video): aspect-ratio needs ONE auto dimension on a replaced element,
// so block-size: auto is REQUIRED — without it the ratio is ignored on an iframe,
// and it also overrides the snippet's width/height attrs. Migrate inline
// width/height/border off the iframe markup into here.
// — https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_sizing/Understanding_aspect-ratio
@mixin embed($ratio) {
  inline-size: 100%;
  block-size: auto;
  aspect-ratio: $ratio;
  display: block;   // no inline baseline gap
  border: 0;
}

// Page width container
.wrap {
  max-inline-size: 70rem;
  margin-inline: auto;
  padding-inline: $space-medium;
}

// Measure: cap reading width. Scope it to text containers, never global.
.prose { max-inline-size: $measure; }

// Flow: vertical rhythm by spacing the GAPS between siblings, not the elements.
// Scoped owl — never the bare global `* + *`.
.flow > * + * { margin-block-start: $space-medium; }
// Asymmetric heading rhythm: more room above a heading than below it (Latin).
.flow > :is(h2, h3) { margin-block-start: $space-large; }

// Intrinsic grid: reflows column count to available width — no breakpoint.
.grid {
  display: grid;
  gap: $space-large;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
}
```

### `_components.scss` — named UI

```scss
// Components ==================================================================
// Ordered by page scope: base (every/many pages) first, then page-specific. Same
// layer + specificity, so this is organization, not cascade — but it's the seam a
// bundler splits along (shared base + per-page bundles). One bundle until the site
// is large enough to split.

@use "settings" as *;
@use "objects" as *; // for @include nav-link / shared mixins

// Base — on every or many pages -----------------------------------------------
.site-header {
  padding: $space-medium;
  text-align: center;
  background: $color-accent;

  // Parent-scoped: style links in context instead of a class per anchor. Nest the
  // child under its block (rule 12) — don't write a flat `.site-header a` string.
  // Dark text — #fff on this FLAT accent is 2.3:1 (fails WCAG 1.4.3); $color-ink is 5.5:1.
  // The swap assumes a flat background; on a gradient/image, test the lightest AND
  // darkest point and fix the background instead — see accessibility.md.
  // Nav + wordmark opt out of the rest-state underline (nav-link) and reveal it on hover/focus.
  a { @include nav-link; color: $color-ink; }
}

// Embeds are general (cross-page) → Base. Fixed-ratio video:
.video-embed { @include embed(16 / 9); }

// Fixed-HEIGHT embeds (audio players — no meaningful ratio): reserve the height, or
// they'd grow taller as they widen. min-block-size guards a taller-than-expected
// render; provider JS that sets inline style.height would defeat aspect-ratio anyway.
.embed-audio {
  inline-size: 100%;
  min-block-size: 120px; // Bandcamp ~120, SoundCloud compact ~166 — match the player
  display: block;
  border: 0;
}

// Page-specific — one or a few pages ------------------------------------------

// Full-bleed hero (usually the home page): fill the viewport, center an overlay panel.
.hero {
  min-block-size: 100vh;  // fallback first…
  min-block-size: 100svh; // …then the small-viewport unit so mobile browser chrome
                          //   doesn't force a scroll (use dvh to track chrome instead)
  display: grid;
  // Center the panel WITHOUT inflating the hero: 1fr auto 1fr puts it in the middle
  // (auto) row; the flexible rows above/below center it. NOT repeat(3, 1fr) — equal
  // rows force the content row to a third of the hero and balloon its height
  // (measured 1.38× viewport vs the intended 1.00×).
  grid-template-rows: 1fr auto 1fr;
  place-items: center;
  background: url("/img/hero.jpg") center / cover no-repeat;
}
.hero-panel { grid-row: 2; } // centered overlay content

// Don't use `background-attachment: fixed` for a fixed/parallax hero: iOS Safari
// renders it on load but won't update it on scroll (still partial in 2026). Use a
// `position: fixed` pseudo-element behind the content instead; if the background
// actually moves (parallax), gate it behind `prefers-reduced-motion: no-preference`
// — panning large objects is a vestibular trigger. iOS fallback for a fixed hero →
// _shame.scss. — https://caniuse.com/mdn-css_properties_background-attachment_fixed

// Gallery tile, uniform crop: one ratio + object-fit cover. Tiles match; images
// crop to fill. Correct for thumbnails/cards where a uniform grid is the point.
.gallery-figure {
  margin: 0;
  aspect-ratio: 3 / 2;   // reserve the box — no CLS as images load

  img { inline-size: 100%; block-size: 100%; object-fit: cover; }
}

// Gallery tile, natural aspect: keep each image's own ratio — nothing is cropped.
// Use when orientations vary (portrait + landscape); a single cover ratio would
// slice the odd ones out. The img's width/height attrs (or a per-item
// aspect-ratio) still reserve the box, so no CLS.
.gallery-figure-natural {
  margin: 0;

  img { inline-size: 100%; block-size: auto; }
}

// Featured tile spanning two rows. An auto-fit grid sizes implicit rows from
// grid-auto-rows, so set that on the grid for the span to be predictable.
.gallery-tall { grid-row: span 2; }
```

### `_shame.scss` — sanctioned hacks (optional, add to the @use list last)

```scss
// Shame =======================================================================
// Deadline hacks live here, documented, so debt is visible — not buried in
// component files. — csswizardry.com/2013/04/shame-css/

@use "settings" as *;

// HACK: specificity clash with the legacy embed; ticket #123
// Fix: refactor .legacy-widget to a class hook, then delete this.
.legacy-widget .title { color: $color-ink; }

// HACK: iOS Safari ignores scroll updates for `background-attachment: fixed`, so a
// fixed hero jumps/disappears on scroll — force scroll-attachment on small touch
// viewports. Platform art-direction, so it stays a (commented) media query.
// Fix: swap the fixed-attachment hero for a `position: fixed` background layer all
// engines support, then delete this. — https://caniuse.com/mdn-css_properties_background-attachment_fixed
@media only screen and (max-width: 64rem) and (orientation: portrait) {
  .hero { background-attachment: scroll; }
}
```

---

## Plain-CSS scaffold

One stylesheet, four sections under comment headers. Tokens are custom
properties; the fluid type steps are the **pre-computed `clamp()` output** of the
SCSS `fluid()` function above (ratio 1.5 / 1.2, 352–1280px range), since plain
CSS has no compiler to derive them.

```css
/* ============================================================================
   <project>.com — single stylesheet
   Sections run low specificity → high: settings → elements → objects → components
   ============================================================================ */

/* Settings ================================================================== */
:root {
  --color-ink: #333;
  --color-accent: #91a7fb;
  --color-line: #e8e8e8;
  --color-focus: #0b67d6;

  --font-body: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-heading: var(--font-body);

  /* Fluid type scale — clamp() output of the SCSS fluid() function */
  --step-0: clamp(1rem, 0.953rem + 0.216vw, 1.125rem);     /* body 16→18px */
  --step-1: clamp(1.2rem, 1.015rem + 0.841vw, 1.688rem);   /* h3 */
  --step-2: clamp(1.44rem, 1.026rem + 1.881vw, 2.531rem);  /* h2 */
  --step-3: clamp(1.728rem, 0.943rem + 3.567vw, 3.797rem); /* h1 31→61px */

  --space-x-small: 0.5rem;
  --space-small: 1rem;
  --space-medium: 1.5rem;   /* rhythm unit = one line */
  --space-large: 2.25rem;
  --space-x-large: 3.375rem;

  --measure: 66ch;
}

/* Elements — each tag once: reset + baseline =============================== */
*, *::before, *::after { box-sizing: border-box; }

body {
  margin: 0;
  font-family: var(--font-body);
  font-size: var(--step-0);
  line-height: 1.5; /* WCAG 1.4.12 */
  color: var(--color-ink);
  font-variant-ligatures: common-ligatures;
  text-wrap: pretty;
  /* Sticky footer, no media queries. min-block-size, NEVER height: 100vh — height clips overflow on long pages */
  min-block-size: 100vh;
  display: grid;
  grid-template-rows: auto 1fr auto;
}

h1 { margin: 0; font-family: var(--font-heading); font-size: var(--step-3); line-height: 1.1; text-wrap: balance; }
h2 { margin: 0; font-family: var(--font-heading); font-size: var(--step-2); line-height: 1.1; text-wrap: balance; }
h3 { margin: 0; font-family: var(--font-heading); font-size: var(--step-1); line-height: 1.2; text-wrap: balance; }

p { margin: 0; }
a { color: inherit; text-decoration: underline; }

/* Fluid media — per element for readability; gzip collapses the repetition */
img     { max-inline-size: 100%; block-size: auto; display: block; }
picture { max-inline-size: 100%; block-size: auto; display: block; }
svg     { max-inline-size: 100%; block-size: auto; display: block; }
video   { max-inline-size: 100%; block-size: auto; display: block; }

ul { margin: 0; padding: 0; list-style: none; }
ol { margin: 0; padding: 0; list-style: none; }

:focus-visible { outline: 3px solid var(--color-focus); outline-offset: 2px; }
:focus:not(:focus-visible) { outline: none; }

/* Objects — layout primitives ============================================== */
.wrap { max-inline-size: 70rem; margin-inline: auto; padding-inline: var(--space-medium); }
.prose { max-inline-size: var(--measure); }

.flow > * + * { margin-block-start: var(--space-medium); }
.flow > :is(h2, h3) { margin-block-start: var(--space-large); }

.grid {
  display: grid;
  gap: var(--space-large);
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
}

/* Components — named UI ===================================================== */
/* Ordered by page scope: base (every/many pages) first, then page-specific. */

/* Base — on every or many pages */
.site-header { padding: var(--space-medium); text-align: center; background: var(--color-accent); }
/* Nav + wordmark: no underline at rest; reveal on hover AND focus (keyboard parity). */
.site-header a { color: var(--color-ink); text-decoration: none; } /* #fff on this flat accent fails 4.5:1; ink passes. Gradient/image bg → test extremes, see accessibility.md */
.site-header a:hover,
.site-header a:focus-visible { text-decoration: underline; }

/* Embeds are general (cross-page) → Base. Fixed-ratio video: block-size auto is
   REQUIRED or aspect-ratio is ignored on the iframe; migrate inline iframe styles here. */
.video-embed { inline-size: 100%; block-size: auto; aspect-ratio: 16 / 9; display: block; border: 0; }
/* Fixed-height audio (no ratio): reserve the height — min-block-size guards taller renders */
.embed-audio { inline-size: 100%; min-block-size: 120px; display: block; border: 0; }

/* Page-specific — one or a few pages */

/* Uniform crop: one ratio + cover — tiles match, images crop (thumbnails/cards) */
.gallery-figure { margin: 0; aspect-ratio: 3 / 2; }
.gallery-figure img { inline-size: 100%; block-size: 100%; object-fit: cover; }

/* Natural aspect: keep each image's ratio — no crop. Use for mixed orientations. */
.gallery-figure-natural { margin: 0; }
.gallery-figure-natural img { inline-size: 100%; block-size: auto; }

/* Featured tile spans two rows (set grid-auto-rows on the grid to size the span) */
.gallery-tall { grid-row: span 2; }
```
