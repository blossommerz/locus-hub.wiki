<!-- breadcrumb -->
[Home](Home) > Data

< Previous: [Intersection Points](node-intersection-points) | Next: [Explode Segment](node-explode-segment) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/nodes-data.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Data nodes</h1>

*The Data category of the node palette.*

Add these from **Data** in the node menu. Each links to its own page.

<img src="images/icons/node-explode-segment.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Segment](node-explode-segment)** - a segment's two endpoints (Start, End).

<img src="images/icons/node-explode-line.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Line](node-explode-line)** - an infinite line's two defining points.

<img src="images/icons/node-explode-ray.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Ray](node-explode-ray)** - a ray's origin and a point along it.

<img src="images/icons/node-explode-arc.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Arc](node-explode-arc)** - an arc's center, endpoints, and radius.

<img src="images/icons/node-explode-circle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Circle](node-explode-circle)** - a circle's center and radius.

<img src="images/icons/node-explode-polygon.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Rectangle / Polygon](node-explode-polygon)** - a closed shape's corner points and edge segments.

<img src="images/icons/node-vertices.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Vertices](node-vertices)** - the corner points of a region or curve, as points; wire to Preview to inspect corners or spot duplicates.

<img src="images/icons/node-control-points.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Control Points](node-control-points)** - the Bézier control points of any cubic edges, as points (empty for line/arc edges).

<img src="images/icons/node-separate-by-type.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Separate by Type](node-separate-by-type)** - split geometry into its loose points, open curves, and closed regions.

<img src="images/icons/node-filter-by-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Filter by Area](node-filter-by-area)** - keep or reject closed regions by area (Min/Max; Max 0 = no upper bound); points and open curves pass through to Kept.

<img src="images/icons/node-filter-by-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Keep Every Nth](node-filter-by-index)** - keep every Nth item and reject the rest (Every sets the step, Offset the phase); both outputs live.

<img src="images/icons/node-keep-range.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Keep Range](node-keep-range)** - keep a contiguous run of items (Start to Start+Count); the rest go to Rejected.

<img src="images/icons/node-keep-by-pattern.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Keep by Pattern](node-keep-by-pattern)** - keep items by a text mask (0/1 or T/F) or an index list, wired from a Text node; the rest go to Rejected.
<img src="images/icons/node-math.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Math](node-math)** - combine two numbers (Add / Subtract / Multiply / Divide) from an inline pulldown; guards divide-by-zero and non-finite results.

<img src="images/icons/node-separate-xy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Separate XY](node-separate-xy)** - split a point into its X and Y numbers (two number outputs).

<img src="images/icons/node-distance.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Distance](node-distance)** - the straight-line distance between two points, as a number; measure a span instead of deriving it (a hexagon's second-vertex-over, say).

<img src="images/icons/node-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Length](node-length)** - the total length of the input curves: a segment, an arc, or a whole contour's perimeter (line + arc pieces summed).

<img src="images/icons/node-angle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Angle](node-angle)** - the interior angle at a vertex between two arms (Vertex->A, Vertex->B), in degrees 0-180; same units as Rotate's Angle.

<img src="images/icons/node-radius.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Radius](node-radius)** - the radius of a circle or arc (exact), or a segment's length, pulled out as a number.

<img src="images/icons/node-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Area](node-area)** - the total enclosed area of the input regions as a number (holes subtracted, arcs exact); the area twin of Length.

<img src="images/icons/node-bounding-box.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Bounding Box](node-bounding-box)** - the axis-aligned box around the whole input: the rectangle as a curve, its four edges as segments, its centre as a point, and its width and height as numbers.

<img src="images/icons/node-collect.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Collect](node-collect)** - gather inputs into one list; each item stays separate (grows a socket as you connect).

<img src="images/icons/node-item-at-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Item at Index](node-item-at-index)** - pull one item out of a list by its position (0-based; negative counts from the end).

<img src="images/icons/node-list-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[List Length](node-list-length)** - how many items a list/collection holds (each region, curve, point, or ray is one item, the same split Item at Index uses); feed it into a Random Max or an Array count.

<img src="images/icons/node-reverse.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Reverse](node-reverse)** - reverse the order of the items in a list.

<img src="images/icons/node-shift.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Shift](node-shift)** - rotate the list order by Amount, wrapping (positive moves front items to the back).

<img src="images/icons/node-sort.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Sort](node-sort)** - order items by Area, X, Y, Radius, or Angle; Descending flips it.

<img src="images/icons/node-group-by-shape.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Group by Shape](node-group-by-shape)** - sort regions into groups of the same shape, each group a list branch (rarest first); Mirror/Angle control what counts as "same".

<img src="images/icons/node-dedupe.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Dedupe](node-dedupe)** - remove functionally-identical duplicate shapes (same shape, same place, within a tolerance), keeping the first; e.g.

<img src="images/icons/node-weld-vertices.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Weld Vertices](node-weld-vertices)** - merge coincident vertices within each contour and drop the zero-length edges they leave (Tolerance sets how close); the fix for fillets failing on duplicated points.

<img src="images/icons/node-cleanup.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Cleanup](node-cleanup)** - remove needle/sliver artifacts: weld coincident vertices, remove spikes (the whiskers a near-tangent boolean clip leaves), and drop contours below a minimum area.

<img src="images/icons/node-select-outer-edges.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Select Outer Edges](node-select-outer-edges)** - the perimeter of the input: every edge with only one neighbour (interior/shared edges have two).

<img src="images/icons/node-mark-as-seam.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Mark as Seam](node-mark-as-seam)** - flag the given edges (e.g. from Select Outer Edges) as seams so Weld can dissolve tile/copy boundaries.

< Previous: [Intersection Points](node-intersection-points) | Next: [Explode Segment](node-explode-segment) >
