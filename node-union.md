<!-- breadcrumb -->
[Home](Home) > [Combine](nodes-combine) > Union

< Previous: [Auto Region](node-auto-region) | Next: [Intersect](node-intersect) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-union.png" width="60" alt="Union node icon">&nbsp;&nbsp;&nbsp;Union (node)</h1>

*Merge two regions A and B into one.*

<p align="center"><a href="images/diagrams/node-combine-union-effect.png"><img src="images/diagrams/node-combine-union-effect.png" width="420" alt="Two overlapping circular regions merged into one; the outer boundary is the result, in region orange, the originals shown as neutral outlines."></a></p>

<p align="center"><a href="images/diagrams/node-union.png"><img src="images/diagrams/node-union.png" width="334" alt="Union node diagram"></a></p>

**Category:** [Combine](nodes-combine) | **Add menu:** Combine > Union


## Inputs

_Inputs grow as you wire them in - this node adds sockets as you connect._

## Outputs

- **Region** (region): A and B merged into one region.

**A list in is one shape out.** Given a list of shapes rather than two wired
sockets, the node folds the whole list into a single union rather than handing
back the first item.

The list is folded **one shape at a time**, which shows up in one case worth knowing:
a shape that has been reversed now merges with the shapes it overlaps instead of
canceling against them, so a union no longer comes back with a hole in it.

## What it is for

Fuses overlapping regions into one. Where they overlap the shared boundary disappears, so what comes out has a single outline rather than two stacked shapes.

Order does not matter. Both inputs have to be regions, so run [Region: Curves](node-region) first if you have loose curves. Regions that do not touch come through as separate pieces rather than being forced together.


< Previous: [Auto Region](node-auto-region) | Next: [Intersect](node-intersect) >

## Related

- **In the modeling view:** [Union](combine-union) - apply the same union directly on the canvas.
- [Intersect](node-intersect): keep only the overlap | [Difference](node-difference) - subtract one from the other | [Region: Curves](node-region) - make the regions to combine.
- [Regions & booleans](regions-booleans) | [Combine nodes](nodes-combine)
