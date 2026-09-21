<!-- breadcrumb -->
[Home](Home) > Circles & arcs

< Previous: [Lines, rays & segments](lines) | Next: [Ellipses](ellipses) >

# Modeling - Drawing

<!-- /breadcrumb -->

# Circles & arcs

*Draw circles by center-and-point, by compass radius, or through three points, and sweep exact arcs.*

<p align="center"><a href="images/diagrams/circle-methods.png"><img src="images/diagrams/circle-methods.png" width="100%" alt="Three ways to build a circle. Circle: Center Point - a center and one point on the circle, joined by a radius spoke. Circle: Center Radius - the radius taken from another object: a source circle feeds its radius across to the new circle. Circle: 3 Points - the circumcircle passing through three points. The produced circle is blue; defining points and source geometry are dark."></a></p>

Circles and arcs in Locus are exact - they stay true circular geometry all the way through, rather than being approximated by many short edges. That precision is what lets booleans, offsets, and export come out clean.

## Circle by center and point

The most direct circle: click a center, then click a second point that sits on the circle. The distance between them is the radius. Because both are live points, dragging either one resizes or moves the circle, and anything built on it follows.

## Circle by center and radius (the compass)

The compass circle sets its radius from a **value** rather than a point on the circle. Click a center, then supply the radius in one of two ways:

- Type a **number**.
- Pull the radius from an existing object: click a segment (its length becomes the radius) or another circle or arc (its radius becomes the radius).

When you pull the radius from another object, the link stays live: resize that source and every compass circle built from it resizes too. This is the way to keep a family of circles locked to a shared, editable size.

## Circle through three points (circumcircle)

Click three points and Locus draws the one circle that passes through all of them - the circumcircle. Its center and radius are derived from the three points, so it stays live as you drag them. If the three points fall in a straight line there's no circle to draw, and that case is simply skipped.

## Circle: Apollonius

Click three things and Locus draws a circle that touches or passes through all of them. A **point** is passed through; a **line, segment, ray, circle or arc** is touched. Each pick has to be a different object.

<p align="center"><a href="images/diagrams/apollonius-cases.png"><img src="images/diagrams/apollonius-cases.png" width="100%" alt="Three worked cases of Circle: Apollonius, each showing every answer with one drawn solid and the rest dotted. Two lines and a circle, four solutions: a wedge formed by two lines with a small circle inside it, and the solid answer tucked against that circle where the wedge narrows. Three circles, eight solutions: three given circles of very different sizes scattered apart, with the solid answer wrapping the two larger ones and touching the lowest from outside. Two points and a line, two solutions: two dots above a horizontal line, a small solid circle through both dots resting on the line, and a much larger dotted circle through the same two dots meeting the line far to the right."></a></p>

There is usually more than one answer. After the third click a ghost follows your cursor through them: move it until the one you want is showing, then click. The circle stays associative and keeps **the solution you chose**, not whichever is nearest later.

The name is Apollonius of Perga, the Greek geometer who around 200 BC asked for a circle touching three given points, lines or circles.

## The Arc tool

<p align="center"><a href="images/diagrams/arc-winding.png"><img src="images/diagrams/arc-winding.png" width="70%" alt="The same center, start, and end points in both panels. Minor arc: winding the cursor the short way commits the shorter arc (the alternative, longer arc is shown dashed). Major arc: winding the long way commits the longer arc (the shorter one dashed). An arrow shows the winding direction along the committed arc."></a></p>

An arc is a partial circle. Click a center, then a start point, then **wind the cursor** to sweep the arc out to its end - the arc previews live as you move, and the click commits it. The radius comes from the center-to-start distance.

Winding is what gives you control over which way the arc goes. Sweep it the short way for the minor arc, or carry the cursor the long way around to commit the major arc. (When an arc is instead built from a fixed set of three points, it takes the short way between them.)

## Filling a circle or ellipse

A whole circle (or [ellipse](ellipses)) is a first-class **fillable** object - you don't have to wrap it in a region loop to give it a fill. Two ways to do it:

- Select the circle and use the **Region** tool, or
- Pick the **Fill** tool and click **inside** the circle.

Either way Locus fills the closed curve in place. Its Fill swatch then shows in the Layers style strip, its interior becomes click-selectable, and the fill **exports to SVG** (see [Exporting SVG](export-svg)). When circles nest, clicking with the Fill tool fills the **smallest** one enclosing the click.

> [!TIP]
> Because circles and arcs stay exact, a boolean between them round-trips as arcs - not as a polygon approximation - and offsets and SVG export stay exact too. Reach for real arcs rather than many-sided polygons whenever precision matters.

< Previous: [Lines, rays & segments](lines) | Next: [Ellipses](ellipses) >

## Related

- **In the node graph:** [Circle: Center Point](node-circle-center-point) | [Circle: Center Radius](node-circle-center-radius) | [Circle: 3 Points](node-circle-3-points) | [Arc](node-arc) - build the same circles and arcs as nodes.
