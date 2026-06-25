# Modern CSS

Intermediate/advanced features verified against MDN/spec. Most are Baseline and
safe to use directly; a few high-value ones are not yet Baseline (flagged inline
as *Limited availability* — `@supports`-gate them and ship a fallback). Each is
standalone — no framework, no machinery. Reach for these before JavaScript or
extra markup. When unsure about a feature's current support or syntax, check the
primary source rather than relying on recall.

## Specificity & selectors

- **`:where()` for base/reset rules** — always 0,0,0 specificity, so any later
  selector overrides it without escalation. Use it in `_elements.scss` for
  low-priority defaults; prefer it over `:is()`, which takes its most specific
  argument's weight. — https://developer.mozilla.org/en-US/docs/Web/CSS/:where
  ```scss
  :where(h1, h2, h3) { margin-block: 0; } // trivially overridable
  ```
- **`:has()` relational selector** — style a parent or earlier sibling by what it
  contains; replaces JS class-toggling for structural changes. Anchor to a
  scoped class, not `body`/`*` (broad anchors are costly on DOM mutation). Wrap
  in `:where(:has(…))` so unsupporting browsers skip rather than drop the block.
  Baseline 2023. — https://developer.mozilla.org/en-US/docs/Web/CSS/:has
  ```scss
  .card:has(figure) { grid-template-rows: auto 1fr; }
  ```
- **`@scope` for component-local styling and donut scoping** — scope rules to a
  subtree and optionally stop at an inner boundary. `@scope (.prose) to (.callout, figure)`
  styles bare tags inside `.prose` but **stops at** nested components — the one thing a
  parent-scoped tag rule (`.prose a`) can't express, since it leaks into any nested block.
  Proximity then breaks ties by DOM nearness, not just specificity. The class-scoping
  default (rule 12, Naming & scoping) still covers most single-author work; reach for
  `@scope` for the donut case, and in plain-CSS mode it gives component scoping with no
  build step — the native counterpart to Astro's scoped `<style>`. Baseline 2025 (newly
  available since Dec 2025): newly, not widely, so accept graceful fall-through (or
  `@supports`) on older Safari/iOS. — https://developer.mozilla.org/en-US/docs/Web/CSS/@scope
  ```css
  @scope (.prose) to (.callout) {
    a { text-decoration: underline; } /* prose links only; stops at .callout */
  }
  ```

## Color

- **`color-mix()` for tints/shades** — mix toward white/black in `oklch` (not
  `oklab` — oklch holds chroma through the ramp). Use this only when the base
  color is a **runtime** custom property; for static design tokens use SCSS
  `color.adjust()`/`mix()` at compile time so the output is a static literal.
  Baseline 2023. — https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/color-mix
  ```scss
  // static token → compile-time SCSS (needs `@use "sass:color"`), no runtime cost
  $color-accent-tint: color.mix(white, $color-accent, 60%);
  // runtime theme color → CSS color-mix()
  .themed { background: color-mix(in oklch, var(--brand) 60%, white); }
  ```
- **Relative color syntax for runtime ramps** — `oklch(from <color> L C H / A)`
  destructures a color's channels so one runtime custom property can seed a whole ramp:
  `oklch(from var(--brand) l c h / 0.5)` (same color, half alpha) or
  `oklch(from var(--brand) calc(l * 1.2) c h)` (a perceptually-even lighter step). Same
  rule as `color-mix()`: runtime values only — for static design tokens compute the ramp
  in SCSS at compile time. Work in `oklch` so steps stay even. Baseline 2024 (newly
  available since Sept 2024); Safari 18.0 shipped an older draft, so `@supports`-guard a
  fallback only if you must support it. —
  https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors/Relative_colors
  ```css
  :root { --brand: oklch(62% 0.19 256); }
  .btn        { background: var(--brand); }
  .btn:hover  { background: oklch(from var(--brand) calc(l * 0.9) c h); } // darker
  .btn-ghost  { background: oklch(from var(--brand) l c h / 0.12); }      // tinted
  ```

## Color scheme (dark mode)

The mechanism only — the *palette* is a design choice the skill informs but doesn't make.

- **`color-scheme: light dark` on `:root`** opts the page into both schemes and makes
  UA-rendered chrome — form controls, scrollbars, spellcheck underlines — adapt to the
  active scheme. Baseline 2022. — https://developer.mozilla.org/en-US/docs/Web/CSS/color-scheme
- **`light-dark(lightVal, darkVal)`** returns one of two values by the active scheme with
  no media query — the clean way to express dual-scheme token values. Requires
  `color-scheme` to be set. Baseline May 2024 (newly available). These are runtime values,
  so they live as `:root` custom properties, not SCSS `$vars`. —
  https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark
  ```css
  :root {
    color-scheme: light dark;
    --color-ink: light-dark(#333, #e6e6e6);
    --color-bg:  light-dark(#fff, #1a1a1a);
  }
  ```
- **`@media (prefers-color-scheme: dark)`** (Baseline 2020) for what `light-dark()` can't
  express — an image swap, a different shadow, a layout change. Prefer `light-dark()` for
  plain color values; reach for the media query only when more than a color changes. —
  https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme

## Form controls

- **`accent-color`** tints native checkboxes, radios, `range`, and `progress` with one
  declaration — no rebuilding the control. Broadly supported (Chrome/Firefox since 2021)
  but not yet formally Baseline (Safari full support landed late 2025); it falls back to
  the default accent where unsupported, so use it as progressive enhancement. —
  https://developer.mozilla.org/en-US/docs/Web/CSS/accent-color
- **Style validation with `:user-invalid`, not `:invalid`.** `:invalid` matches on page
  load and flags fields the user hasn't touched yet; `:user-invalid` matches only after
  the user has interacted and a submit was attempted — the difference between nagging and
  helping. Baseline 2023. — https://developer.mozilla.org/en-US/docs/Web/CSS/:user-invalid
- **Size custom or resized controls to the ≥24px target floor** (`./accessibility.md`);
  unmodified UA controls are exempt until you restyle them.

## Custom properties

- **`@property` for typed, animatable custom properties** — registers a `syntax`
  and `inherits`; an unregistered custom property animates *discretely* (flips at
  50%), a typed one interpolates smoothly. Baseline 2024 (newly available). —
  https://developer.mozilla.org/en-US/docs/Web/CSS/@property
  ```css
  @property --hue { syntax: "<angle>"; inherits: false; initial-value: 0deg; }
  ```

## Overlays & anchoring

- **CSS anchor positioning** tethers a popover, menu, or tooltip to its trigger with no
  JS positioning library: `anchor-name` on the trigger, then `position-anchor` + `anchor()`
  (or `position-area`) on the positioned element, and `@position-try` for flip/shift
  fallbacks when it would overflow. This is the native, HTML/CSS-first replacement for
  Floating UI / Popper, and it pairs directly with the `[popover]` / `<dialog>` elements in
  core rule 1. **Limited availability in 2026** — Chrome/Edge 125+ and Safari 26 shipped it,
  but Firefox only enabled it in 147 (Jan 2026), so Baseline still reports *Limited
  availability* as of mid-2026. Treat it as progressive enhancement:
  `@supports (anchor-name: --x)`, and ship a sensible static/centered fallback (or keep the
  JS positioner one release longer). —
  https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_anchor_positioning

## Motion

- **Gate motion on `prefers-reduced-motion`** — progressive enhancement: animate
  under `@media (prefers-reduced-motion: no-preference)`, so browsers default to
  no motion. Prefer per-element duration overrides to a universal `!important`
  backstop. This is an accessibility `@media`, not a layout breakpoint — a
  legitimate use. — https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion
- **Scroll-driven animations** (`animation-timeline: scroll()` / `view()`) — drive
  animation by scroll position with no JS. **Limited availability in 2026**
  (Chrome/Edge/Safari 26+; not Firefox stable) — `@supports`-gate and ship a
  static fallback. Declare `animation-timeline` after any `animation` shorthand,
  which resets it. — https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timeline
  ```css
  @supports (animation-timeline: scroll()) {
    .progress { animation: grow linear; animation-timeline: scroll(root block); }
  }
  ```
- **Animate overlay entry/exit with `@starting-style` + `transition-behavior: allow-discrete`**
  — the CSS-only way to transition a `[popover]` / `<dialog>` in and out and to animate
  `display`. `@starting-style` supplies the "from" values for the first paint (entry);
  `transition-behavior: allow-discrete` lets `display` and `overlay` flip at the end of the
  transition instead of instantly. Gate the motion under
  `@media (prefers-reduced-motion: no-preference)` like any animation. Baseline 2024 (since
  Aug 2024). — https://developer.mozilla.org/en-US/docs/Web/CSS/@starting-style
  ```css
  @media (prefers-reduced-motion: no-preference) {
    .menu { transition: opacity 0.2s, display 0.2s allow-discrete; }
    .menu:popover-open { opacity: 1; }
    @starting-style { .menu:popover-open { opacity: 0; } }
  }
  ```
- **View transitions** animate between states or pages. Same-document
  (`view-transition-name` + JS `document.startViewTransition()`) is Baseline 2025 (since
  Oct 2025). Cross-document (`@view-transition { navigation: auto; }` — the no-JS one a
  multi-page static site wants) is still **Limited availability** (no Firefox as of
  mid-2026), so it degrades to an ordinary navigation where unsupported — safe to add as
  progressive enhancement. A transition is motion: gate non-trivial ones on
  `prefers-reduced-motion`. — https://developer.mozilla.org/en-US/docs/Web/CSS/@view-transition

## Typography features

`text-wrap: balance`/`pretty`, `font-size-adjust`, and `text-box-trim` live in
`./typography.md` — read that for the full type system.

## Cascade layers — not adopted by default

`@layer` lets you set layer priority independent of source order, so low-layer
rules lose to high-layer ones even when more specific. It exists to tame CSS you
**can't reorder** — third-party / vendor stylesheets. This skill's boundary is
hand-written, single-author CSS with no external stylesheets in the cascade (see
the README), so `@use` file order already gives a complete, deterministic cascade
and `@layer` solves a problem we've defined out of scope. We **don't** adopt it
house-wide. For component-local isolation we reach for `@scope` (Baseline 2025)
instead — it scopes by subtree, not by global layer priority. Reach for `@layer`
only if a project deliberately crosses the boundary and pulls in third-party CSS
you can't out-specify; if you do, remember `!important` inverts the rule (an
important declaration in a *lower* layer wins). — https://developer.mozilla.org/en-US/docs/Web/CSS/@layer
