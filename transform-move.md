<!-- breadcrumb -->
[Home](Home) > [Transform](menu-transform) > Move

< Previous: [Transform](menu-transform) | Next: [Scale](transform-scale) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-edit-move.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Move (tool)</h1>

*Translate the selected free points.*

<p align="center"><a href="images/diagrams/node-move-effect.png"><img src="images/diagrams/node-move-effect.png" width="480" alt="An L-shape and a faded copy translated by an offset vector labeled From and To."></a></p>

**Menu:** Transform > Move  |  **Node:** [Move](node-move)  |  **In depth:** [Transform tools](transform-tools)

Select the geometry, then drag - Locus translates every selected free point by the same offset. Points pinned to other objects follow their own rules.

Move shifts points, not objects. It takes the free points in your selection and offsets them, and everything built on those points re-solves and follows.

Run **Select Roots** on an object first to find the points you can actually move. Without it you may have selected a shape whose position is entirely determined by something else, and nothing will budge.

You can type exact values instead of dragging: press a number key during the flow to open a value box for dx and dy.

< Previous: [Transform](menu-transform) | Next: [Scale](transform-scale) >

## Related

- **In the node graph:** [Move](node-move) - apply the same move as a node.
