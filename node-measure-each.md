<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Measure Each

< Previous: [Bounding Box](node-bounding-box) | Next: [Style Info](node-style-info) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-measure-each.png" width="60" alt="Measure Each node icon">&nbsp;&nbsp;&nbsp;Measure Each (node)</h1>

*One number per item, with the total, the smallest and the largest alongside.*

**Category:** [Data](nodes-data) | **Add menu:** Data > Measure Each

## Inputs

- **Geometry** (any): the items to measure. Every item gets its own reading.
- **By** (number, editable): which measurement to take - **Area** (holes subtracted), **X**, **Y**, **Radius**, **Angle**, **Perimeter**, **Width** or **Height**.

## Outputs

- **Values** (any): one number per item, **in the order the items arrived**. Wire into [Item at Index](node-item-at-index) to pull out a single reading.
- **Total** (number): the values added up.
- **Min** (number): the smallest.
- **Max** (number): the largest.

## What the Each is for

The other measure nodes answer once for whatever you hand them. This one answers
**per item**, so a lattice of two hundred tiles gives two hundred readings rather
than one. Values keeps the arrival order, so a reading and the item it came from
sit at the same index, and anything you sort or select by that reading stays
lined up with the geometry it describes.

Total, Min and Max come out of the same pass, so there is no need to wire the
list back into a second node to learn the range of what you just measured.

< Previous: [Bounding Box](node-bounding-box) | Next: [Style Info](node-style-info) >

## Related

- [Area](node-area) | [Length](node-length) | [Radius](node-radius) | [Angle](node-angle): the single-answer measurements.
- [Bounding Box](node-bounding-box): where Width and Height come from.
- [Item at Index](node-item-at-index): pull one reading out of the list.
- [Select by Area](node-filter-by-area): selecting on a measurement rather than reading it.
