<!-- breadcrumb -->
[Home](Home) > Fit Curve

< Previous: [The Layers panel](layers-panel) | Next: [File](menu-file) >

# Layers

<!-- /breadcrumb -->

# Fit Curve

*Set how full or how flat a selected span is, as one number, from the sidebar.*

**Panel:** the sidebar, above the style strip  |  **In depth:** [Segments](segments)

> [!NOTE]
> **Beta 5.** This panel arrives in Beta 5, so it is not in Beta 3, the build
> that ships today.

Fit Curve works on a **span**: the piece of a [spline](splines) between two
anchors. Rather than dragging two handles until the curve looks right, it sets
both at once from a single number.

## Selecting a span

- **Click a span** to select it.
- **Shift-click** another to extend the selection.

A span counts as selected when **both of its end anchors are selected**, or when
**one of its own handles is**. So a selection you made for another reason often
already names the spans you want.

## What the percentage means

Take the two end tangents of the span and run them until they meet. The
percentage is **how far along each tangent the handle sits**, as a fraction of
the whole distance to that meeting point.

- A **low** number pulls the handles in, and the span runs flatter.
- A **high** number pushes them out, and the span bows further.

**55 percent is a circular arc.** That is the number worth remembering, because
it is the one that makes a quarter turn look like part of a circle rather than
like a drawn curve. The exact figure is 4/3 x (sqrt2 - 1), which is 0.5522847,
so 55 reads as round because it very nearly is.

## Presets

**Option plus 1 through 8** sets the value straight from the keyboard, so a run
of spans can be brought to the same fullness without going back to the panel
between them.

## Where the panel sits

In the right-hand panel, above the style blocks, and **it folds**: click the Fit
curve header to collapse it. The block also appears only when the selection
gives it something to show. See [the Layers panel](layers-panel) for how the
four blocks behave.

## Related

- [Segments](segments): the gestures that reshape a span by hand, including the tension drag.
- [Splines](splines): anchors, handles and spans.
- [The Pen](draw-pen): drawing a span in the first place, and editing with the Pen in hand.
- [Circles & arcs](circles-arcs): when a real arc is the better answer than a curve that looks like one.

< Previous: [The Layers panel](layers-panel) | Next: [File](menu-file) >
