# Fillet & chamfer

*Round corners with a tangent arc or bevel them flat, on both straight and curved edges, with smooth easing that chains cleanly.*

## Two ways to soften a corner

Locus gives you two corner treatments that work the same way you'd expect from a
CAD tool:

- **Fillet** — **rounds** a corner with a tangent arc of a radius you choose. The
  arc meets both edges smoothly, so the corner flows instead of turning sharply.
- **Chamfer** — **bevels** a corner with a flat cut instead of a curve. You set
  the cut size, and you can raise the edge count from a single flat facet up to a
  faceted, near-round bevel.

Both take a corner size — a radius for fillet, a cut distance for chamfer — and
apply it to the corners of your geometry.

## Works on straight and curved corners

You aren't limited to boxy corners. Fillet and chamfer both handle corners where
the edges are **lines or arcs** — line-to-line, line-to-arc, and arc-to-arc. On
a closed shape, every corner is treated; on an open path, the endpoints are left
alone.

> [!NOTE]
> If a corner can't accept a clean fillet or chamfer at the size you've asked for,
> Locus leaves that corner **sharp** rather than drawing something wrong. So a
> corner that stays pointed usually means there wasn't room for the requested size
> there.

## Easing, holding, and chaining

As you turn the size up, each corner grows smoothly — and this is where the
clamp-and-merge behavior matters:

- **It eases in.** The corner rounds or bevels gradually as the value rises.
- **It holds when it can't grow further.** Once a corner has grown as large as it
  can fit — where its cut would run into the neighboring corner — it settles into
  that just-touching shape and **stays** there as you keep increasing the value,
  instead of snapping back to a sharp corner.
- **It chains.** After a corner is fully eased, the leftover sliver of edge is
  cleaned up and merged into a single clean vertex. That means you can run a
  second operation on top — for example, **fillet after chamfer** — and it rounds
  every merged vertex normally, rather than doing nothing at the corners that
  were already maxed out.

> [!TIP]
> Combine the two for a softened bevel: chamfer a corner to a flat facet first,
> then fillet to round the new edges. Because the corners merge cleanly, the second
> pass behaves exactly as you'd expect.
