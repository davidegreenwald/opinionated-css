# Accessibility (CSS-relevant)

Scope: the WCAG 2.1/2.2 success criteria a **stylesheet** can satisfy. Semantic
HTML, ARIA, keyboard handlers, alt text, and heading order are out of scope here
— they belong to a markup/a11y pass, not this CSS skill. The HTML/CSS-first rule
(SKILL.md core rule 1) already steers you toward native, accessible elements.

**Native element, not a CSS-only fake.** Use `<button>`, `<a>`, `<dialog>`,
`[popover]`, `<details>`. CSS-only interactive hacks (the checkbox hack, `:target`
tabs, a click-handler `<div>`) typically break keyboard operability and
screen-reader semantics — reach for JS + ARIA (the APG) when a pattern needs real
interaction. — https://www.w3.org/WAI/ARIA/apg/

## Contrast

- **Text contrast ≥ 4.5:1** (normal), **≥ 3:1** for large text (≥24px, or
  ≥18.66px bold) — WCAG 1.4.3 AA. `#333` on white passes; verify every accent and
  link color with a contrast checker. — https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html
- **On a gradient or image background, test at the lightest AND darkest point the
  text overlaps.** There's no single background color, so one flat foreground can
  fail at one end of the sweep — and swapping the text color may satisfy neither
  end. Fix the background (darken or constrain it, or add a scrim/overlay behind
  the text), not the text. Automated tools can't catch this: axe-core/Lighthouse
  skip contrast on gradient/image backgrounds (they can't resolve the effective
  background color), so a passing score is not a passing check. — https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html
- **When the WCAG floor conflicts with a brand color, the floor wins — and that's
  a brand decision to surface, not make silently.** Don't ship an inaccessible
  brand color, and don't quietly restyle the brand to pass. Flag the conflict to
  the owner and let them choose the fix (darken, scrim, or a new accent). — https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html
- **Non-text contrast ≥ 3:1** for UI component boundaries and states — input
  borders, focus rings, meaningful icons — WCAG 1.4.11 AA. The scaffold's 3px
  focus ring clears this on white. — https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html
- **`contrast-color()` automates the on-color pick** — returns whichever of `black` or
  `white` contrasts more with a given background, so a button or chip stays legible as its
  background token changes. Baseline 2026 — newly available since April 2026, so it's usable
  now, but *newly* not *widely*: `@supports (color: contrast-color(white))` and fall back to
  a hand-checked color for older Safari/Firefox. It only chooses black vs white, so it does
  **not** replace the contrast math above when a specific accent or brand pair must pass —
  keep computing the ratio there. — https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/contrast-color

## Layout & zoom

- **Reflow** — content works at 320 CSS px wide with no 2-D scrolling (≈400% zoom
  on 1280px) — WCAG 1.4.10 AA. The intrinsic, breakpoint-free layout delivers
  this by default; the failure mode is fixed `px` widths. — https://www.w3.org/WAI/WCAG21/Understanding/reflow.html
- **Resize text** to 200% without loss — `rem`/`em` for type, never `px`. WCAG
  1.4.4 AA — details in `./typography.md`. — https://www.w3.org/WAI/WCAG21/Understanding/resize-text.html
- **Text spacing** survives line-height 1.5 / paragraph 2× / letter 0.12× / word
  0.16× — don't hard-cap line-height or clip text with `overflow: hidden`. WCAG
  1.4.12 AA — details in `./typography.md`. — https://www.w3.org/WAI/WCAG21/Understanding/text-spacing.html

## Focus & targets

- **Focus visible** — `:focus-visible` ring; never bare `:focus { outline: none }`
  (core rule 8). WCAG 2.4.7 AA. — https://www.w3.org/WAI/WCAG21/Understanding/focus-visible.html
- **Hover affordances must mirror on focus.** Any state you reveal on `:hover` (an
  underline, colour, or shown element) must also appear on `:focus-visible` —
  pointer-only cues exclude keyboard and switch users. Pair the selectors:
  `a:hover, a:focus-visible { … }`. Relates to 1.4.1 Use of Color and 2.1.1
  Keyboard. — https://www.w3.org/WAI/WCAG21/Understanding/keyboard.html
- **Focus not obscured** — a sticky header must not fully cover the focused
  element; add `scroll-margin-block-start` equal to the sticky height on focusable
  anchors. WCAG 2.2 SC 2.4.11 AA. — https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html
- **Target size ≥ 24×24 CSS px** for interactive controls (spacing exceptions
  apply) — set `min-block-size`/`min-inline-size` or padding on small buttons and
  links. Native UA controls you haven't resized are exempt; the floor applies once
  you restyle or shrink them. WCAG 2.2 SC 2.5.8 AA. — https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- **24px is the floor (2.5.8 AA); 44×44 is enhanced (2.5.5 AAA) — don't ship 44px as
  the default.** Check whether existing content already clears 24px before adding a
  `min-block-size`: an icon or padded label already ≥24px needs none, and forcing a
  min-size larger than the content (e.g. 44px on a ~40px icon link) inflates layout
  for no accessibility gain — a regression, not a win. — https://www.w3.org/WAI/WCAG21/Understanding/target-size-enhanced.html

## Motion

- **Respect `prefers-reduced-motion`** — gate non-essential animation; details in
  `./modern-css.md`. WCAG 2.2.2 (Pause, Stop, Hide) and 2.3.3. — https://www.w3.org/WAI/WCAG21/Understanding/animation-from-interactions.html

## Content on hover or focus

- Tooltips/popovers shown on hover or focus must be **dismissable** (Esc),
  **hoverable** (the pointer can move onto them), and **persistent** (don't
  auto-vanish) — WCAG 1.4.13 AA. Native `[popover]` + `:popover-open` and
  `<details>` give this without JS. — https://www.w3.org/WAI/WCAG21/Understanding/content-on-hover-or-focus.html
