<!-- breadcrumb -->
[Home](Home) > Rectangles & squares

< Previous: [Compass & straightedge](compass-straightedge) | Next: [Constraining with Shift](constrain) >

# Modeling - Drawing

<!-- /breadcrumb -->

# Rectangles & squares

*Building rectangles and squares in Locus, and how each tool places its points.*

<p align="center"><a href="images/diagrams/rectangle-methods.png"><img src="images/diagrams/rectangle-methods.png" width="100%" alt="Three placement methods, numbered by click order. Rectangle: XY-Aligned - click two opposite corners (1, 2); stays axis-aligned. Rectangle: Directed - click two adjacent corners (1, 2) to set a tilted edge, then a third click sets the width. Square - click two adjacent corners (1, 2); the equal side is locked at 90 degrees automatically, shown by a right-angle marker and equal-length ticks."></a></p>

Locus gives you a couple of ways to lay down four-sided shapes, each suited to a different way of thinking about the shape you want. This page covers the rectangle and square tools.

## Rectangles

There are two rectangle tools, and the difference is which corners you click.

The **XY-aligned rectangle** stays square to the horizontal and vertical axes. You place it by clicking **two opposite corners** - one corner and the corner diagonally across from it. Whatever you drag, the sides stay aligned to the grid.

The **directed rectangle** can sit at any angle. You place it by clicking **two adjacent corners** - that first edge sets both the length and the tilt of the rectangle - and then setting the width of the opposite side. You can set that width two ways: by clicking a **through point** that the far edge should pass through, or by typing a **width value** directly. This is the tool to reach for when you want a rectangle rotated off the grid.

## Squares

The **square** tool works like the directed rectangle's first two clicks, but the shape is locked square. You click **two adjacent corners** to set one side, and the other side is turned a fixed 90 degrees from it - so the width always matches the side length automatically. No third click needed.

> [!TIP]
> You can also get a true square straight from the XY-aligned rectangle by holding **Shift** while you place the second corner - it forces equal width and height. See [Constraining creation with Shift](constrain).

## Rectangles and squares are outlines, not fills

Rectangles and squares draw as an **outline group**, not a filled block of color. Each one is a tidy bundle of its four corner points and four boundary segments, kept together as a group. This matches Locus's "draw the curves, fill on demand" approach - you get editable outline geometry you can fill later if you want, rather than a solid region forced on you up front.

Because the corners are real points, you can drag any corner to resize, and the shape stays a proper rectangle as you do. Deleting the rectangle removes its whole group cleanly. A rectangle with zero width or height is rejected, so you can't accidentally create a flat one.

< Previous: [Compass & straightedge](compass-straightedge) | Next: [Constraining with Shift](constrain) >

## Related

- **In the node graph:** [Rectangle: XY-Aligned](node-rectangle-xy-aligned) | [Rectangle: Directed](node-rectangle-directed) | [Square](node-square) - build the same rectangles as nodes.
