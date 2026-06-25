# Opinionated CSS

A Claude Code plugin that authors, reviews, and validates CSS and SCSS against one
opinionated house style — ITCSS-lite layering with the accessibility and performance
floors baked into the authoring step, so the failure modes are designed out before review
instead of re-derived each time.

The skill supplies the technical standards. Design and UX choices — palette, layout
intent, brand, content — stay with you; the skill realizes them and surfaces conflicts
(for example, a brand color that fails contrast) rather than deciding them.

## Install

```
/plugin marketplace add davidegreenwald/deg-marketplace
/plugin install opinionated-css@deg
```

Once installed, the skill activates automatically on CSS/SCSS work — `.css` / `.scss`
files, Astro `<style>` blocks, design tokens, resets, grid/flexbox layout, responsive CSS,
contrast/focus/target-size, CLS/LCP/render-blocking, and reviewing or validating a
stylesheet.

To invoke it by hand:

```
/opinionated-css:opinionated-css
```

To auto-enable it in a project without the interactive prompts, add to the project's
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "deg": {
      "source": { "source": "github", "repo": "davidegreenwald/deg-marketplace" }
    }
  },
  "enabledPlugins": {
    "opinionated-css@deg": true
  }
}
```

## What it does

Codifies one house style across four moments of the web-dev workflow:

- **Author** — ITCSS-lite layering (`settings → elements → objects → components`), a single
  token source, classes-only selectors, intrinsic (breakpoint-free) responsive layout, a
  fluid type scale, deliberate commenting. Two modes: plain CSS for standalone HTML, SCSS
  for Astro or any build step.
- **Accessibility** *(as you author)* — the CSS-achievable WCAG floors: contrast (including
  gradients), `:focus-visible`, target size, motion.
- **Performance** *(as you author)* — CLS/LCP, bulk-media loading, delivery, fonts,
  containment.
- **Verify / audit** — a tool-agnostic verification ladder and an auditing checklist for
  reviewing a stylesheet, yours or someone else's.

## The opinions

Each goal is a stance, not a suggestion:

- **Accessibility and performance are floors, not a later pass.** Contrast, focus, target
  size, reflow, CLS, and LCP are authoring rules and scaffold defaults. A tool-agnostic
  verification ladder confirms the floors hold even headless, because contrast is math.
- **Low specificity, predictable cascade.** ITCSS-lite layering, classes only, no IDs as
  styling hooks, no `!important`. The cascade is the `@use`/source order — deterministic
  because the style owns all of it.
- **Intrinsic-first responsive.** Layout reflows with no breakpoint by default
  (`auto-fit`/`minmax`/`clamp`/`aspect-ratio`/container queries). A `@media` query is the
  exception, legitimate only for a content-semantic threshold or art-direction, and it must
  say why in a comment.
- **One source of truth for tokens.** Every color, space, and type step is defined once; the
  rest of the sheet references tokens, never raw literals, and no dead tokens linger.
- **One ratio drives type and rhythm.** A single modular scale (default 1.5) governs the
  fluid type scale and the vertical spacing rhythm together.
- **Logical properties by default**, comments that explain the decision rather than the code,
  and **Baseline-gated modernity** — modern features are used freely once Baseline, and only
  behind `@supports` with a fallback before that.

## Boundaries and non-goals

The style is strong precisely because it draws hard lines:

- **Hand-written, single-author CSS only — no third-party stylesheets in the cascade.** This
  is the load-bearing boundary. Because the style authors and orders all the CSS, source
  order is a complete, deterministic cascade, which is why `@layer` is not adopted (it exists
  to tame CSS you can't reorder) and why component isolation uses `@scope` instead.
- **No CSS-in-JS, no utility-first frameworks (Tailwind), no BEM.** Objects own their
  properties; shared bases factor into mixins. This is right for small single-author sites
  and is *not* offered as universal advice for app-scale or multi-author design systems.
- **Design and UX decisions stay with you.** Palette, brand, layout intent, and content are
  out of scope — the skill supplies the technical standards that realize them.
- **Semantic HTML, ARIA, keyboard handlers, and alt text are a separate markup/a11y pass.**
  This skill covers only the WCAG criteria a stylesheet can satisfy; it routes real
  interactive widgets to the ARIA Authoring Practices Guide.

## Inspirations

The opinions are a synthesis of established, primary work:

- **ITCSS, the specificity graph, `shame.css`, and CSS delivery performance** — Harry Roberts
  (csswizardry.com).
- **Every Layout** — Heydon Pickering & Andy Bell. Intrinsic layout primitives.
- **Utopia** — Trys Mudford & James Gilyead. Fluid type and space via `clamp()`.
- **Better Web Typography for a Better Web** — Matej Latin. Size, line-height, and measure;
  one ratio.
- **The modern CSS reset lineage** — Andy Bell; `box-sizing: border-box` inheritance — Paul
  Irish.
- **Baseline, MDN, and web.dev** — the support-status spine.
- **WCAG 2.1 / 2.2 (W3C WAI)** — the accessibility success criteria a stylesheet can satisfy.

## License

MIT — see [LICENSE](LICENSE).
