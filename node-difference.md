<!-- breadcrumb -->
[Home](Home) > [Combine](nodes-combine) > Difference

< Previous: [Intersect](node-intersect) | Next: [Split Regions](node-split) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-difference.png" width="60" alt="Difference node icon">&nbsp;&nbsp;&nbsp;Difference (node)</h1>

*Region A minus region B.*

<p align="center"><a href="images/diagrams/node-combine-difference-effect.png"><img src="images/diagrams/node-combine-difference-effect.png" width="420" alt="Region A minus region B: the crescent of A that B does not cover, kept as the result in region orange."></a></p>

<p align="center"><a href="images/diagrams/node-difference.png"><img src="images/diagrams/node-difference.png" width="334" alt="Difference node diagram"></a></p>

**Category:** [Combine](nodes-combine) | **Add menu:** Combine > Difference


## Inputs

_Inputs grow as you wire them in - this node adds sockets as you connect._

## Outputs

- **Region** (region): subject A with B subtracted.

## What it is for

Cuts one region out of another: whatever B covers is removed from A, and what is left of A comes out.

Order matters here, unlike [Union](node-union) and [Intersect](node-intersect). The first region wired in is the one being cut; swap the two and you get the opposite piece. Both inputs have to be regions, so run [Region: Curves](node-region) first if you have loose curves.


< Previous: [Intersect](node-intersect) | Next: [Split Regions](node-split) >

## Related

- **In the modeling view:** [Difference](combine-difference) - apply the same difference directly on the canvas.
- [Union](node-union): merge both | [Intersect](node-intersect) - keep only the overlap | [Region: Curves](node-region) - make the regions to combine.
- [Regions & booleans](regions-booleans) | [Combine nodes](nodes-combine)
