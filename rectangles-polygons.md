# Rectangles, squares & polygons

*Building rectangles, squares, and polygons in Locus, and how each tool places its points.*

Locus gives you a few ways to lay down four-sided and many-sided shapes, each suited to a different way of thinking about the shape you want. This page covers the rectangle and square tools and the polygon tool.

## Rectangles

There are two rectangle tools, and the difference is which corners you click.

The **XY-aligned rectangle** stays square to the horizontal and vertical axes. You place it by clicking **two opposite corners** — one corner and the corner diagonally across from it. Whatever you drag, the sides stay aligned to the grid.

The **directed rectangle** can sit at any angle. You place it by clicking **two adjacent corners** — that first edge sets both the length and the tilt of the rectangle — and then setting the width of the opposite side. You can set that width two ways: by clicking a **through point** that the far edge should pass through, or by typing a **width value** directly. This is the tool to reach for when you want a rectangle rotated off the grid.

## Squares

The **square** tool works like the directed rectangle's first two clicks, but the shape is locked square. You click **two adjacent corners** to set one side, and the other side is turned a fixed 90° from it — so the width always matches the side length automatically. No third click needed.

> [!TIP]
> You can also get a true square straight from the XY-aligned rectangle by holding **Shift** while you place the second corner — it forces equal width and height. See [Constraining creation with Shift](constrain).

## Rectangles and squares are outlines, not fills

Rectangles and squares draw as an **outline group**, not a filled block of color. Each one is a tidy bundle of its four corner points and four boundary segments, kept together as a group. This matches Locus's "draw the curves, fill on demand" approach — you get editable outline geometry you can fill later if you want, rather than a solid region forced on you up front.

Because the corners are real points, you can drag any corner to resize, and the shape stays a proper rectangle as you do. Deleting the rectangle removes its whole group cleanly. A rectangle with zero width or height is rejected, so you can't accidentally create a flat one.

## The polygon tool

The **polygon** tool turns an ordered set of points into a closed, filled region. You give it a sequence of points and it joins them in order with straight edges, then closes the loop from the last point back to the first. This is the general-purpose way to build an arbitrary many-sided shape — any outline you can describe as a list of corners.

> [!NOTE]
> The polygon tool builds its shape from whatever points you feed it in order, so the sequence of points is the shape. It fills the enclosed area, unlike the rectangle and square outlines above.
