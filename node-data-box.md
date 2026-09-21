<!-- breadcrumb -->
[Home](Home) > [Display](nodes-display) > Inspect

< Previous: [Realize](node-realize) | Next: [Working with clusters](clusters) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-data-box.png" width="60" alt="Inspect node icon">&nbsp;&nbsp;&nbsp;Inspect (node)</h1>

*Show a text read-out of whatever data flows in - every data type gets a proper, type-specific description, and clicking a line highlights that piece in the Modeling window.*

<p align="center"><a href="images/diagrams/node-data-box.png"><img src="images/diagrams/node-data-box.png" width="334" alt="Inspect node diagram"></a></p>

**Category:** [Display](nodes-display) | **Add menu:** Display > Inspect


## Inputs

- **Data** (any): the value to display as text.

## What it shows

Inspect adapts its read-out to whatever kind of value arrives, single value or list:

- **Number**: the value, plainly formatted.
- **Boolean**: `true` or `false`.
- **String**: the text in quotes, or `(empty string)`.
- **Point**: each point's `(x, y)` coordinates, one per line. A multi-point value also gets a bounding-box summary line.
- **Curve**: each contour as `closed`/`open` | segment count | length, and each ray as its start point. An infinite construction line reads `infinite line` and is excluded from the summary's total length. The summary totals contour count, segment count, and total length.
- **Region**: each contour as `fill`/`hole` | area | curve count. The summary totals groups, net area, gross area, and hole count.
- **Color**: hex plus `rgb(...)`, with an `α` percentage appended whenever the colour isn't fully opaque.
- **Image**: pixel dimensions and opacity percentage; the summary gives its world-space bounds.
- **Dimension**: each dimension's type and measured value (a length, an angle in degrees, or a radius/diameter). A multi-dimension value gets a count in its summary.
- **Field** (what [Image Sample](node-image-sample) outputs): its sample resolution; the summary gives its world-space bounds where a preview is available.
- **Empty** (nothing wired, or an empty result): a dash.

## Lists

Wire in a list and Inspect numbers each element on its own line. When every element shares a type, a summary block below totals them - numbers get min/max/sum/mean, booleans get a true/false split, other types get a count. A list that mixes types is flagged `mixed`, and each line is labeled with its own element's type.

## Click to highlight

Click a line in the Inspect node's body to highlight that specific piece of geometry in the Modeling window - one point out of a list, a single contour of a multi-contour curve, one region, one dimension out of several, or one whole list element. This only ghosts geometry-carrying data (points, curves, regions, dimensions, images); a scalar, colour, or field line has nothing to highlight.

The highlight is always drawn in blue, whatever style the geometry carries - a [Style](node-style) node upstream never recolours it, so it stays easy to spot. Only a [Preview](node-preview) node shows geometry in its styled look.

With a line selected, the **Up** and **Down** arrow keys step the highlight to the previous or next line. The read-out scrolls to keep the selected line in view, and the highlight in the Modeling window moves with it. Hold **Shift** with Up or Down to extend the selection a line at a time from the line you started on; step back the other way and the selection shrinks again. The arrows act on Inspect only while one of them holds a line selection - if several do, the Inspect node that is itself selected takes the keys.

## Outputs

_See the description above._

< Previous: [Realize](node-realize) | Next: [Working with clusters](clusters) >
