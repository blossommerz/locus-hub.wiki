<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Select by Area

< Previous: [Separate by Type](node-separate-by-type) | Next: [Select by Boundary](node-select-by-boundary) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-filter-by-area.png" width="60" alt="Select by Area node icon">&nbsp;&nbsp;&nbsp;Select by Area (node)</h1>

*Keep or reject closed regions by area. Points and open curves always pass through to Selected.*

<p align="center"><a href="images/diagrams/node-filter-by-area-effect.png"><img src="images/diagrams/node-filter-by-area-effect.png" width="500" alt="Four regions of different sizes; the two mid-sized ones are kept in region orange, the too-small and too-big ones greyed out."></a></p>

<p align="center"><a href="images/diagrams/node-filter-by-area.png"><img src="images/diagrams/node-filter-by-area.png" width="334" alt="Select by Area node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Select by Area


Routes each closed region to **Selected** or **Unselected** by its area. Set a **Min** to drop slivers, a **Max** to drop the big pieces, or both to keep a band. **Max Area 0** means no upper bound. Loose points and open curves aren't areas, so they always fall through to Selected.

Min and Max are inline-editable on the node face - double-click and type, no wiring needed.

## Inputs

- **Geometry** (any): the geometry to filter by region area.
- **Min Area** (number, editable: default 0) - the smallest area to keep, in **mm2**.
- **Max Area** (number, editable: default 0; 0 = no upper bound) - the largest area to keep, in **mm2**.

## Outputs

- **Selected** (any): regions in range, plus all points and open curves.
- **Unselected** (region): regions out of range.

## What it is for

Sorts a pile of regions into the ones worth keeping and the ones that are not, usually after a boolean has left slivers behind that are too small to matter.

Both outputs are live, so nothing is thrown away. Wire Unselected up as well to see exactly what the threshold is catching before you commit to a number.


< Previous: [Separate by Type](node-separate-by-type) | Next: [Select by Boundary](node-select-by-boundary) >
