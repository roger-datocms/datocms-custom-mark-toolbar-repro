# DatoCMS custom mark toolbar MRE

A minimal DatoCMS plugin (`datocms-plugin-sdk@2.5.0`, no build step) that adds three custom marks to every Structured Text field. It reproduces two bugs in the Structured Text toolbar.

Plugin URL: https://roger-datocms.github.io/datocms-custom-mark-toolbar-repro/

## Reproduce

1. In a project, go to **Configuration → Plugins → Add new → Create new plugin** and paste the URL above.
2. Open a record with a Structured Text field and click into the editor.
3. Look at the three custom marks after the native ones, and hover each.

## Bug 1: custom mark icons shrink on hover

Native buttons keep their icon on hover. The custom mark icon goes from 14px to about 4px wide, whether it's a named icon or a custom SVG.

The button stays 28px wide. On hover, the tooltip element is added after the icon, so the icon is no longer `:last-child` and picks up a 10px `margin-right`. The flex layout then squeezes the icon.

## Bug 2: only `<path>` survives in SVG icons

`SvgDefinition.content` is documented as the full inner content of an `<svg>` ("paths, circles, rectangles, and other SVG elements"). In practice only `<path>` elements are rendered, and only their `d` and `fill` attributes. The other elements, such as `<rect>`, `<circle>` and `<g>`, are escaped to text and disappear.

- **SVG: path + rect**: the red bar (`<rect>`) is missing.
- **SVG: two paths**: the same bar drawn as a `<path>` renders, red fill included. This is the workaround.
