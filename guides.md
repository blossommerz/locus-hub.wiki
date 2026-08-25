<!-- breadcrumb -->
[Home](Home) › Guides

‹ Previous: [Rulers](rulers) | Next: [Reference images](reference-images) ›

# Annotation

<!-- /breadcrumb -->

# Guides

*Drag reference lines onto the canvas to align and snap your construction against.*

<p align="center"><a href="images/diagrams/rulers-guides-guides.png"><img src="images/diagrams/rulers-guides-guides.png" width="560" alt="The modeling window with a vertical and a horizontal cyan guide line. One guide is being dragged down out of the top ruler band with the cursor; a filled blue dot marks a point snapping to a guide, and a blue circle-and-cross marks a crossing where the two guides meet."></a></p>

A guide is a straight reference line you place on the canvas to line things up against. A horizontal guide runs left-to-right at a fixed height; a vertical guide runs up-and-down at a fixed position. Guides are non-printing helpers — they don't become geometry, nothing you build depends on them, and they're left out of SVG export. They stick with your file, though: they save, undo, can be selected, and appear in the Layers panel like other objects.

### Making a guide

Turn on rulers first (View ▸ Show Rulers), then drag inward from a ruler:

- Press inside the **top** ruler band and drag down to pull out a **horizontal** guide.
- Press inside the **left** ruler band and drag in to pull out a **vertical** guide.

The guide follows your cursor and drops where you release. Release back over the ruler band and it's discarded. Guides draw as thin cyan lines over your geometry, and you can hide or show them all with View ▸ Show Guides (remembered between sessions) — or with **⌘;** without leaving the keyboard.

You don't have to place a guide by eye. When you create one, you can **type an exact coordinate** for where it lands — the X for a vertical guide, the Y for a horizontal one, in your current unit — instead of dragging it off the ruler and nudging it into place. Handy when you already know the position you want.

### Adjusting and removing

- **Reposition:** select a guide and drag it to a new spot.
- **Type an exact position:** open a guide in the Layers panel and edit its coordinate directly — X for a vertical guide, Y for a horizontal one, in your current unit. Since guides are hand-placed, this value is always editable.
- **Lock them all:** press **⌘⇧;** to lock every guide at once (or unlock them all if any are already locked) — a quick way to freeze your alignment lines so you don't nudge one while working, then free them again. A locked guide still snaps; it just can't be dragged.
- **Delete:** remove it like any other object.

### Snapping to guides

Turn on Edit ▸ Snap to Guides (it sits alongside Snap to Points and Snap to Intersections) and new points will latch onto nearby guides as you place or drag them — the x pulls onto the nearest vertical guide, the y onto the nearest horizontal one, each independently. It works both while placing an object and while dragging a free point. Point and intersection snaps take priority over guide snaps when several are in range. Show Guides has to be on for guide-snapping to apply, and the toggle resets each session.

You get visual confirmation when a snap catches:

- A plain snap onto one guide shows a filled blue dot.
- A snap that lands on a genuine **crossing** shows a circle-and-cross marker — the same mark used for regular intersections. A crossing is either two guides meeting, or a guide crossing a piece of your construction.

> [!TIP]
> Because a guide's line is treated as infinite, you can snap to where it crosses one of your curves and drop a real point there — a quick way to mark an alignment without building extra construction.

> [!NOTE]
> Dragging guides in requires rulers to be visible. If you can't pull one out, check that View ▸ Show Rulers is on. See [Rulers](rulers).
