# The node library

*A group-by-group reference to every node in the Locus Studio graph.*

The graph is where you build patterns parametrically: each node does one job, and you wire them together so a change upstream ripples through everything downstream. This page walks the Add menu group by group and describes every node in plain terms — what it makes, and when you'd reach for it.

> [!NOTE]
> The command palette (type-ahead search in the Add menu) is always the authoritative, up-to-the-minute list of what's available in your build. This page mirrors it, but the palette is the source of truth.

> [!CAUTION]
> **Confirm against the build**
> Node grouping in the Add menu can shift between versions. The group headings below reflect the intended organization, but a node may sit under a neighboring heading in your build — check the menu if you can't find one where you expect it.

## Sources / Input

These are the starting points — values and single geometry you type in or dial by hand.

- **Slider** — a number you set by dragging a handle, within a range you configure. Wire its output into as many inputs as you like; move the slider and everything downstream updates live.
- **Number** — a plain numeric constant. Double-click the value to type an exact figure — no range, no snapping. Use it when you want one precise number rather than something you'll be dragging.
- **Toggle** — an on/off switch. Click it to flip between true and false. Wire it into any yes/no input, such as choosing whether an array keeps its original copy.
- **Point** — a single point from an X and a Y (typed or wired in). The go-to source for centers, line endpoints, and anchors for arrays and circles.
- **Color** — a color source. Double-click the swatch to open the full color picker (wheel, RGB, HSL, alpha, hex). Feed it into a Preview or a Style node's fill or stroke.
- **Separate XY** — the opposite of Point: give it a point and it hands back the X and the Y as two separate numbers. Route those into Math, into another point, or into a move. (Also handy as a data operation — see the Data group.)

## Primitives / Geometry makers

Nodes that draw the actual lines, curves, and shapes.

- **Segment** — a finite straight edge between two points. It only exists between its two ends (for the endless version, use Line).
- **Line** — the infinite straight line through two points. Unlike Segment, it keeps going past both points, which matters when you're finding intersections.
- **Ray** — a half-line: it starts at one point, aims through a second, and runs on forever in that direction. Rays are guides — they can't enclose an area, so booleans and offsets ignore them.
- **Midpoint** — the point exactly halfway between two points.
- **Divide** — splits the span between two points into equal pieces and returns the in-between division points. Set the number of parts (this reads a value **field** for the count — see [/fields/field-nodes/](field-nodes)); it's the general form of Midpoint.
- **Circle: Center Point** — a circle centered on one point and passing through a second, so the radius is the gap between them.
- **Circle: Center Radius** — a circle at a center with a radius you set. The radius can come from a number, from another circle or arc's radius, or from a segment's length — and it can read a value **field**, so a grid of centers becomes dots sized by an image's tone ([/fields/field-nodes/](field-nodes)).
- **Circle: 3 Points** — the circle that passes through three points (their circumcircle). Collinear triples are skipped.
- **Arc** — a circular arc from a center, a start point, and an end point, sweeping the short way around.
- **Ellipse** — a filled ellipse from a center plus a point on the major axis and a point setting the minor axis.
- **Elliptical Arc** — an open arc along an ellipse, from a start angle to an end angle, taking the shorter way.
- **Rectangle: XY-Aligned** — an axis-aligned rectangle from two opposite corners.
- **Rectangle: Directed** — a rectangle from two adjacent corners plus a width perpendicular to that edge. The width comes from a "through" point or a typed value, and it can read a value **field** so each rectangle's width follows an image ([/fields/field-nodes/](field-nodes)) — good for bar-height fields.
- **Square** — a square from two adjacent corners; the far side is the base edge turned 90°, so it's always square.
- **Polygon** — a regular polygon (equal sides). _(Note: Not detailed in the source spec — placement and exact inputs are a best guess; confirm against the build.)_
- **Grid** — a rectangular lattice centered on the origin. Set counts and spacing in X and Y; it hands back both the grid points and the connecting segments.
- **Triangular Grid** — a triangular (rather than square) lattice of points. _(Note: Not detailed in the source spec — treat its inputs as a best guess and confirm against the build.)_

> [!NOTE]
> The six region-making shapes (Square, both Rectangles, Circle: Center Radius, Circle: Center Point, Circle: 3 Points) also surface their key points — corners or centers — as real, visible points, so a square lands as a filled region plus its four edges and four corner points. That's why their output is labelled "Geometry."

## Construct

Classic compass-and-straightedge constructions built from existing geometry.

- **Perpendicular** — an infinite line through a point, at right angles to a reference line.
- **Parallel** — an infinite line through a point, running parallel to a reference line.
- **Perpendicular Bisector** — the line that cuts a segment in half at right angles, through its midpoint.
- **Angle Bisector** — the line (or ray) that splits the angle between two arms. Each arm can be a point or an object; turn on "Only Ray" to get a ray from the vertex instead of a full line.
- **Tangent** — the tangent line from a point to a circle. A side toggle picks which of the two tangents you get. Points inside the circle are skipped.
- **Intersection** — a point wherever the boundaries of two inputs cross — segments, lines, rays, circles, arcs, or regions. Crossings respect each shape's real extent, so a segment only crosses between its ends.

## Transform

Nodes that move, copy, reshape, or clean up geometry.

- **Move** — shifts geometry by an offset. _(Note: The basic single-shift move; exact inputs not detailed in the source spec — confirm against the build.)_
- **Translate** — a linear array: steps copies along a from→to vector. Set how many copies; the original is included only if you turn that option on.
- **Translate XY** — the same linear array, but you type the X and Y step directly instead of using two points.
- **Rotate** — a rotational array around a center. Set the angle and how many copies; a positive angle turns clockwise on screen. The **angle can read a value field** ([/fields/field-nodes/](field-nodes)), rotating each item in place by the field value — an orientation or flow field.
- **Scale** — resizes uniformly about a center (or about the geometry's own center if no center is wired). Factor 1 does nothing; a negative factor point-reflects. **Scale reads a value field** ([/fields/field-nodes/](field-nodes)) to grow each item in place by the tone at its own center — the classic halftone.
- **Offset** — grows or shrinks a closed shape's outline by a signed distance, with a corner style (sharp, round, chamfer, or none). The **distance reads a value field** ([/fields/field-nodes/](field-nodes)), offsetting each item by the image value at its center — image-driven halftones.
- **Fillet** — rounds off a corner with an arc. _(Note: Not detailed in the source spec — confirm inputs against the build.)_
- **Chamfer** — cuts a corner with a straight bevel. _(Note: Not detailed in the source spec — confirm inputs against the build.)_
- **Array** — a rectangular grid of copies. Set counts and spacing in X and Y; the anchor cell stays put and the lattice grows outward, so a cell keeps its identity as you change counts.
- **Array: Directed** — an array laid along a direction you specify rather than the axes. _(Note: Grouped here as a best guess; confirm against the build.)_ It can weld its copies along shared edges (see the caution on Weld).
- **Place** — stamps a copy of geometry onto every point in a list, with a base point, rotation, and scale. Rotation and scale can each **read a value field** ([/fields/field-nodes/](field-nodes)) so each site gets its own transform.
- **PlaceVariant** — Place with a chooser: at each site it stamps one member of a collection, picked by an index. Wire the index (and rotation and scale) from a **value field** ([/fields/field-nodes/](field-nodes)) — feeding a Random per-point field into the index gives each lattice site its own tile variant. This is the heart of the `_Rand` scatter clusters.
- **Polar Warp** — wraps geometry's bounding box onto a ring: its X axis becomes angle, its Y axis becomes radius. Set inner and outer radius, start angle, turns, and repeats — `turns 0.1 × repeat 10` gives ten copies around a full circle. A **Graph Mapper wired into the Radial input** ([/fields/field-nodes/](field-nodes)) shapes how radius eases. Straight edges keep their chord; arcs are refit as smooth curves.
- **Weld** — dissolves a shared boundary edge between two regions and merges them into one outline, used after arrays or a polar warp to erase seams between copies. Only straight matching edges dissolve; arcs and curves always survive.

  _(Confirm against the build: As of the documented version, Weld had a known open issue where it did not work in-app. Verify it behaves before relying on it in a design.)_

- **Cleanup** — scrubs a shape's outline of the whiskers, spikes, and slivers left behind by a round offset followed by a tight boolean clip. Independently toggleable passes weld near-coincident join points, remove needle spikes, and drop tiny slivers, squaring off corners where edges almost meet.

## Image & Fields

Turn a reference image into a spatial value that drives other nodes. See [/fields/field-nodes/](field-nodes) for the full pipeline.

- **Image** — a reference-image source pinned by two points (lower-left and lower-right) with an adjustable alpha. Double-click the node to load a picture. Wire it to Realize to drop a managed image into the model; select it to preview the picture in place.
- **Image Sample** — reads an image into a value **field** — a function that returns a number at any position. Pick the channel (brightness, R, G, B, or alpha) and a wrap mode (tile, mirror, or stretch) with the two pills on the node. Selecting it previews the sampled channel in grayscale.
- **Graph Mapper** — a Photoshop-Curves style remap. Edit a smooth curve right on the node body — click to add points, drag to shape, double-click to remove — and set output min/max. It remaps a plain number, or reshapes a field, and the grayscale preview retunes live as you drag the curve.

## Combine

Boolean operations on filled regions.

- **Union** — welds two regions into one merged outline. Union is a straight merge, not a per-item operation — chain nodes for three or more regions.
- **Intersect** — keeps only the overlap of two regions. It's list-aware: input A is the subject, clipped item-by-item, while input B is the tool. A list of tiles in A each clips on its own instead of fusing into a blob first.
- **Difference** — subtracts region B from region A. Also list-aware: with a single B you subtract one shape from each subject item; with a list in B you subtract the whole union from one subject.
- **Region** — fills closed curves into a filled region. _(Note: Not detailed in the source spec — confirm inputs against the build.)_

## Data

Numbers, lists, measurements, and the tools that manipulate them.

- **Math** — combines two numbers with add, subtract, multiply, or divide, chosen from a pulldown on the node. Divide-by-zero and any bad result quietly return zero so nothing broken propagates.
- **Separate XY** — splits a point into its X and Y numbers (also listed under Sources). Feed the numbers into Math or back into a point.
- **Collect** — gathers several inputs into one list. It grows a new input socket each time you wire the last one, and it keeps each input's items separate rather than welding them.
- **Item at Index** — pulls one item out of a list by position. Index is 0-based (matching the on-screen badges); a negative index counts from the end, and out-of-range returns nothing.
- **List Length** — counts the items in a list — each region, curve, point, or ray is one item. Feed the count into a Random's Max or an array count.
- **Random** — a seeded, deterministic number generator: set seed, min, max, and step (all wireable) and it snaps to a value like a slider would, but chosen by the seed rather than by dragging. It has two outputs — a single **Value**, and a **Per-Point** field.
- **Random Per-Point** — the Per-Point output of Random: a spatial **field** ([/fields/field-nodes/](field-nodes)) that draws a different, independent number at each position it's sampled, keyed to each site's order so it stays stable when you move the lattice. This is what gives each cell in a `_Rand` scatter its own variant.
- **Dedupe** — removes duplicate items. _(Note: Not detailed in the source spec — confirm behavior against the build.)_
- **Distance** — measures the distance between two points. _(Note: Not detailed in the source spec — confirm against the build.)_
- **Length** — measures a curve's or segment's length. _(Note: Not detailed in the source spec — confirm against the build.)_
- **Angle** — measures an angle. _(Note: Not detailed in the source spec — confirm against the build.)_
- **Radius** — reads a circle's or arc's radius. _(Note: Not detailed in the source spec — confirm against the build.)_
- **Data Box** — an inspector that prints a text description of whatever flows in (a string as-is, a color as its RGB). No output — it's just for looking.
- **Select Outer Edges** — hands back the perimeter edges of a tiled or arrayed shape (the ones that belong to only one tile). Preview or realize it to see the outline, or feed it into Mark as Seam. _(Note: Lives in the Data menu in the build.)_
- **Mark as Seam** — flags the straight edges you pass it (e.g. from Select Outer Edges) as seams, so Weld can later dissolve them where they meet. Arcs and curves can't be seams and pass through unchanged.

## Display / Bridge

Nodes that style, preview, and hand geometry back to the model.

- **Style** — stamps a fill color, stroke color, and stroke width onto every part of its input and passes the geometry through. The style rides along through transforms and lands with the shape when you realize it; chaining two Style nodes, the later one wins per field.
- **Preview** — shows a live ghost of its input in the Modeling window without realizing it. Toggle it on or off, set fill and stroke colors independently, set stroke width, and show or hide item badges. If the geometry already carries its own style, the ghost renders in that. See [/bridge/realize/](realize) for how preview relates to realizing.
- **Realize (To Model)** — the bridge sink that turns graph geometry into a real construction object. Double-click its header to name the object; that name drives what shows in the Layers panel. See [/bridge/realize/](realize).
- **Reference (Object)** — a live reference to an existing construction object, created by dragging a row from the Objects panel into the graph. It re-reads that object every frame, so edits to the object flow into the graph.
