<!-- breadcrumb -->
[Home](Home) › [Input](nodes-input) › Text

‹ Previous: [Number](node-number) | Next: [Toggle](node-toggle) ›

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-text.png (icon — Blossom to draw) -->
<h1><img src="images/icons/node-text.png" width="60" alt="Text node icon">&nbsp;&nbsp;&nbsp;Text (node)</h1>

*A text-string source — double-click to type.*

<p align="center"><a href="images/diagrams/node-text.png"><img src="images/diagrams/node-text.png" width="334" alt="Text node diagram"></a></p>

**Category:** [Input](nodes-input) · **Add menu:** Input ▸ Text

## Inputs

*(none — Text is a source.)*

## Outputs

- **Text** (string) — the string you typed, for wiring into a string input.

## What Text is for

A small source node that holds a line of text. **Double-click it to type.** Its main job is feeding [Keep by Pattern](node-keep-by-pattern)'s **Pattern** input — a mask like `010`, `FTF`, or an index list `41,42,49`. It's the string cousin of the [Number](node-number) node.

## Related

- [Keep by Pattern](node-keep-by-pattern) — the node that reads a Text mask
- [Number](node-number) — the numeric source, for value inputs
