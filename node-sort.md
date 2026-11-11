<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Sort

< Previous: [Shift](node-shift) | Next: [Reorder by Location](node-reorder-by-location) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-sort.png" width="60" alt="Sort node icon">&nbsp;&nbsp;&nbsp;Sort (node)</h1>

*Order items by a geometric key.*

<p align="center"><a href="images/diagrams/node-sort.png"><img src="images/diagrams/node-sort.png" width="334" alt="Sort node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Sort

## Inputs

- **Geometry** (any): the list to sort.
- **By** (number, editable: default 0) - the sort key: **0** Area | **1** X | **2** Y | **3** Radius (distance from origin) | **4** Angle (about origin) | **5** Name.
- **Descending** (boolean): flip the order so the largest / last-by-key comes first.

## Outputs

- **Geometry** (any): the same items, reordered by the key.

## A plain list of values sorts too

Sort takes a **list of values** as well as geometry, which is the thing most people try
first.

- Numbers sort **numerically**; anything else sorts **by its text**.
- **Descending flips it**, exactly as it flips geometry.
- **By is ignored on that path.** The value is the key, so there is nothing to choose.
- [Item at Index](node-item-at-index) **0** and **-1** then hand you the smallest and
  the largest.

## What Sort is for

Reorders a list by a **measured property** rather than by position - area, position (X or Y), distance from the origin, angle around it - or by **name**. Type the key's number into **By**; flip **Descending** to reverse the direction.

## The keys

**0 Area.** Every contour's area added up, with the sign thrown away, so a region with a hole in it counts the hole's area on top rather than subtracting it. Sort by Area and a downstream [Select Range](node-keep-range) can grab the three biggest faces, or drop the slivers off the bottom.

**1 X.** Left to right, by the item's measured point.

**2 Y.** The same, up the other axis.

**3 Radius.** The measured point's straight-line distance from the origin, so a scattered field comes out in rings, innermost first.

**4 Angle.** The measured point's angle about the origin. It runs from due right and wraps at due left, which is where a ring built this way starts and ends. Sorting by Angle is the quick way to put a scattered set of points or tiles into a clean go-around order before wiring them into a [Region: Points](node-polygon) or [Place](node-place) - the difference between a tidy ring and a tangle.

**5 Name.** The name a shape carries out of the model window, the one the Layers panel shows. Two things are worth knowing before you use it:

- **It reads numbers as numbers.** `Cir2` comes before `Cir10`, not after it, which is what you want and not what a plain alphabetical sort would do. Case is ignored.
- **Items with no name go last**, keeping the order they arrived in. Points and anything built in the node graph have no name, so they settle at the end as a block rather than being shuffled against each other.

**Descending** reverses the whole run, so on Name the unnamed block moves to the front.

### The single point the middle four measure

X, Y, Radius and Angle do not use a bounding box, and not a true area centroid either. Each item is first reduced to **one point: the average of its own defining points** - every curve endpoint, plus any loose points, with an arc contributing its two end positions.

That is usually what you expect, and once it is not: a **full circle** is one closed arc whose start and end sit at the same place on the rim, so it reduces to a point on its rim rather than its center. Two concentric circles therefore do not tie, and a ring of circles sorts by where each one's rim point falls, not by where its center is.

< Previous: [Shift](node-shift) | Next: [Reorder by Location](node-reorder-by-location) >

## Related

- [Reverse](node-reverse) | [Shift](node-shift): the other list-order nodes
- [Area](node-area): the measure behind the Area key
- [Select Range](node-keep-range): take the top-N after sorting
- [Lists & collections](lists-collections): how a list travels one wire
