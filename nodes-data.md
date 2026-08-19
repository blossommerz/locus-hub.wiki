<!-- breadcrumb -->
<table width="100%"><tr>
<td align="left" width="100%">

[Home](Home) › Data

</td>
<td align="right" nowrap>

‹ Previous: [Combine](nodes-combine) | Next: [Display](nodes-display) ›

</td>
</tr></table>

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/nodes-data.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Data nodes</h1>

*The Data category of the node palette.*

Add these from **Data** in the node menu. Each links to its own page.

<!-- icons pending for the Explode / Separate / Filter family below — Blossom to design + upload images/icons/node-explode-*.png, node-separate-by-type.png, node-filter-by-area.png -->

**[Explode Segment](node-explode-segment)** — a segment's two endpoints (Start, End).

**[Explode Line](node-explode-line)** — an infinite line's two defining points.

**[Explode Ray](node-explode-ray)** — a ray's origin and a point along it.

**[Explode Arc](node-explode-arc)** — an arc's center, endpoints, and radius.

**[Explode Circle](node-explode-circle)** — a circle's center and radius.

**[Explode Rectangle / Polygon](node-explode-polygon)** — a closed shape's corner points and edge segments.

**[Separate by Type](node-separate-by-type)** — split geometry into its loose points, open curves, and closed regions.

**[Filter by Area](node-filter-by-area)** — keep or reject closed regions by area (Min/Max; Max 0 = no upper bound); points and open curves pass through to Kept.

**[Filter by Index](node-filter-by-index)** — keep every Nth item and reject the rest (Every sets the step, Offset the phase); both outputs live.

**[Crossing Census](node-crossing-census)** — diagnostic for the [Weave](node-weave) node: find the valence-4 crossings and report their opposite-pair angles.

**[Stability Sweep](node-stability-sweep)** — diagnostic for [Weave](node-weave): sweep the clustering tolerance and count nodes; a flat plateau is the tol to use.

<img src="images/icons/node-math.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Math](node-math)** — combine two numbers (Add / Subtract / Multiply / Divide) from an inline pulldown; guards divide-by-zero and non-finite results.

<img src="images/icons/node-separate-xy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Separate XY](node-separate-xy)** — split a point into its X and Y numbers (two number outputs).

<img src="images/icons/node-distance.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Distance](node-distance)** — the straight-line distance between two points, as a number; measure a span instead of deriving it (a hexagon's second-vertex-over, say).

<img src="images/icons/node-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Length](node-length)** — the total length of the input curves: a segment, an arc, or a whole contour's perimeter (line + arc pieces summed).

<img src="images/icons/node-angle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Angle](node-angle)** — the interior angle at a vertex between two arms (Vertex→A, Vertex→B), in degrees 0-180; same units as Rotate's Angle.

<img src="images/icons/node-radius.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Radius](node-radius)** — the radius of a circle or arc (exact), or a segment's length, pulled out as a number.

<img src="images/icons/node-collect.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Collect](node-collect)** — gather inputs into one list; each item stays separate (grows a socket as you connect).

<img src="images/icons/node-item-at-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Item at Index](node-item-at-index)** — pull one item out of a list by its position (0-based; negative counts from the end).

<img src="images/icons/node-list-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[List Length](node-list-length)** — how many items a list/collection holds (each region, curve, point, or ray is one item, the same split Item at Index uses); feed it into a Random Max or an Array count.

<img src="images/icons/node-dedupe.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Dedupe](node-dedupe)** — remove functionally-identical duplicate shapes (same shape, same place, within a tolerance), keeping the first; e.g.

<img src="images/icons/node-cleanup.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Cleanup](node-cleanup)** — remove needle/sliver artifacts: weld coincident vertices, remove spikes (the whiskers a near-tangent boolean clip leaves), and drop contours below a minimum area.

<img src="images/icons/node-select-outer-edges.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Select Outer Edges](node-select-outer-edges)** — the perimeter of the input: every edge with only one neighbour (interior/shared edges have two).

<img src="images/icons/node-mark-as-seam.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Mark as Seam](node-mark-as-seam)** — flag the given edges (e.g.
