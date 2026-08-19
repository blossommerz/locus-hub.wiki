<!-- breadcrumb -->
<table width="100%"><tr>
<td align="left" width="100%">

[Home](Home) › Dimensions

</td>
<td align="right" nowrap>

‹ Previous: [Style palettes & Re-ink](style-palettes) | Next: [Rulers](rulers) ›

</td>
</tr></table>

# Annotation

<!-- /breadcrumb -->

# Dimensions

*Place aligned linear dimension annotations on your drawing, and restyle how they look.*

A dimension is a linear measurement you place directly on the drawing to call out the distance between two spots — the kind of aligned dimension line, with extension lines and arrowheads, you'd expect on a technical drawing. It reads the span between its two ends and labels it with the number.

Unlike a construction, a dimension is purely an annotation. It never becomes part of your geometry, nothing you build depends on it, and it is left out when you export to SVG. It's there to communicate a measurement, not to drive one.

### Placing a dimension

Reach for the dimension tool, then work in three clicks:

1. Click the start of the span. If there's a point there, the end latches onto it; otherwise it drops at that spot.
2. Click the end of the span, the same way.
3. Click where you want the dimension line to sit — this sets how far it floats off to the side of what it measures.

A live preview follows your cursor as you go. The finished dimension shows extension lines, the dimension line with arrowheads, and the value on a small chip, upright along the line. The number reads in your current working unit at that unit's precision.

### Live and associative

When a dimension end is latched to a point, it tracks that point. Move or scale the construction and the dimension's value updates to match — it stays honest as the design changes rather than freezing at the value it had when you drew it.

### Editing

Select a dimension and grips appear. Drag the dimension line (or its ends) to change how far it floats off the measured span. Drag an endpoint grip onto a different point to re-target what that end measures — release over a point to latch onto it.

> [!NOTE]
> Dimensions only show when View ▸ Show Dimensions is on. That setting is remembered between sessions, alongside the grid and axes toggles.

### Styling a dimension

Select a dimension and the style strip lets you restyle it like any other object:

- **Colour** of the line, arrowheads, and number.
- **Line weight** — how thick the dimension line draws.
- **Dash** — a dashed measurement line if you want it. Only the measurement line dashes; the extension lines, arrowheads, and number stay solid.

Colour, weight, and dash all ride along with undo and are saved with your file.

> [!CAUTION]
> **Confirm against the build**
> The number is drawn at a fixed size and the arrowheads at a fixed shape — text size and arrowhead style aren't adjustable yet.
