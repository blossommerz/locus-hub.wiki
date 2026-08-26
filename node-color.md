<!-- breadcrumb -->
[Home](Home) › [Input](nodes-input) › Color

‹ Previous: [Toggle](node-toggle) | Next: [Random](node-random) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-color.png" width="60" alt="Color node icon">&nbsp;&nbsp;&nbsp;Color (node)</h1>

*An RGBA colour source that outputs the colour as a vector.*

<p align="center"><a href="images/diagrams/node-color.png"><img src="images/diagrams/node-color.png" width="560" alt="Color node diagram"></a></p>

The **Color** node holds a colour and hands it to the node graph. Its most common job is tinting geometry: wire it into a [Style](node-style) node's **Fill** or **Stroke** input, and the geometry that flows through — including whatever a downstream [Preview](nodes-display) shows in the Modeling window — takes that colour.

Double-click the node's swatch to open the full colour picker — a hue-and-saturation wheel, lightness, RGB, HSL, an alpha channel, and a hex field, all linked so a change in one updates the rest.

**Category:** Input · **Add menu:** Input ▸ Color

## Outputs

- **Color** — the chosen colour, carried as a vector (RGBA) other nodes can read.

> [!TIP]
> A Color node only *holds* a colour — the [Style](node-style) node is what applies it to geometry. Add a Style before you Realize and the colour bakes into the model.
