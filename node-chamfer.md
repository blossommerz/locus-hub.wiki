<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Chamfer

< Previous: [Fillet](node-fillet) | Next: [Array](node-array) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-chamfer.png" width="60" alt="Chamfer node icon">&nbsp;&nbsp;&nbsp;Chamfer (node)</h1>

*Bevel corners with straight edges (the straight cousin of Fillet); Edges = bevel segments per corner (1 = a flat bevel, higher = a faceted round).*

<p align="center"><a href="images/diagrams/node-chamfer-effect.png"><img src="images/diagrams/node-chamfer-effect.png" width="500" alt="Chamfer effect: a sharp rectangle (ghosted) with its corners cut flat, the Distance marked by a line from a corner perpendicular to the cut."></a></p>

<p align="center"><a href="images/diagrams/node-chamfer.png"><img src="images/diagrams/node-chamfer.png" width="334" alt="Chamfer node diagram"></a></p>

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Chamfer


## Inputs

- **Geometry** (any): the shape(s) whose corners to bevel.
- **Distance** (number): how far back each corner is cut, in **mm**.
- **Edges** (number): bevel segments per corner (1 = a flat bevel, higher = a faceted round).

## Outputs

- **Geometry** (any): the corner-beveled geometry.

< Previous: [Fillet](node-fillet) | Next: [Array](node-array) >
