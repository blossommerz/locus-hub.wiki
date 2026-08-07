# Your first pattern

*A short hands-on walkthrough — build a small construction and watch it stay live.*

This walkthrough builds a tiny construction by hand and shows the two ideas that make Locus tick: geometry stays **associative** — it updates the moment its inputs move — and a point can be **pinned to a curve** so it slides along it. It assumes a fresh, blank document, and precision doesn't matter yet.

## Draw two points and a circle

1. Choose **Draw ▸ Points** and click twice on the canvas to drop two points. Then press **Esc**.

> [!IMPORTANT]
> **Press Escape between commands.** Escape does two things: it finishes the tool you're in, *and* it clears your current selection. That second part matters — most Locus commands will pick up whatever geometry you already have selected and use it as their input if they can, so a leftover selection can quietly feed into your next command and change what it does. Pressing **Esc** first gives each command a clean slate. Build the habit now: **command → Escape → next command.**

2. Choose **Draw ▸ Circle: Center Point**. Click the first point to set the center, then the second point to set the radius — a circle appears, passing through that second point. Then press **Esc**.

## Watch it stay connected

Grab either point and move it. The circle follows — drag the center and the whole circle slides; drag the outer point and the circle grows or shrinks. That's **associativity**: the circle remembers it's defined by those two points, so it updates whenever they do.

## Pin a point to the circle

1. Press **Esc** to clear any selection, then choose **Draw ▸ Segment**.
2. Click the point that sits **on** the circle, then click **anywhere along the circle itself** for the segment's far end. Because that second click lands on the circle, Locus binds the new point to it — a **glider** — and draws a segment between the two points. Then press **Esc**.

## Watch the glider stay locked

Grab the new point and move it. Instead of moving freely, it **slides along the circle** — it's locked to that curve, not to a fixed spot in space.

Now drag the original outer point again to resize the circle. The glider stays on the circle as it changes size — it's attached to the curve, so it travels wherever the curve goes.

That's the whole idea in one small sketch: every object remembers what defines it, and a point can ride a curve wherever that curve leads.
