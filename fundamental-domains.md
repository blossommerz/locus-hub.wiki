# Fundamental domains

*The smallest region a symmetry group repeats — the patch you actually draw your motif into.*

Every repeating pattern is really one small patch of drawing, copied and flipped and turned by the group's rules until it fills the plane. That smallest patch — the piece that, once you have it, determines everything else — is the **fundamental domain**. For `p4m` it's a little 45° right triangle; for other groups it's a different shape. The whole pattern is nothing more than that one region reflected and rotated into place.

## You design *into* the domain

This is the key habit. You don't draw a finished tile and hope it lines up. You draw your motif **inside the fundamental domain**, and the group's symmetry does the rest — meeting the copies edge to edge with no seam and no overlap, automatically, because the domain is exactly the region the symmetry acts on.

A wallpaper-group cluster does not hand you a finished tiling to decorate. It hands you the live domain to build against. Get the motif right in that one patch and the full [Pattern](wallpaper-groups) falls out correctly.

## What the cluster gives you

Every symmetry cluster outputs the same three things, in the same shape, so you can swap one group for another without rewiring downstream work:

- **Domain** — the boundary of the fundamental region as a closed patch. This is your draw-here area, and it's also what later stages clip and tile against.
- **Points** — the domain's defining corners, as real draggable anchors. On a parametric cell, dragging a corner reshapes the domain and its guides live.
- **Guides** — the group's symmetry made visible: the mirror lines drawn as full axes crossing the domain (not just tracing an edge), plus the rotation centres marked as points.

> [!NOTE]
> All three outputs are always computed — there are no on/off toggles. You simply wire the one you need; an output nobody uses is never drawn. Hooking up a socket is how you select it.

The mirror guides are drawn as **extended lines** that run past the domain's edges on both ends. That's deliberate: a mirror axis should read as an axis crossing the region, not as a duplicate of the boundary sitting right on top of it.

## Domain squaring — a practical step

A hand-drawn domain is almost never perfectly square. A domain tilted by even a hair, or whose edges don't span a whole number of pattern repeats, causes trouble downstream: neighbouring copies stop lining up exactly, and steps that rely on matching seams (like welding copies into one continuous shape, or warping the pattern around a ring) leave visible gaps.

The fix is **domain squaring**: nudge the domain's corners to a clean, axis-aligned rectangle that spans an exact number of repeats. It's a small move — often a fraction of a unit per corner — but it's what makes copy boundaries truly coincide so they merge cleanly. When a pattern won't close up or weld the way you expect, square the domain first.

> [!TIP]
> If you're building for laser cutting or any output where edges must meet exactly, square the domain before you start refining the motif. It's much easier than chasing gaps later.

## Related

- [The 17 wallpaper groups](wallpaper-groups) — the groups whose domains these are.
