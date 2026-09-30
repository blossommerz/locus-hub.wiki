<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Select Alternating

< Previous: [Select by Pattern](node-keep-by-pattern) | Next: [Select by Condition](node-select-by-condition) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-select-alternating.png" width="60" alt="Select Alternating node icon">&nbsp;&nbsp;&nbsp;Select Alternating (node)</h1>

*Sort the faces of a pattern so no two that touch are alike.*

<p align="center"><a href="images/diagrams/node-select-alternating-effect.png"><img src="images/diagrams/node-select-alternating-effect.png" width="500" alt="A square grid two-coloured as a counterchange, beside a hex cluster needing three classes."></a></p>

<p align="center"><a href="images/diagrams/node-select-alternating.png"><img src="images/diagrams/node-select-alternating.png" width="334" alt="Select Alternating node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Select > Select Alternating

## Inputs

- **Geometry** (any): the faces to sort.
- **Classes** (number, editable, default 2): how many groups to sort into.
- **Class** (number, editable, default 0): which group comes out of Selected.
- **Corner Touch** (boolean): whether two faces meeting at only a corner count as touching.
- **Divide by**: a pulldown, set to wedges. Wedges, rings or rows. Wire something in and the node graph chooses instead.
- **Tolerance** (number, editable, default 0.001): how close two edges must be to count as shared.

## Outputs

- **Selected** (any): the faces in the class you asked for.
- **Unselected** (region): all the rest.
- **Class** (any): the class number of each face, for driving other nodes.
- **Classes** (number): how many classes it actually used.

## What it is for

Give it the faces of a pattern and it sorts them so no face sits beside another of its own class. Where a two-class answer exists you get a counterchange; where one does not, it uses three or four.

Wire Selected and Unselected into different [Style](node-style) nodes and the pattern colors itself, with the alternation worked out from the geometry rather than picked by hand. Every time the pattern changes, the sorting follows.

## Classes is exact

Ask for more classes than the pattern needs and it splits them further to reach the number. Ask for fewer than it needs and it uses as many as it must, because the rule that no two touching faces match comes first. The **Classes** output tells you what it settled on.

## Corner Touch

Two faces that meet along an edge always count as touching. Two that meet at a single point are the awkward case, and this switch decides. Turn it on and a checkerboard's diagonal neighbors are forced apart, which usually costs you more classes.

< Previous: [Select by Pattern](node-keep-by-pattern) | Next: [Select by Condition](node-select-by-condition) >

## Related

- [Select by Condition](node-select-by-condition): split on a measurement instead of on adjacency.
- [Style](node-style): what the two streams usually feed.
