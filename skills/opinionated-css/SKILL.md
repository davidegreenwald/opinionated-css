---
name: opinionated-css
description: Author, review, and validate CSS and SCSS with an opinionated ITCSS-style framework with accessibility and performance. Proactively use for all .css, .scss and stylesheet work.
last_updated: 2026-06-22
---

# Opinionated CSS

A production-ready CSS/SCSS house style with the accessibility and performance
floors baked in: ITCSS-lite layering, low specificity, intrinsic-responsive layout,
one token source, deliberately commented — CSS that's correct by construction, not
just consistent.

## Scope — one house style, four workflow moments

Use it for **authoring** (write to the house style) and **auditing** (review a
stylesheet against these floors); coverage is meant to be enough for both. The skill
supplies the technical standards — DESIGN and UX choices (palette, layout intent,
brand, content) stay with the user/agent.

| Moment | What you get | Lives in |
|---|---|---|
| **Author** | ITCSS-lite layering, tokens, naming, intrinsic responsive, type scale | core rules + `scaffold.md`, `typography.md`, `modern-css.md` |
| **Accessibility** *(as you author)* | CSS-achievable WCAG floors — contrast, focus, target size, motion | rule 11 → `accessibility.md` |
| **Performance** *(as you author)* | CLS/LCP, delivery, fonts, containment, bulk media | `performance.md` |
| **Verify / audit** | tool-agnostic checks that the floors actually hold | Verification section |

**Out of scope:** elaborate or experimental layout (CSS masonry, art-directed
multi-grid) — a per-project choice; check current Baseline and prototype in the
project. Semantic HTML, ARIA, keyboard handlers, alt text — a markup/a11y pass (see
`./supplements/accessibility.md`). DESIGN/UX decisions — the skill informs them but
doesn't make them.

## Pick the mode first

| | Plain CSS | SCSS |
|---|---|---|
| **When** | Standalone HTML, simple sites, no build step | Astro and anything with a build step (default here) |
| **Tokens** | CSS custom properties in `:root` | SCSS `$variables`; custom props only for runtime theming/JS |
| **Layers** | Four sections in one file (comment headers) or separate files joined by `<link>` order | Four `_partials` via `@use` |
| **Nesting** | Native CSS nesting only where browser support is safe, else flat | Nest a block's own children inside it; ≤ 3 levels deep, prefer 1–2 |

Everything below is identical across both modes. Reach for SCSS when a build
step already exists; plain CSS when hand-authoring HTML with no toolchain.

**Delivery branches on the build, not the syntax.** Bundling, content-hashing, and
`<link>` injection are owned by a framework bundler when there is one, and by the
author when there isn't — see the delivery-ownership table in
`./supplements/performance.md`.

## Layer order (ITCSS-lite)

Four layers, low specificity to high. Cascade order = this order. Mixins (the
ITCSS "tools" layer) live at the top of `_objects.scss`, next to where they're
used — no separate file. Add `_shame.scss` (last) only when you have a documented
hack to isolate.

```scss
// style.scss — SCSS entry
@use "settings";   // 1. tokens + type system: color, space, scale. No output CSS.
@use "elements";   // 2. bare tags: reset + thin baseline, each tag once
@use "objects";    // 3. mixins + reusable layout primitives: .wrap, .flow, .grid
@use "components";  // 4. named UI: .site-header, .gallery-figure
```

Plain-CSS equivalent: same four sections, in one stylesheet under `/* ==== */`
headers, or separate files linked in this order.

**`@use` sets the cascade, not `@layer`.** `@use` is a Sass build-time include
that stitches partials in this order, so later layers win ties. The native CSS
`@layer` feature (priority independent of source order) exists to tame vendor CSS
you can't reorder — we don't have that problem, so we don't adopt it. See
`./supplements/modern-css.md` if a project ever needs it.

**Order the components layer by page scope:** **base** (every/many pages — header,
footer, back-to-top, embeds) before **page-specific** (one/few pages — a gallery),
comment-separated. Same layer and specificity, so this is organization, not cascade
— but it's the seam a bundler splits along (shared base + per-page bundles): small
sites ship one bundle, larger ones split as they grow. See
`./supplements/performance.md`.

## Core rules

1. **Native element first; JavaScript when the interaction needs it.** Reach for
   the right native element before reinventing it — `<button>` for actions, `<a>`
   for navigation, `<details>` for disclosure, `<dialog>`/`[popover]` for modals,
   `<select>`/`<input>` for forms — then CSS for presentation and simple state
   (`:has()`, `:focus-visible`, `position: sticky`, scroll-driven animations,
   container queries, `:user-invalid`). This is "HTML/CSS first," **not** "avoid
   JS": JavaScript is *required* for focus management, ARIA state, and
   screen-reader announcements, and a proper JS+ARIA widget beats a CSS-only one.
   Anti-patterns: a `<div>`/`<span>` with a click handler instead of `<button>`;
   the checkbox-hack nav or `:target` tabs, which break keyboard and SR semantics.
   When a widget needs real interaction, follow the ARIA Authoring Practices Guide
   (https://www.w3.org/WAI/ARIA/apg/) — don't force it into CSS.
2. **Classes only, and no `!important`.** No IDs as styling hooks (IDs spike
   specificity and can't repeat) — though an id used purely as a `#fragment`
   scroll/navigation target is fine: it carries no style declarations and spikes no
   specificity. The anti-pattern is an id with CSS rules attached. No `!important`
   in authored CSS — it escalates a specificity war the next override must escalate
   again; the fix is lowering the specificity you're fighting (for vendor CSS you
   genuinely can't out-specify, reach for `@layer` — see
   `./supplements/modern-css.md`). Most styling lives in component classes and
   parent-scoped blocks, not bare tags.
3. **kebab-case, no prefixes, no BEM, no underscores.** Name for the thing:
   `.site-header`, `.gallery-grid`, `.writing-clip`.
4. **Strongly avoid utility CSS; objects own their properties.** Don't build
   `.generic-footer` + `.padding-10` — if `.special-footer` needs more padding,
   put it on `.special-footer`. Simple sites have a handful of components and
   should rarely need a utility at all. When several objects share a base, factor
   it into a **mixin** (next rule), not a utility class.
5. **Mixins for shared base, then add specifics.** `@include` a mixin for the
   common properties, then write the object's own declarations after. The
   duplication a mixin emits is performance-irrelevant — gzip/brotli collapse
   repeated declarations — so prefer mixins over `@extend`, which can reorder
   selectors unexpectedly.
6. **Tokens in `settings` only.** Every color, space, and type-step is defined
   once there; the rest of the sheet references tokens, never raw literals.
7. **Logical properties by default.** `margin-inline`, `padding-block`,
   `inline-size`, `max-inline-size`, `inset-inline-start` — physical properties
   only when the layout is deliberately tied to a physical direction.
8. **Never kill focus; mirror hover on focus.** No bare `:focus { outline: none }` —
   use `:focus-visible` for the keyboard ring and `:focus:not(:focus-visible)` to
   drop the pointer ring. Any cue you reveal on `:hover` (an underline, a colour
   shift) must also appear on `:focus-visible`, so keyboard users get the same
   affordance: pair the selectors — `a:hover, a:focus-visible { … }`. Never convey
   state by hover alone.
9. **Selector intent.** The rightmost selector names what you mean: `.main-nav`,
   not `.header ul` (which captures any future `ul`).
10. **Intrinsic-first responsive.** Default to layout that reflows with no
    breakpoint. A `@media` breakpoint is legitimate only when the variable that
    changes is **content-semantic** — reading measure-per-pane, or a semantic
    regrouping of sections — not **space-availability** (more room for columns),
    which `auto-fit`/`minmax` already handle with no breakpoint. Comment the
    content reason ("two panes can't each hold a readable measure below 48rem"),
    not the mechanical one ("needed two columns"). Use `@container` when the
    trigger is a layout slot's width, not the viewport. See Responsive toolbox.
11. **Meet the CSS-achievable WCAG floors** — contrast, resize, text spacing,
    focus visibility, reduced motion, target size. See
    `./supplements/accessibility.md`.
12. **Nest tags under their class; never a class under a class.** Author every
    class FLAT at root (specificity 0,1,0). Inside it, nest its own tag/pseudo
    children — `.footer-nav { a { … } img { … } }`, not `.footer-nav a { … }` +
    `.footer-nav img { … }` (both compile identically; the nested form co-locates and
    reads better). But never nest one class inside another, by SCSS nesting OR a
    `.a .b` descendant string: `.site-header { a { … } }` is right; `.site-header {
    .site-logo { … } }` is wrong — pull `.site-logo` out to its own root block.
    Nesting a class couples the two blocks and inflates specificity (`.site-header
    .site-logo` is 0,2,0; `.site-footer .footer-nav a` is 0,3,0). "Flat" means a
    shallow *compiled* selector, not flat source: cap nesting at ≤ 3 levels, prefer
    1–2, never author a long descendant chain (SCSS — plain CSS may stay flat per the
    mode table).
13. **When in doubt, check the primary docs** (MDN, the W3C spec, caniuse) for
    current syntax and browser support — don't ship from recall.

## Naming & scoping

| Pattern | Use for | Example |
|---|---|---|
| Component class | A named UI block | `.gallery-grid { … }` |
| Layout object class | Reusable structure | `.wrap { max-inline-size: 60rem; margin-inline: auto; }` |
| Parent-scoped tag | Contextual element styling without a class per node | `.writing-clip a:hover { … }` |

Default to styling tags *scoped under a parent class* (`.prose p`, `.prose a`)
rather than a class on every element or a global bare-tag rule. In SCSS, author
these as one nested block — `.prose { p { … } a { … } }` — which compiles to exactly
those selectors (rule 12); the flat notation here names the compiled result, not the
source.

Layout objects (`.wrap`, `.flow`, `.grid`, `.prose`) each own one structural
responsibility — these are encouraged. A *utility* maps to a single property
value (`.padding-10`, `.bg-primary`) — that's what rule 4 steers away from. An
object is a pattern; a utility is a property.

## Token policy

- **SCSS mode:** `$color-ink`, `$space-medium`, `$step-0`. Compile to static literals
  — no runtime resolution, smaller output. This is the default.
- **Promote to a CSS custom property** only when a value must change at runtime:
  dark mode, theme switching, JS-driven values. Then it lives as `--color-ink`
  in `:root` and SCSS can fall back to it. Dark-mode values use `color-scheme` +
  `light-dark()` — see `./supplements/modern-css.md`.
- **Plain-CSS mode:** custom properties in `:root` are the only option (no
  compiler to resolve `$vars`).
- **Name tokens in full words, not abbreviations** — `$space-medium`, not
  `$space-m`. The canonical spacing scale is `$space-x-small`, `$space-small`,
  `$space-medium`, `$space-large`, `$space-x-large` (extend with `$space-2x-large`,
  never `$space-xs`/`-m`/`-xl`). Scale indices stay numeric (`$step-0`, `$step-1`);
  standard unit abbreviations (`min`/`max`/`vw`) are fine.
- **No dead tokens.** A token exists for a value the sheet uses. A catalogued brand
  color that no rule references gets no token — minting one implies a value matters
  when nothing reads it. Same instinct as dead CSS (`./supplements/performance.md`).

## Responsive toolbox (use before reaching for `@media`)

| Technique | Use when |
|---|---|
| `grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr))` | A grid should add/drop columns as width allows, no breakpoint |
| `clamp(min, preferred-vw, max)` | Fluid type and spacing across all widths |
| `min()` / `max()` | Cap or floor a value against the viewport |
| `aspect-ratio` | Lock media/box proportions, prevents layout shift |
| `flex-wrap` + `flex-basis` | Rows that wrap intrinsically |
| `@container` (+ `container-type`) | A component should respond to *its own* width, not the viewport |
| `cqi` units (inside a container) | Type/space that scales to the container's inline size; pair with `clamp()`. Prefer `cqi` over `cqw` (logical axis) |
| `svh` / `dvh` | Mobile full-height sections — `svh` for static heroes, `dvh` to track browser chrome. Give a `vh` fallback line |
| `subgrid` | Align a child grid's tracks to its parent's, no markup change |
| `@media` | Art-direction (e.g. background-image swap) **or** a content-semantic threshold like measure-per-pane — not space-availability. Comment the content reason. |

```scss
// Reflows 1→N columns with NO breakpoint
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: $space-medium;
}
```

**Flex/grid items overflow by default.** A flex *or* grid item's automatic minimum
size is its `min-content`, not `0` (`min-width`/`min-inline-size` computes to `auto`),
so it won't shrink below its content — a long word, a `<pre>`, or a wide media child
blows out the track and forces horizontal scroll. Fix: `min-width: 0` on the item (the
robustly-documented spelling; `min-inline-size: 0` is the logical equivalent), or
`minmax(0, 1fr)` on a grid column. `overflow: hidden`/`auto` also resets the minimum but
turns the item into a scroll container (side effects). —
https://developer.mozilla.org/en-US/docs/Web/CSS/min-width

**Gallery tiles — crop or keep ratio.** Uniform tiles use one `aspect-ratio` +
`object-fit: cover` (tiles match; images crop); mixed-orientation/natural-aspect
tiles keep each image's own ratio so nothing is sliced. Both recipes — plus a
row-span featured tile — are in the scaffold. `grid-auto-flow: dense` packs gaps
but reorders tiles away from DOM and reading order (WCAG 1.3.2 Meaningful
Sequence), so use it sparingly. —
https://developer.mozilla.org/en-US/docs/Web/CSS/grid-auto-flow

**Embeds (iframe).** Fixed-ratio (video): `aspect-ratio` on the iframe **with
`block-size: auto`** — the auto dimension is required, or the ratio is ignored on a
replaced element. Fixed-height (audio players): reserve a fixed `min-block-size`
instead — no ratio, and they'd grow as they widen. Migrate inline iframe
`width`/`height`/`border` into the class; `embed()` mixin in the scaffold objects. —
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_sizing/Understanding_aspect-ratio

- **One ratio drives type and spacing.** Default **1.5** (Perfect Fifth); it
  equals the body `line-height`, so the type scale and vertical rhythm share one
  number.
- **Fluid scale, no breakpoints.** Each type step is a `clamp()` interpolated
  across the viewport (Utopia formula), computed at build time in SCSS so output
  is static. Keep a `rem` term in every `clamp()` (200% zoom — WCAG 1.4.4).
- **Rhythm via a scoped flow object.** `.flow > * + * { margin-block-start:
  $space-medium }` spaces the gaps between siblings; never the bare global `* + *`.
  More space above headings than below.
- **Measure.** `max-inline-size: 66ch` on prose containers (range 45–75).
- **Body** `line-height: 1.5`, **headings** `1.1` (the scaffold loosens the
  smallest heading to `1.2`); `text-wrap: balance` on headings, `pretty` on body;
  `color: #333`, not black.
- Full system, units, micro-typography, and typeface pairing →
  `./supplements/typography.md`.

## Reset folds into elements — declare each tag once

No standalone reset file. `_elements.scss` declares each bare tag a single time,
combining reset and thin baseline, comment-separated. Keep it minimal; real
styling belongs in objects/components.

```scss
// _elements.scss
@use "settings" as *; // any partial reading tokens must @use settings

*,
*::before,
*::after {
  box-sizing: border-box; // inherited border-box model — paulirish.com/2012/box-sizing-border-box-ftw/
}

body {
  margin: 0;                          // reset
  font-family: $font-body;            // baseline
  font-size: $step-0;
  line-height: 1.5;                   // unitless — WCAG 1.4.12
  color: $color-ink;
}

a {
  color: inherit;              // reset — link colour set per context in components
  text-decoration: underline;  // in-content/prose links stay distinguishable (WCAG 1.4.1).
                               // Navigation + wordmark links opt OUT (their context
                               // already signals them) and reveal the underline on
                               // hover/focus — see the `nav-link` mixin in objects.
                               // Carve-out is by link ROLE, not location: nav bar,
                               // wordmark, back-to-top, in-page jump nav, icon links
                               // all opt out — audit every link; underline is prose-only.
}

// Fluid media — per element for readability; gzip collapses the repetition.
img     { max-inline-size: 100%; block-size: auto; display: block; }
picture { max-inline-size: 100%; block-size: auto; display: block; }
svg     { max-inline-size: 100%; block-size: auto; display: block; }
video   { max-inline-size: 100%; block-size: auto; display: block; }
```

## Comments & style

- Section headers in the existing house format:
  `// Components ==================================================================`
- Comment the *why* (decision, gotcha, source URL), not the *what*.
- Justify every `@media` inline.
- Cite non-obvious patterns with a source URL comment.
- Prefer per-selector rules over a grouped selector list when several elements or
  classes share a block — readability beats brevity; gzip collapses the duplication
  (same rationale as mixins, rule 5). Write `.projects { … }` + `.resume { … }` as
  two blocks, not `.projects, .resume { … }`. Exception: a single conceptual group
  like `*, *::before, *::after` (box-sizing) stays together.

## Supplements

### Scaffold → `./supplements/scaffold.md`
**What:** Full copy-paste starter — parallel SCSS and plain-CSS versions of all
four layers (`settings` with the fluid type system, `elements`, `objects` with
mixins + `.flow`/`.prose`, `components`) plus the entry and `_shame.scss`.
**Key concepts:** `@use` entry order, fluid `clamp()` scale via the `fluid()`
function, reset-in-elements, mixins, the scoped flow object, intrinsic grid.
**When to read:** Starting a new stylesheet or site, or when you need the
complete file contents rather than the rules.

### Typography → `./supplements/typography.md`
**What:** The full type system — modular scale, fluid `clamp()`, vertical rhythm,
measure, micro-typography, units, accessibility, typeface pairing.
**Key concepts:** the equilateral triangle, one ratio (1.5), `ch` measure,
unitless line-height, `text-wrap`, WCAG 1.4.4/1.4.12.
**When to read:** Any task setting type, scale, spacing rhythm, or line length.

### Modern CSS → `./supplements/modern-css.md`
**What:** Verified intermediate/advanced features — Baseline ones to use freely, plus a
few high-value not-yet-Baseline ones (anchor positioning, cross-document view transitions,
scroll-driven animations) flagged for `@supports` gating. Each standalone, no framework.
**Key concepts:** `:where()`/`:has()`, `@scope` (donut scoping), `color-mix()` + relative
color syntax (oklch), `color-scheme` + `light-dark()` dark mode, `accent-color`/`:user-invalid`
form controls, `@property`, CSS anchor positioning, `prefers-reduced-motion`, scroll-driven
animations, view transitions, `@starting-style` + `allow-discrete`, why `@layer` is not adopted.
**When to read:** Reaching for a modern selector, scoping, color, dark-mode, form-control,
overlay/anchor, or motion feature, or deciding whether `@layer` is warranted.

### Accessibility → `./supplements/accessibility.md`
**What:** The CSS-achievable WCAG 2.1/2.2 criteria — contrast, reflow, resize,
text spacing, focus, target size, motion, hover/focus content.
**Key concepts:** 4.5:1 contrast, 320px reflow, `:focus-visible`, 24px targets,
`prefers-reduced-motion`; semantic HTML/ARIA are out of scope.
**When to read:** Choosing colors, focus styles, or control sizing, or checking a
layout against accessibility floors.

### Performance → `./supplements/performance.md`
**What:** Harry Roberts (csswizardry.com) CSS performance checklist plus delivery
rules, each a one-line rule with a primary-source citation.
**Key concepts:** specificity cost, render-blocking CSS, `<head>` order, font
loading, CLS, LCP + bulk-media loading (lazy / `fetchpriority`), containment,
caching/prefetch, `content-visibility`, dead-CSS audit.
**When to read:** Any task touching load performance, `<head>` markup, fonts,
animation, caching, images, or large pages.

## Auditing a stylesheet

Reviewing a sheet you didn't write, or your own before shipping. Scan for house-style
and floor violations — each maps to a rule above:

- **Specificity:** ID styling hooks and `!important` (rule 2), nesting > 3, long
  descendant chains, descendants repeated as flat strings (`.x a` + `.x img`) where a
  nested block belongs, any class nested inside another class — by SCSS nesting or a
  `.a .b` string — instead of flattened to root (rule 12), a rightmost bare tag that
  over-captures (rule 9). Grep the compiled CSS for a class descended from a class —
  `\.[a-z][\w-]* \.[a-z][\w-]*` (letter-start skips shorthand values like
  `.25rem .75rem`); every hit is a flatten candidate.
- **DRY misuse:** a grouped multi-class selector sharing one declaration block
  (`.projects, .resume { … }`) — split into per-class blocks; gzip collapses the
  duplication (Comments & style).
- **Tokens:** hard-coded colors/spaces/sizes instead of tokens (rule 6); abbreviated
  token names (`$space-m`, `$space-xl`) instead of the full-word scale (token policy);
  dead tokens nothing references (token policy).
- **Utilities:** single-property utility classes where an object/mixin belongs (rule 4).
- **A11y floors:** killed focus (`outline: none` with no `:focus-visible`), hover-only
  affordances, contrast (compute it, incl. gradients — `accessibility.md`), < 24px targets.
- **Performance:** unsized images/embeds, a lazy-loaded LCP image, `@import`,
  render-blocking missteps, dead CSS (`performance.md`).
- **Layout fragility:** fixed `px` widths that break reflow (rule 10), `height: 100vh`
  on the body, flex/grid items that can't shrink (no `min-inline-size: 0`) and overflow.

Confirm findings with the Verification tiers below; rank by user / a11y / performance
impact, not by count.

## Verification

Two layers. The first needs no browser or tooling and is always possible — even
headless; do it every time. The second confirms in a renderer when one is available.
Name the check, not a product — tools below are interchangeable examples.

**Tier 1 — static / computed (always; no browser required)**
- Scaffold compiles/parses: `sass` over the partials → no errors, `$vars` resolved
  to literals; plain CSS parses (`stylelint` or a browser load).
- Grep the authored output: no IDs as styling hooks, no utility classes, no
  un-commented `@media`.
- **Contrast is math, not a tool.** Compute the WCAG ratio from the two colors
  (relative-luminance formula); for a gradient/image, compute at the lightest AND
  darkest point the text overlaps — exactly the check automated audits skip. —
  https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html
- **Focus isn't killed:** grep for a bare `:focus { outline: none }` (none allowed);
  confirm a `:focus-visible` ring is defined.
- **Space is reserved:** every `img`/media/embed has a reserved box (`aspect-ratio`
  or width/height) — structural CLS prevention you confirm by reading the CSS.
- **Target size:** reason ≥24px from the box (min-size/padding) on small controls.

**Tier 2 — rendered (when a renderer is available; any browser, any tools)**
- Confirm on the output **as it's actually served**, not a dev server that injects
  CSS via JavaScript — those paint unstyled first and report a CLS production never
  shows (e.g. a built site's `preview`/static output, not its `dev` server).
- Tab through to confirm focus rings appear; measure CLS/LCP with whatever you have
  — a browser performance panel, a `PerformanceObserver` snippet, Lighthouse,
  WebPageTest — interchangeable.
- **Don't trust a single automated score.** A perfect audit can hide a real failure:
  it skips contrast on gradient/image backgrounds, can't see `:focus-visible`
  presence, and misses target size. Cross-check against Tier 1.
