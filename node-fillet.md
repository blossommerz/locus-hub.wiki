<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Fillet

< Previous: [Offset](node-offset) | Next: [Chamfer](node-chamfer) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-fillet.png" width="60" alt="Fillet node icon">&nbsp;&nbsp;&nbsp;Fillet (node)</h1>

*Soften the corners of a drawing: round them to a radius, blunt the sharpest tips, or both.*

<p align="center"><a href="images/diagrams/node-fillet-effect.png"><img src="images/diagrams/node-fillet-effect.png" width="500" alt="Fillet effect: a sharp rectangle (ghosted) with its corners rounded, the radius drawn from the fillet circle's center out to the arc."></a></p>

<p align="center"><a href="images/diagrams/node-fillet.png"><img src="images/diagrams/node-fillet.png" width="334" alt="Fillet node diagram: Geometry, Radius, Bridging and Blunt Tips in on the left, Geometry out on the right, with Bridging's four options listed under its row and Never selected."></a></p>

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Fillet

Fillet takes a drawing in, hands the same drawing back with its corners treated, and leaves points and rays alone. It has two independent controls, **Radius** and **Blunt Tips**, and either one works with the other set to 0.

## Inputs

- **Geometry** (any): the drawing to treat.
- **Radius** (number): the rounding radius, in **mm**. 0 means no rounding.
- **Bridging** (number): how a rounding behaves when it does not fit. Four options, below.
- **Blunt Tips** (number): the narrowest tip the drawing is allowed to keep, as a width in **mm**. 0 means off.

## Outputs

- **Geometry** (any): the same drawing, with its corners treated.

## Which control runs first

**Blunt Tips runs first, then Radius rounds whatever is left.** So a spike is flattened, and the flat's own two corners are then rounded like any other corner. Worth knowing before you reach for one or the other, because the order is what makes the two work together rather than compete.

## Radius

A rounding is an arc tangent to both edges of a corner. The setback it needs is the radius divided by the tangent of half the interior angle, so an acute corner makes the arc retreat much further than its own radius:

| interior angle | setback, as a multiple of the radius |
|---|---|
| 90 degrees | 1.00x |
| 45 degrees | 2.41x |
| 32 degrees | 3.50x |

That is why a radius that looks modest on a rectangle can run out of room on a star. On a short edge the radius is reduced until it fits.

Fillet is not limited to corners between two straight edges. A corner where an arc meets a line, or where two arcs meet, rounds the same way. A path that comes back on itself gets its closing joint rounded too, so a run of open strokes welded into a loop has no one sharp spot left over.

## Bridging

When a rounding will not fit, Bridging decides what happens instead. A **bridge** is one arc that replaces a whole run of short edges, rather than one arc per corner; the edges it spans leave the drawing.

- **Never**: adjacent corners only, each reduced to fit. This is how every existing document was drawn, and it is the default for that reason.
- **Clamp Corners**: the full radius wherever it fits a corner outright, a bridge where it does not, and a reduced corner only when no bridge fits either. Geometry is kept as long as keeping it costs nothing.
- **Bridge Across**: a bridge wherever one fits, even where a plain corner would have fitted too. The radius you typed is honored earliest, and short edges go sooner.
- **Widest Span**: as Bridge Across, but among the bridges that fit it takes the one swallowing the most edges. The outer envelope.

## Blunt Tips

The number is a **width**, not a distance back from the point. It is the narrowest tip the drawing may keep, and anything sharper is flattened across until it measures that wide.

It is not simply a small radius. A rounding has to stay tangent to both edges, so on a short edge it is reduced until the corner still reads as a point. Blunting asks a different question: where is this wedge a given width across? It then draws a straight flat there. That setback grows as one over the sine rather than one over the tangent, which is what lets it reach corners a rounding cannot.

**What it treats:**

- Any corner whose interior angle is under 60 degrees. Above that a rounding copes, and a flat would be a downgrade.
- A true cusp, where two curved edges meet tangentially at 0 degrees. Measured on a test crescent, 0 degrees becomes 82.2 degrees.
- A spike whose own edges are too short to be set back in place. The flat then spans from the long edge before the spike to the long edge after it, taking the short edges with it.

**What it will not do:**

- Add material. It only ever removes.
- Go backward. A larger width never treats fewer tips and never gives area back.
- Touch the loose ends of an open run.

When the width you ask for will not fit, it is reduced rather than refused, the same way a radius is. The corner comes out blunter than it went in, even if not as blunt as you asked.

> [!NOTE]
> On a shape with short shoulders the control reaches that limit and then stops
> responding, so two different widths can give you the same result. If raising the
> number changes nothing, you have found the limit rather than a broken control.

Here is that behavior on a four-pointed star whose spikes are 28 degrees:

| Blunt Tips | sharpest corner left | area removed |
|---|---|---|
| 0 | 20.9 degrees | none |
| 10 | 100.4 degrees | 8.7 percent |
| 25 | 100.4 degrees | 21.1 percent |
| 45 | 100.4 degrees | 21.1 percent |

The last row is identical to the one above it: the limit has been reached, and 45 does exactly what 25 did.

> [!NOTE]
> **With the corner style set to Miter or Bevel, the result comes back as short
> straight runs rather than as curves**, and every joint in that run then reads
> as a real corner of the drawing. **Round** is the default, and it keeps the
> curves. It is filed.

## Related

- [Cleanup](node-cleanup): carries a **Blunt Tips** checkbox and a **Blunt** number. They are the same operation as the socket here, sharing one implementation, and Cleanup's Blunt number is a tip width too. Reach for Cleanup's when you are already tidying a drawing, and for Fillet's when blunting is the point.
- [Chamfer](node-chamfer): replaces a corner with a flat at a fixed distance back. The distance-based answer to the same wish.
- [Offset](node-offset): the neighboring node, and its own corner treatment.

< Previous: [Offset](node-offset) | Next: [Chamfer](node-chamfer) >
