# Typography

A type system grounded in three sources: Matej Latin's *Better Web Typography*
(principles), *Every Layout* (intrinsic application), and current MDN/W3C specs
(the mechanics that changed since 2017). The principles are timeless; the
mechanism is modern — fluid `clamp()`, `ch`, unitless `line-height`, `text-wrap`.

## The governing principle: the equilateral triangle

Font size, line-height, and measure (line length) are interdependent — a good
paragraph balances all three, and changing one forces revisiting the others
(Latin, p.68). Never tune one in isolation.

## One ratio drives type and spacing

Pick a single modular-scale ratio and derive every type size and every spacing
value from it. Both Latin (his pick) and Every Layout (its default) land on
**1.5 (Perfect Fifth)** because it equals the body `line-height`, so one number
governs the type scale and the vertical rhythm at once.

| Ratio | Name | Feel |
|-------|------|------|
| 1.2 | Minor third | Dense UI |
| 1.25 | Major third | Restrained |
| 1.333 | Perfect fourth | Balanced |
| **1.5** | **Perfect fifth** | **Editorial (default)** |
| 1.618 | Golden | Dramatic |

Scale value = `base × ratio^n`. Negative `n` gives sizes below the base
(captions, fine print). Compute it at build time in Sass (`math.pow`) so the
output is static — see `scaffold.md` for the `step()` function.

## Fluid type without breakpoints

Express each step as a `clamp()` that interpolates between a small-screen and
large-screen target across a viewport window — the Utopia formula
(https://utopia.fyi/blog/clamp). The scale scales continuously; there are **no
font-size media queries**. Use a gentler ratio at the min end (≈1.2) than the max
end (1.5) so headings don't overwhelm phones.

- `clamp()` — Baseline widely available since 2020 — https://developer.mozilla.org/en-US/docs/Web/CSS/clamp
- Keep a `rem` term in every `clamp()` preferred value so 200% zoom still works
  (WCAG 1.4.4). `vw` alone fails it. — https://www.w3.org/WAI/WCAG21/Understanding/resize-text.html

Base body size: 16px on mobile, 18px on desktop (Latin, p.72) → `clamp(1rem, …,
1.125rem)`. Body color `#333`, not pure black (Latin, p.91).

## Vertical rhythm

- **Unitless `line-height`** everywhere — the multiplier inherits correctly; an
  `em`/px value passes a fixed computed length to children. — https://developer.mozilla.org/en-US/docs/Web/CSS/line-height
- **Body `1.5`** (Latin's 1.3–1.6 range; also the WCAG 1.4.12 floor), **headings
  `1.1`** (Latin's 1.0–1.2; matches Andy Bell's reset).
- **One rhythm unit = one line** (`1.5rem` at the base) — every margin is a
  multiple of it (Latin's baseline-grid discipline, modernized).
- **Space the gaps, not the elements:** flow spacing via the scoped owl
  `.flow > * + * { margin-block-start: $space-medium }` — margin only between
  siblings, never a stray edge margin (Every Layout, "The Stack"). Never the bare
  global `* + *`.
- **Asymmetric heading margins** — more space above a heading than below, so it
  binds to the text it introduces (Latin, p.140): `.flow > :is(h2,h3) {
  margin-block-start: $space-large }`.
- `lh`/`rlh` units (Baseline 2023) size a value to exactly one line and track
  `line-height` changes automatically — useful for line-tall spacers. —
  https://developer.mozilla.org/en-US/docs/Web/CSS/length

## The measure (line length)

Cap reading width at **66ch** (range 45–75, ~66 ideal — Bringhurst via Latin
p.73). Use `ch` because `1ch` is the width of the `0` glyph and scales with
`font-size`, giving a font-relative character count (Every Layout, "Axioms").
Use `max-inline-size`, not `max-width`, so it adapts to writing mode. Scope it to
text containers (a `.prose` object), **not** Every Layout's global `* {}`
carve-out.

- https://developer.mozilla.org/en-US/docs/Web/CSS/max-inline-size

## Units

| Unit | Relative to | Use for |
|------|-------------|---------|
| `rem` | root font size | block elements, headings, the type scale |
| `em` | local font size | inline elements, icons that track their text |
| `ch` | `0` glyph width | the measure |
| `vw` | viewport | fluid scaling, **only inside `clamp()`/`calc()` with a `rem` floor** |
| `px` | — | avoid for type — breaks user font-size and zoom (Latin, p.18) |

## Micro-typography

- `font-variant-ligatures: common-ligatures` on body — legibility (replaces the
  old vendor-prefixed `font-feature-settings: "liga"`). — https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-ligatures
- `text-wrap: balance` on headings (≤6 lines Chromium / ≤10 Firefox),
  `text-wrap: pretty` on body to kill orphans — Baseline 2024. — https://developer.mozilla.org/en-US/docs/Web/CSS/text-wrap
- `hanging-punctuation: first` for blockquotes, with a `text-indent: -0.4em`
  fallback (native is still Safari-only). — https://developer.mozilla.org/en-US/docs/Web/CSS/hanging-punctuation
- **Left-align; never justify** on the web — browsers produce rivers of
  whitespace and it harms dyslexic readers (Latin, p.131).
- **Spaced paragraphs** (gap via `.flow`), not first-line indents — never both
  (Latin, p.132).
- **Real punctuation** — curly quotes, em/en dashes, `×`/`÷`, prime marks for
  measurements. A content rule: enable a SmartyPants-style transform in your
  Markdown/Astro pipeline rather than hand-typing entities.
- **No faux bold/italic** — load the real weights/styles (woff2, `font-display:
  swap`, `preconnect`) or use a system stack. Variable fonts deliver the whole
  weight axis in one file.

## Emerging — guard with `@supports`

- `font-size-adjust: cap-height <n>` metric-matches the fallback font so swap
  doesn't shift layout — Baseline 2024. — https://developer.mozilla.org/en-US/docs/Web/CSS/font-size-adjust
- `text-box: trim-both cap alphabetic` trims half-leading for precise vertical
  alignment — **Limited availability in 2026; `@supports`-gate it.** — https://developer.mozilla.org/en-US/docs/Web/CSS/text-box-trim
- `cap`/`rcap` units size icons to cap height — newer, verify support.

## Accessibility floor (WCAG 2.1 AA)

- 1.4.4 Resize: text resizes to 200% without loss — use `rem`/`em`, not `px`,
  for type. — https://www.w3.org/WAI/WCAG21/Understanding/resize-text.html
- 1.4.12 Text spacing: must survive `line-height` ≥ 1.5, paragraph spacing ≥ 2×,
  letter ≥ 0.12×, word ≥ 0.16× font size — don't hard-cap line-height or clip
  text containers with `overflow: hidden`. — https://www.w3.org/WAI/WCAG21/Understanding/text-spacing.html

## Choosing & pairing typefaces (Latin)

- **Default to one typeface.** Add a second only when it earns its place.
- Choose the body face first, judged on the real content in a real browser.
- Pair on **clear contrast or clear uniformity — never in between**: match
  x-heights, pair by shared era/foundry, or take the safe bet of a superfamily
  that ships serif + sans.

## Loading typefaces

Default to a **system font stack** — zero network cost, no layout shift, no
licensing. Load a brand face only when it earns its place, and load it well.

### Self-hosted `@font-face`

```scss
@font-face {
  font-family: "Brand";
  src: url("/fonts/brand.woff2") format(woff2); // unquoted keyword is current
  font-weight: 400;
  font-style: normal;
  font-display: swap;        // show fallback now, swap when ready — never `block`
}

// Variable font: one file covers the whole weight axis
@font-face {
  font-family: "Brand";
  src: url("/fonts/brand-var.woff2") format(woff2) tech(variations);
  font-weight: 100 900;      // a range, not a single value
  font-style: normal;
  font-display: swap;
}
```

- woff2 only (Baseline since 2015); skip older formats.
- `format(woff2) tech(variations)` is current — `format('woff2-variations')` is
  the deprecated form. — https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/src
- `font-display: swap` (FOUT) is the default pick; `optional` when avoiding CLS
  matters more than using the brand face on first paint; never `block` (FOIT). —
  https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display

### Preload the critical font, preconnect a third-party origin

```html
<!-- self-hosted, render-critical face -->
<link rel="preload" href="/fonts/brand.woff2" as="font" type="font/woff2" crossorigin>
<!-- third-party file host (e.g. Google Fonts) -->
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
```

**`crossorigin` is required even for same-origin fonts** — fonts fetch in
anonymous-CORS mode, so a preload without it doesn't match the real request and
the font downloads twice. — https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel/preload · https://web.dev/articles/font-best-practices

### Match the fallback so the swap doesn't shift layout (CLS)

Simplest first:

```scss
// 1. font-size-adjust — scale the fallback so its cap-height matches the brand
//    face (use the brand font's actual cap-height ratio). Baseline 2024.
body { font-family: "Brand", Georgia, serif; font-size-adjust: cap-height 0.73; }
```
— https://developer.mozilla.org/en-US/docs/Web/CSS/font-size-adjust

```scss
// 2. A metric-matched fallback @font-face wrapping a local system font — most
//    precise. `size-adjust` is Baseline (2023); ascent/descent/line-gap-override
//    are Limited availability in 2026 → progressive enhancement. Generate the
//    numbers with a fallback-font calculator.
@font-face {
  font-family: "Brand fallback";
  src: local("Georgia");
  size-adjust: 95%;        // Baseline — tunes apparent size
  ascent-override: 105%;   // limited availability — enhancement only
  descent-override: 25%;
}
body { font-family: "Brand", "Brand fallback", serif; }
```
— https://web.dev/articles/css-size-adjust

### No faux styles

Load the real weights/styles, or suppress browser synthesis:

```scss
body { font-synthesis: none; } // no faux bold/italic — Baseline 2022
```
— https://developer.mozilla.org/en-US/docs/Web/CSS/font-synthesis

Variable fonts deliver the full weight axis in one file, so you rarely need
multiple weight files at all.
