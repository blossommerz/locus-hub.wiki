<!-- breadcrumb -->
[Home](Home) › [Input](nodes-input) › Color

‹ Previous: [Toggle](node-toggle) | Next: [Random](node-random) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-color.png" width="60" alt="Color node icon">&nbsp;&nbsp;&nbsp;Color (node)</h1>

*An RGBA colour source that outputs the colour as a vector.*

<p align="center"><a href="images/diagrams/node-color.png"><img src="images/diagrams/node-color.png" width="560" alt="Color node diagram"></a></p>

The **Color** node holds a colour and hands it to the node graph. Its most common job is tinting a live preview: wire it into a [Preview](nodes-display) node's **Fill** or **Stroke** input and the ghost geometry in the Modeling window takes that colour.

Double-click the node's swatch to open the full colour picker — a hue-and-saturation wheel, lightness, RGB, HSL, an alpha channel, and a hex field, all linked so a change in one updates the rest.

**Category:** Input · **Add menu:** Input ▸ Color

## Outputs

- **Color** — the chosen colour, carried as a vector (RGBA) other nodes can read.

> [!TIP]
> Colour set here rides along a Preview only. To bake colour onto geometry that becomes real in the model, use a [Style](nodes-display) node before you Realize.
