# Color palettes in CSS

Use this reference when selecting or substantially evolving a UI palette. Keep local fixes local when the existing system already serves the design.

Julia Evans's [Links to CSS colour palettes](https://jvns.ca/blog/2026/05/04/css-colour-palettes/) (May 4, 2026) highlights the convenience of authored shade scales in vanilla CSS and names uchū, Flexoki, and Reasonable Colors as personal favorites. Her framework choice and palette preferences are context, not requirements for other projects. The workflow below is an operational synthesis, supplemented by the palettes' primary documentation and CSS references; it is not a method prescribed by the article.

## Choose a system that serves the direction

Inspect existing brand colors, token definitions, themes, and component states first. Identify what needs improvement: character, missing shade steps, inconsistent meanings, unreadable pairings, or awkward theme mappings. Retain successful choices and evolve the system to solve the actual problem.

For a new direction, choose a palette for its visual character and useful range. Compare candidates on the same representative surface, text, action, and status treatment when the choice is uncertain. Swatches alone cannot show how a page feels or whether its controls read clearly. Use as many color families as the composition needs; importing a full palette does not require displaying every hue.

| Starting point | Useful fit | Important limits |
| --- | --- | --- |
| [uchū](https://uchu.style/) · [CSS](https://code.webb.page/nevercease/uchu.git/tree/dist/uchu.css) | Expressive OKLCH shade families for a colorful direction. | Raw colors do not supply a complete UI theme. The [FAQ](https://code.webb.page/nevercease/uchu.git/about/documentation/FAQ.md) says dark mode was not implemented; author and verify theme mappings. Inspect neutral endpoints rather than assuming the highest gray number is dark ink. |
| [Flexoki](https://stephango.com/flexoki) | Warm paper and ink character, especially for reading and writing interfaces; authored light/dark roles. | Its extended accents span 50–950. Use those authored accent steps instead of deriving them with opacity, which loses the intended pigment effect. Its syntax-text recommendations are not blanket guarantees for UI labels or every background. |
| [Reasonable Colors](https://www.reasonable.work/colors/) | Six-step families with documented contrast relationships, useful for predictable pair selection across hues. | Its shade-gap contract applies to the supplied colors, not arbitrary ramps or altered/transparent colors. See below. |
| [Radix Colors](https://www.radix-ui.com/colors/docs/palette-composition/understanding-the-scale) | UI scales with steps assigned to backgrounds, states, borders, solid fills, and text. | Steps 1–2 serve backgrounds, 3–5 component fills, 6–8 borders, 9–10 solid fills, and 11–12 text. Sky, Mint, Lime, Yellow, and Amber solid fills need dark foregrounds. Documented APCA claims do not establish WCAG 2 contrast ratios. |

These are starting options, not a ranking or a mandatory aesthetic. Existing Tailwind, brand, platform, or other authored palettes remain valid. Palette reuse does not require installing its parent component framework or migrating away from the current one.

## Give colors stable meanings

Separate **primitives** (a palette's named shade values) from **semantic tokens** (what the UI means by a color). Components should normally consume role names such as `--canvas`, `--surface`, `--text`, `--text-muted`, `--border-control`, `--action`, `--on-action`, `--focus-ring`, and paired status foreground/background tokens. Fit the project's existing naming system; do not create parallel aliases without a purpose.

Define the pairings as well as individual colors. Action text belongs to its action fill; status text belongs to its status surface; muted text must remain readable on the surfaces where it appears. Provide hover, pressed, selected, and focus mappings for the components in scope. Avoid reducing an entire control's opacity to manufacture a state, since that also changes text and cue contrast.

For example, after loading a local copy of the supplied Reasonable Colors CSS, these aliases demonstrate independent theme decisions:

```css
:root {
  --canvas: var(--color-gray-1);
  --text: var(--color-gray-6);
  --text-muted: var(--color-gray-4);
  --action: var(--color-blue-5);
  --on-action: var(--color-gray-1);
}

[data-theme="dark"] {
  --canvas: var(--color-gray-6);
  --text: var(--color-gray-1);
  --text-muted: var(--color-gray-2);
  --action: var(--color-blue-2);
  --on-action: var(--color-gray-6);
}

.primary-action {
  color: var(--on-action);
  background-color: var(--action);
}
```

This illustrates aliasing, not a complete theme or component. Add surfaces and states as needed and check their consumers. Use the app's existing theme selector and preference behavior; a palette change does not require adding a new theme switch. Author dark mode separately rather than mechanically reversing numbers. Check hierarchy and visual weight as well as readability.

Keep the palette available through the project's normal asset approach. A small local CSS subset or an existing package can both work; verify actual variable names and package exports before using them. Preserve source/version provenance and applicable license notices when copying CSS. Avoid introducing a runtime CDN dependency merely to obtain color values.

## Understand shade contracts and verify real pairs

Reasonable Colors documents these minimum ratios, including across its supplied hue families and grays:

| Difference between shade numbers | Minimum contrast ratio |
| --- | --- |
| 2 | 3:1 |
| 3 | 4.5:1 |
| 4 | 7:1 |

For example, shade 2 against shade 5 has a documented minimum of 4.5:1. Do not transfer that rule to Tailwind, uchū, Flexoki, Radix, or generated colors. Changing alpha, mixing colors, changing values, or placing them over different backgrounds requires checking the final combination. Do not assume a larger shade index always means a darker color across systems or modes.

Use [accessibility.md](accessibility.md) for exact thresholds and exceptions. Measure the actual text/background and required control/state cues in the rendered UI, including secondary text, placeholders, labels on solid fills, and text on tinted surfaces. Choose `--on-action` from the fill's actual contrast needs; white text is not automatically readable on a saturated color.

For gradients, imagery, or transparency, inspect the least favorable background behind the relevant content and account for compositing. Keep meaningful status understandable through labels, icons, patterns, or other cues as well as hue. Color-vision simulations can expose ambiguity, but do not replace contrast measurement or establish accessibility conformance.

## Generate shades when a custom ramp is useful

Use a generator when a required brand hue or missing range makes an authored palette unsuitable, or when exploration is part of the brief. The article's [Harmonizer](https://harmonizer.evilmartians.com/) and [tints.dev](https://www.tints.dev/) links are optional tools, not required dependencies. Review their output in context before adopting it.

The linked [Generative colors with CSS](https://gomakethings.com/articles/generative-colors-with-css/) demonstrates deriving a ramp from a seed with relative OKLCH. Tune lightness and chroma together: very light and very dark steps often need lower chroma. Preserve hue relationships where they serve the design and optically adjust stops when a purely numerical ramp looks poor. A generator saves iteration; it does not replace judgment.

In [CSS OKLCH](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/oklch), `L` describes perceptual lightness, `C` chroma, and `H` hue. `L` is not WCAG relative luminance, and equal lightness gaps do not guarantee a contrast ratio. Chroma is not HSL saturation: `0.4` is CSS's `100%` chroma reference, not a universal display maximum. Available gamut depends on lightness and hue; inspect browser gamut mapping and reduce chroma when needed.

If the supported browsers need fallbacks, keep static colors outside a feature query and gate modern **custom-property definitions**, since untyped properties can accept unsupported color syntax that fails only when used:

```css
:root {
  --brand-seed: #205ea6;
  --brand-soft: #e8eef6;
}

@supports (color: oklch(from red 95% calc(c * 0.2) h)) {
  :root {
    --brand-soft: oklch(from var(--brand-seed) 95% calc(c * 0.2) h);
  }
}
```

These are exploratory values, not a checked text/background pairing. A `var()` fallback alone does not rescue a defined custom property whose substituted color is unsupported. Verify the exact syntax required by the target browsers; support for absolute OKLCH does not imply support for every relative-color expression. See [CSS conditional rules](https://www.w3.org/TR/css-conditional-3/#at-supports) and [invalid custom-property substitutions](https://www.w3.org/TR/css-variables-1/#invalid-variables).

## Make palette changes reviewable

Show the chosen direction on representative UI with real content: a main surface and body text, a primary action, a secondary or selected control, and a relevant status or error treatment. Include applicable themes and affected states. Integrate the colors into the full composition and motion language; a palette board alone does not demonstrate a finished design improvement.

For a material palette change, record the source or custom-ramp rationale, affected semantic mappings, representative measured pairs, and states/themes actually inspected. Recheck consumers of shared tokens. Distinguish proposed colors, computed measurements, and screenshot estimates. Report unavailable measurements as gaps and keep review-only work as recommendations until implementation is requested.
