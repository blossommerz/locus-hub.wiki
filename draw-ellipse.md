<!-- breadcrumb -->
[Home](Home) > [Draw](menu-draw) > Ellipse: Center + Axes

< Previous: [Compass: Radius](draw-compass-radius) | Next: [Elliptical Arc](draw-elliptical-arc) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-tool-ellipse.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Ellipse: Center + Axes (tool)</h1>

*An ellipse from center, a major-axis point, and a minor-axis point.*

<p align="center"><a href="images/diagrams/node-draw-ellipse-effect.png"><img src="images/diagrams/node-draw-ellipse-effect.png" width="420" alt="An ellipse defined by three clicks: center, a major-axis point, and a minor-axis point, with dashed axes."></a></p>

**Menu:** Draw > Ellipse: Center + Axes  |  **Node:** [Ellipse](node-ellipse)  |  **In depth:** [Ellipses](ellipses)

Three clicks: the center, a point out along one axis, then a point that sets the other.

The second click does double duty. Its distance from the center is one radius, and its **direction is the whole ellipse's orientation**, so that click is where you decide which way the ellipse leans. Everything after it is measured against that.

**The third click is a distance, not a position.** Only its perpendicular distance from the first axis is read, so you do not have to find the far end of the second axis and click it exactly. Click anywhere that looks the right amount off the axis and the ellipse comes out that fat. This is the same idea as the third click on [Rectangle: Directed](draw-rect-directed), and it is worth knowing because aiming at a corner that does not exist is the slow way to work.

All three points stay live, and each one does a distinct job: move the center and the ellipse moves; move the second point and it rotates and changes one radius; move the third and it only changes the other radius.

## Major and minor follow your clicks, not the shape

The tool calls your second click the major axis and the third the minor one, and it does not check whether that is true. Click a short first axis and a long second one and you get a perfectly good ellipse whose so-called major axis is the shorter of the two.

Nothing downstream minds, but two things read those names, so it is worth knowing which is which: the [Ellipse](node-ellipse) node labels its inputs the same way, and an [Elliptical Arc](draw-elliptical-arc) measures its start and end around the ellipse from the major-axis direction. If an arc on an ellipse starts somewhere you did not expect, this is usually why.

An ellipse with either radius at zero is not a shape, so nothing is made. The tool simply waits for a third click it can use.

Points can ride on an ellipse like any other curve: drop one on it and it binds, sliding around the ellipse and following it when any of the three drivers moves.

< Previous: [Compass: Radius](draw-compass-radius) | Next: [Elliptical Arc](draw-elliptical-arc) >

## Related

- **In the node graph:** [Ellipse](node-ellipse) - build the same ellipse as a node.
- [Ellipses](ellipses): how an ellipse is defined here and what it can carry.
- [Elliptical Arc](draw-elliptical-arc): a piece of one, and where its ends are measured from.
