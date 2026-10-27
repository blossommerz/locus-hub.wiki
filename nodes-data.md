<!-- breadcrumb -->
[Home](Home) > Data

< Previous: [Stability Sweep](node-stability-sweep) | Next: [Length](node-length) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/nodes-data.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Data nodes</h1>

*The Data category of the node palette.*

Add these from **Data** in the node menu, which opens into five groups. Each links to its own page.

<h2><img src="images/icons/menu-measure.png" width="44" align="middle" alt="">&nbsp;&nbsp;Measure</h2>

Numbers pulled out of geometry you have already drawn. Length, distance, area, angle, radius and the box around a shape all answer one kind of question: how big is this?

<img src="images/icons/node-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Length](node-length)** - the total length of the input curves: a segment, an arc, or a whole contour's perimeter (line + arc pieces summed).

<img src="images/icons/node-distance.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Distance](node-distance)** - the straight-line distance between two points, as a number; measure a span instead of deriving it (a hexagon's second-vertex-over, say).

<img src="images/icons/node-closest-points.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Closest Points](node-closest-points)** - where two things come nearest: a point on each and the distance between them; a region measures to its outline, including from inside it.

<img src="images/icons/node-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Area](node-area)** - the total enclosed area of the input regions as a number (holes subtracted, arcs exact); the area twin of Length.

<img src="images/icons/node-angle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Angle](node-angle)** - the interior angle at a vertex between two arms (Vertex->A, Vertex->B), in degrees 0-180; same units as Rotate's Angle.

<img src="images/icons/node-radius.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Radius](node-radius)** - the radius of a circle or arc (exact), or a segment's length, pulled out as a number.

<img src="images/icons/node-bounding-box.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Bounding Box](node-bounding-box)** - the axis-aligned box around the whole input: the rectangle as a curve, its four edges as segments, its center as a point, and its width and height as numbers.

<h2><img src="images/icons/menu-numbers.png" width="44" align="middle" alt="">&nbsp;&nbsp;Numbers</h2>

Arithmetic and decisions. These never touch geometry. Numbers go in, and a number or a true or false comes back, ready to drive something downstream.

<img src="images/icons/node-math.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Math](node-math)** - combine two numbers (Add / Subtract / Multiply / Divide) from an inline pulldown; guards divide-by-zero and non-finite results.

<img src="images/icons/node-vector-math.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Vector Math](node-vector-math)** - arithmetic on vectors given as segments: Add, Subtract, Scale, Normalize, Dot and Cross, with the result as a segment from Base plus its tip and a number.

<img src="images/icons/node-compare.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Compare](node-compare)** - ask a question about a number, true or false out; the question half of a filter.

<img src="images/icons/node-switch.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Switch](node-switch)** - route one of two inputs to the output; the toggle off takes A, on takes B.

<img src="images/icons/node-series.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Series](node-series)** - a list of evenly-stepped numbers (Count, Start, Step); the index sequence index-driven patterns map over.

<h2><img src="images/icons/menu-lists.png" width="44" align="middle" alt="">&nbsp;&nbsp;Lists</h2>

Handling several items at once. A node graph carries collections rather than single shapes, and these build them, count them, reorder them and pull one back out.

<img src="images/icons/node-collect.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Collect](node-collect)** - gather inputs into one list; each item stays separate (grows a socket as you connect).

**[Flatten](node-flatten)** - dissolve groups so their parts become items of their own; Levels sets how many levels deep, 0 meaning all of them.

<img src="images/icons/node-item-at-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Item at Index](node-item-at-index)** - pull one item out of a list by its position (0-based; negative counts from the end).

<img src="images/icons/node-list-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[List Length](node-list-length)** - how many items a list/collection holds (each region, curve, point, or ray is one item, the same split Item at Index uses); feed it into a Random Max or an Array count.

<img src="images/icons/node-normalize.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Normalize](node-normalize)** - scale a list of values into 0 to 1 from the list's own range; a list with no spread comes out all zeros.

<img src="images/icons/node-reverse.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Reverse](node-reverse)** - reverse the order of the items in a list.

<img src="images/icons/node-shift.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Shift](node-shift)** - rotate the list order by Amount, wrapping (positive moves front items to the back).

<img src="images/icons/node-sort.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Sort](node-sort)** - order items by Area, X, Y, Radius, or Angle; Descending flips it.

<img src="images/icons/node-keep-range.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Select Range](node-keep-range)** - keep a contiguous run of items (Start to Start+Count); the rest go to Unselected.


<h2><img src="images/icons/menu-select.png" width="44" align="middle" alt="">&nbsp;&nbsp;Select</h2>

Picking a subset out of what is flowing through. Each keeps some items and passes the rest on separately, so nothing is discarded and both halves stay available.

<img src="images/icons/node-separate-by-type.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Separate by Type](node-separate-by-type)** - split geometry into its loose points, open curves, and closed regions.

<img src="images/icons/node-filter-by-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Select by Area](node-filter-by-area)** - keep or reject closed regions by area (Min/Max; Max 0 = no upper bound); points and open curves pass through to Selected.

<img src="images/icons/node-select-by-boundary.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Select by Boundary](node-select-by-boundary)** - keep the items a closed loop encloses (Enclosed keeps only what is wholly inside; off keeps what the loop touches); a boundary may be several shapes, and one it cannot use selects nothing.

<img src="images/icons/node-filter-by-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Select Every Nth](node-filter-by-index)** - keep every Nth item and reject the rest (Every sets the step, Offset the phase); both outputs live.

<img src="images/icons/node-keep-by-pattern.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Select by Pattern](node-keep-by-pattern)** - keep items by a text mask (0/1 or T/F) or an index list, wired from a Text node; the rest go to Unselected.

<img src="images/icons/node-select-alternating.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Select Alternating](node-select-alternating)** - sort the faces of a pattern so no two that touch are alike; a counterchange where one exists, three or four classes where it cannot.

<img src="images/icons/node-select-by-condition.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Select by Condition](node-select-by-condition)** - split geometry into Selected and Unselected on a true/false.

<img src="images/icons/node-group-by-shape.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Group by Shape](node-group-by-shape)** - sort regions into groups of the same shape, each group a list branch (rarest first); Mirror/Angle control what counts as "same".

<h2><img src="images/icons/menu-cleanup.png" width="44" align="middle" alt="">&nbsp;&nbsp;Clean up</h2>

Repairs for geometry that is correct and still a mess. Duplicated shapes, doubled vertices and the seams left behind by tiling all get resolved here.

<img src="images/icons/node-dedupe.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Dedupe](node-dedupe)** - remove functionally-identical duplicate shapes (same shape, same place, within a tolerance), keeping the first; e.g.

<img src="images/icons/node-weld-vertices.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Weld Vertices](node-weld-vertices)** - merge coincident vertices within each contour and drop the zero-length edges they leave (Tolerance sets how close); the fix for fillets failing on duplicated points.

<img src="images/icons/node-weld-seams.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Weld Seams](node-weld-seams)** - dissolve the seams where tiles meet and fuse the regions on either side into one.

<img src="images/icons/node-mark-as-seam.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Mark as Seam](node-mark-as-seam)** - flag the given edges (e.g. from Select Outer Edges) as seams so Weld can dissolve tile/copy boundaries.

<img src="images/icons/node-cleanup.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Cleanup](node-cleanup)** - remove needle/sliver artifacts: weld coincident vertices, remove spikes (the whiskers a near-tangent boolean clip leaves), and drop contours below a minimum area.

< Previous: [Stability Sweep](node-stability-sweep) | Next: [Length](node-length) >
