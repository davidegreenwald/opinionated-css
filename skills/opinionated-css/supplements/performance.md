# CSS performance checklist

Harry Roberts (csswizardry.com) performance guidance, plus two adjacent web
platform rules he doesn't cover directly (flagged). Each item is one rule with a
primary-source citation. Apply alongside the authoring rules on any task
touching load performance, `<head>` markup, fonts, animation, or large pages.

Most of these are delivery/markup concerns, not authoring style — they affect
how the stylesheet is *served and referenced*, which is where CSS performance is
actually won or lost.

## Architecture & specificity

- **Order CSS low-to-high specificity** (resets → elements → objects →
  components → utilities) so any selector can override earlier ones without
  escalating specificity. This is what ITCSS layering buys — predictable cascade
  and even complexity. — https://csswizardry.com/2014/10/the-specificity-graph/
- **Prefer flat class selectors over long descendant chains** (`.nav-link`, not
  `#header nav ul li a`). The win is specificity hygiene, not match speed — raw
  selector performance is negligible on typical projects. "Flat" describes the
  *compiled* selector's specificity, not how you author it: nesting a child one level
  in SCSS source compiles to the same short chain (see SKILL.md rule 12). —
  https://csswizardry.com/2011/09/writing-efficient-css-selectors/

## Delivery & the network

**Who owns delivery depends on the build.** The rules below read as authoring
steps, but a bundler performs most of them. Apply each to the part you actually own.

| Build situation | `@import` elim / bundling | content-hash | `<link>` injection + `<head>` order |
|---|---|---|---|
| No build (standalone HTML) | author | author (manual) | author writes `<link>` |
| SCSS via CLI, no framework | `@use` (compile-time) | author / asset step | author writes `<link>` |
| Framework bundler (Astro/Vite/webpack/Next) | bundler | bundler | bundler/framework |

In a framework bundler your job is the config plus importing the entry once: the
tool eliminates `@import`, content-hashes the bundle, and injects the `<link>` in
order. Don't hand-author a `<link>` it already emits (double-load), and don't
retrofit hashing or `<head>` order the tool owns. The bullets below are the
hand-authored rules — they apply to the no-build and CLI situations.

- **Never use `@import` (in CSS or HTML); use `<link>`.** `@import` serializes
  downloads into sequential round trips on the critical path and breaks the
  preload scanner in some browsers. (SCSS `@use` is compile-time and unaffected —
  it produces one bundled stylesheet.) —
  https://csswizardry.com/2018/11/css-and-network-performance/
- **Get the `<head>` order right.** A browser won't execute an in-flight
  `<script>` while any CSS is still downloading, so place scripts that don't read
  computed styles *before* `<link rel="stylesheet">`. Audit with `ct.css`. —
  https://csswizardry.com/2018/11/css-and-network-performance/
- **Don't reflexively inline critical CSS.** It only helps when CSS is the
  measured render-blocking bottleneck, which it often isn't. On existing sites,
  content-hash the bundle and cache it hard rather than retrofitting critical
  CSS. — https://csswizardry.com/2022/09/critical-css-not-so-fast/
- **(HTTP/2) Consider per-component `<link>` placement.** Putting a stylesheet
  immediately before the component it styles makes a slow sheet block only
  subsequent content, not the whole page. HTTP/1.1 still wants one concatenated
  bundle. — https://csswizardry.com/2018/11/css-and-network-performance/
- **Cache hard and split by change frequency.** Serve content-hashed CSS with
  `Cache-Control: max-age=31536000, immutable` (only on fingerprinted URLs), and
  split bundles by how often they change (vendor/reset rarely → tokens/base
  occasionally → components often) so a component edit doesn't bust the stable
  layers. — https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching
- **Split by page scope too, not only change frequency.** A bundler that
  code-splits CSS per page emits per-page chunks over a shared base, so a
  single-page component (a gallery) doesn't ship on every route — the delivery
  payoff of ordering the components layer by page scope. Astro does this by
  default: each page gets its own chunk, CSS shared across pages is extracted to a
  shared chunk, and delivery is inline-vs-external by a 4 kB threshold
  (`build.inlineStylesheets: "auto"`). Vite's `build.cssCodeSplit` (default `true`)
  is the mechanism; `false` collapses all CSS into one file. —
  https://docs.astro.build/en/guides/styling/ ,
  https://vite.dev/config/build-options#build-csscodesplit
- **Warm the next page's CSS** with `<link rel="prefetch" href="…">` (no `as` —
  that's a preload concept) at idle priority; `<link rel="preconnect">` only for
  origins used in the first ~5s. Both are progressive enhancement (Safari
  doesn't do `prefetch`). — https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel

## Fonts (render-blocking & CLS)

- **Use `font-display: swap` + `preconnect` to the font origin; never
  `font-display: block`.** Reading in a fallback font beats reading nothing. —
  https://csswizardry.com/2020/05/the-fastest-google-fonts/
- **Don't block render on web fonts.** —
  https://csswizardry.com/2024/08/blocking-render-why-whould-you-do-that/
- **For strict CLS, prefer `font-display: optional`** so the swap never happens
  (at the cost of maybe not using the web font on first paint); or tune
  `@font-face` fallback metrics to minimize shift. —
  https://csswizardry.com/2020/05/the-fastest-google-fonts/

## Rendering & paint

- **Contain self-contained sections.** `contain: layout style paint` (shorthand
  `contain: content`) on cards, widgets, and panels lets the browser skip
  reflow/repaint outside the contained subtree. — https://developer.mozilla.org/en-US/docs/Web/CSS/contain
- **`content-visibility: auto` on long off-screen sections** lets the browser
  skip layout/paint of the subtree until it scrolls near. Always pair with
  `contain-intrinsic-size` to avoid scrollbar jank; beware JS that queries layout
  on a skipped subtree (it forces early render), and note Safari skips its
  content from find-in-page. —
  https://csswizardry.com/2026/04/what-is-css-containment-and-how-can-i-use-it/
- **Don't fade in LCP candidates.** Animating opacity on the
  largest-contentful-paint element pushes the LCP event back by the animation
  duration. — https://csswizardry.com/2022/03/optimising-largest-contentful-paint/
- **Audit an existing stylesheet for dead CSS and unused tokens** when you take it
  on — unused selectors, dead classes, and tokens nothing references compound as
  debt and mislead the next reader. Find candidates with static coverage (Chrome
  DevTools Coverage tab), then confirm a risky selector is truly dead with the
  tracking-image method below before deleting. — https://developer.chrome.com/docs/devtools/coverage
- **Confirm dead CSS before deleting** a selector for a removed feature: embed a
  tracking `background-image` in it and watch server logs for ~3 months; zero
  hits means it never rendered. Probe the selector that already exists (use the
  class hook — don't introduce an ID). — https://csswizardry.com/2018/01/finding-dead-css/

## Adjacent rules (web platform, not Harry Roberts primary)

These are real best practices but were not found as dedicated csswizardry.com
articles in research — cited to the platform sources instead.

- **Reserve space for media with `aspect-ratio` or explicit `width`/`height`** so
  the browser allocates layout before the resource loads, eliminating CLS. The
  scaffold's `.gallery-figure` uses this.
  [not a Harry Roberts primary source] — https://web.dev/articles/cls
- **Animate only `transform` and `opacity`** to stay on the compositor thread;
  animating layout (width, top, margin) or paint (background, box-shadow)
  properties forces main-thread work and drops frames. Roberts' LCP article
  confirms the cost on one metric but doesn't state the general rule.
  [general web platform consensus, not Harry Roberts primary] —
  https://developer.mozilla.org/en-US/docs/Web/Performance/CSS_JavaScript_animation_performance

## Images & bulk media (LCP + CLS)

Image-heavy pages (galleries, archives) live or die on two metrics. Apply all three:

- **Reserve space on every image.** Set HTML `width`/`height` attributes (the
  browser derives `aspect-ratio` from them) or CSS `aspect-ratio`, plus
  `img { inline-size: 100%; block-size: auto; }` so it scales without losing the
  reserved box. CLS scales with image count — one unsized tile near the top shifts
  everything below it. — https://web.dev/articles/optimize-cls
- **Lazy-load below-the-fold images** with `loading="lazy"`: the browser defers the
  fetch until they near the viewport, freeing bandwidth for above-fold resources. —
  https://web.dev/articles/browser-level-image-lazy-loading
- **Never lazy-load the LCP image** — the largest above-the-fold image, usually the
  first. web.dev: "Never lazy-load your LCP image… [it] will always lead to
  unnecessary resource load delay." Keep it eager (omit `loading`) and add
  `fetchpriority="high"` so its fetch starts at high priority instead of after
  layout — one documented case cut LCP 2.6s → 1.9s. Cap `fetchpriority="high"` at
  one or two images or it stops helping (Baseline 2024). For an `<img>` already in
  the HTML this is enough; add `<link rel="preload" fetchpriority="high"
  as="image">` only when the LCP image is a CSS background or injected by JS. —
  https://web.dev/articles/optimize-lcp , https://web.dev/articles/fetch-priority

## Saved sources

Full articles archived in the research KB:
`~/picard/docs/markdown/agent-research/css-performance/` and
`~/picard/docs/markdown/agent-research/web-vitals/`
