<!-- breadcrumb -->
[Home](Home) > [Combine](nodes-combine) > Intersect

< Previous: [Union](node-union) | Next: [Difference](node-difference) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-intersect.png" width="60" alt="Intersect node icon">&nbsp;&nbsp;&nbsp;Intersect (node)</h1>

*Keep only the area common to regions A and B.*

<p align="center"><a href="images/diagrams/node-combine-intersect-effect.png"><img src="images/diagrams/node-combine-intersect-effect.png" width="420" alt="Two overlapping regions; only the lens-shaped overlap is kept as the result in region orange."></a></p>

<p align="center"><a href="images/diagrams/node-intersect.png"><img src="images/diagrams/node-intersect.png" width="334" alt="Intersect node diagram"></a></p>

**Category:** [Combine](nodes-combine) | **Add menu:** Combine > Intersect


## Inputs

_Inputs grow as you wire them in - this node adds sockets as you connect._

## Outputs

- **Region** (region): the overlapping area of A and B.

## What it is for

Keeps only the area two regions share, discarding everything outside the overlap. The usual way to trim a pattern to a frame: wire the pattern and the outline you want it to fit inside, and everything beyond the outline is gone.

Order does not matter, unlike [Difference](node-difference). Both inputs have to be regions, so run [Region: Curves](node-region) first if you have loose curves. No overlap means no output.


< Previous: [Union](node-union) | Next: [Difference](node-difference) >

## Related

- **In the modeling view:** [Intersect](combine-intersect) - apply the same intersection directly on the canvas.
- [Union](node-union): merge both | [Difference](node-difference) - subtract one from the other | [Region: Curves](node-region) - make the regions to combine.
- [Regions & booleans](regions-booleans) | [Combine nodes](nodes-combine)
