<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Explode Line

< Previous: [Explode Segment](node-explode-segment) | Next: [Explode Ray](node-explode-ray) >

# Node Library

<!-- /breadcrumb -->

<h1>Explode Line (node)</h1>
<!-- icon pending: images/icons/node-explode-line.png - Blossom to design + upload -->

*An infinite line's two defining points (Point 1, Point 2).*

<p align="center"><a href="images/diagrams/node-explode-line-effect.png"><img src="images/diagrams/node-explode-line-effect.png" width="460" alt="An infinite line with its two defining points extracted as accent points, Point 1 and Point 2, the line running past them."></a></p>

<p align="center"><a href="images/diagrams/node-explode-line.png"><img src="images/diagrams/node-explode-line.png" width="334" alt="Explode Line node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Explode Line


An infinite construction line is drawn far past its two defining points, but it remembers them - Explode Line returns those **original** two points, not the far-extended ends. (If a line has no stored defining points, it falls back to the drawn endpoints.)

> [!NOTE]
> The input socket is typed `any` (grey wildcard), not line-specific - see [Explode Segment](node-explode-segment) for why the whole Explode family works this way.

## Inputs

- **Line** (any): the infinite line to break apart.

## Outputs

- **Point 1** (point): the line's first defining point.
- **Point 2** (point): the line's second defining point.

< Previous: [Explode Segment](node-explode-segment) | Next: [Explode Ray](node-explode-ray) >
