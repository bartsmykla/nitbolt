# Nitbolt artwork

![Nitbolt](brand/nitbolt.svg)

## Select a logo

| Use | SVG file |
| --- | --- |
| Logo with a white background | [nitbolt.svg](brand/nitbolt.svg) |
| Logo with a transparent background | [Light surface](brand/nitbolt-on-light.svg) or [dark surface](brand/nitbolt-on-dark.svg) |
| Logo with the name below the falcon | [Light surface](brand/nitbolt-stacked.svg) or [dark surface](brand/nitbolt-stacked-on-dark.svg) |
| Falcon above 32 px | [Light surface](brand/mark.svg) or [dark surface](brand/mark-on-dark.svg) |
| Falcon from 16 to 32 px | [Light surface](brand/mark-small.svg) or [dark surface](brand/mark-small-on-dark.svg) |
| Name only | [Light surface](brand/wordmark.svg) or [dark surface](brand/wordmark-on-dark.svg) |
| Single color | [Logo](brand/nitbolt-mono.svg) or [falcon](brand/mark-mono.svg) |
| Application | [Dark tile](brand/app-icon.svg) or [white tile](brand/app-icon-light.svg) |
| Browser tab | [favicon.svg](brand/favicon.svg) |
| Platform with its own icon mask | [maskable.svg](brand/maskable.svg) |

The small falcon has a larger eye, a larger beak and a wider space between the feathers. Use this version when the full logo is too small to read.

## Edit the artwork

1. Open [nitbolt.svg](brand/nitbolt.svg) in Inkscape
2. Open the **Layers and Objects** panel
3. Expand **Falcon** to select the head, the lower wing, the upper wing or the eye
4. Expand **Wordmark** to select the letters or the dot on the i
5. Hide **Background** for a transparent canvas

Each letter has its own vector path. The artwork requires no font. The single-color falcon has a transparent cutout for the eye.

| Surface | Head and letters | Wings and dot | Eye |
| --- | --- | --- | --- |
| Light | `#0B0D1A` | `#00AC94` | `#FFFFFF` |
| Dark | `#F4F7FF` | `#1BE3BA` | `#0B0D1A` |

## Use the interface icons

The [icons](icons/) have a 24 x 24 grid and a stroke width of 2 units. Each icon has separate layers for the main shape and the detail.

| Function | Files |
| --- | --- |
| Analysis | [Lint](icons/lint.svg), [fix](icons/fix.svg), [rules](icons/rules.svg), [plugin](icons/plugin.svg) |
| Code | [Code](icons/code.svg), [syntax tree](icons/tree.svg), [terminal](icons/terminal.svg), [configuration](icons/config.svg) |
| Inspection | [Performance](icons/speed.svg), [watch](icons/watch.svg), [ignore](icons/ignore.svg), [report](icons/report.svg) |
| Status | [Pass](icons/pass.svg), [error](icons/error.svg), [warning](icons/warning.svg), [information](icons/info.svg) |

For a single color, put the SVG directly in the HTML and set the CSS `color` property. For a second color, set `--nb-accent` on the same SVG or on its parent.

```css
.nitbolt-icon {
  color: #0b0d1a;
  --nb-accent: #007565;
  width: 24px;
  height: 24px;
}
```

An external SVG in an `img` element does not inherit these colors. Use an empty `alt` attribute if adjacent text gives the same information.

## Use the exports

- [Web icons](exports/web/) include the favicon, the Apple touch icon and the standard and maskable icons at 192 and 512 px
- [Desktop icons](exports/desktop/) include the [macOS ICNS file](exports/desktop/nitbolt.icns) and the [Windows ICO file](exports/desktop/nitbolt.ico)
- [PNG files](exports/png/) include transparent logos, falcons and application icons

Keep the full square of the maskable icon. The platform applies its own mask.
