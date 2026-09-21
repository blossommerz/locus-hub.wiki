<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Array

< Previous: [Chamfer](node-chamfer) | Next: [Array: Directed](node-array-directed) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-array.png" width="60" alt="Array node icon">&nbsp;&nbsp;&nbsp;Array (node)</h1>

*Copy geometry into a countX x countY grid at Spacing X / Y.*

<p align="center"><a href="images/diagrams/node-array-effect.png"><img src="images/diagrams/node-array-effect.png" width="560" alt="Array effect: an L-shape repeated into a 3-by-2 grid, with Spacing X and Spacing Y dimensions emanating from the original's lower-left corner."></a></p>

<p align="center"><a href="images/diagrams/node-array.png"><img src="images/diagrams/node-array.png" width="334" alt="Array node diagram"></a></p>

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Array


## Inputs

- **Geometry** (any): the shape to tile across the grid.
- **Count X** (number): number of columns.
- **Count Y** (number): number of rows.
- **Spacing X** (number): horizontal distance between cells, in **mm**.
- **Spacing Y** (number): vertical distance between cells, in **mm**.
- **Center** (on/off): off (default) grows the grid in one direction from the anchor; on centers the grid on the anchor.
- **Weld** (on/off): fuse touching copies into merged regions.
- **Weld Tol** (number): the distance tolerance for welding.

## Outputs

- **Geometry** (any): the grid of copies as a list, each cell its own group.

< Previous: [Chamfer](node-chamfer) | Next: [Array: Directed](node-array-directed) >
