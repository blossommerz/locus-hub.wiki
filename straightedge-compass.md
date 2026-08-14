# Straightedge & compass construction

*The paper-geometry move: draw a full line or circle, tick only the crossings you care about, and let the rest disappear.*

Classical compass-and-straightedge constructions clutter up fast — every step leaves a whole line or circle on the page when all you needed was one crossing. Locus's straightedge-and-compass tools keep the **crossings** and tidy the **hosts** away.

The idea: draw a construction line or circle, click the intersections worth keeping to drop **ticks** on them, then finish — the full host retires into a hidden helper group, leaving just your ticks.

## The three tools

All three live in the **[Draw menu](menu-draw)** (and the command palette):

- **Straightedge** — a construction **line** through two points.
- **Compass** — a construction **circle** from a center and a point on it.
- **Compass: Radius** — a construction circle from a center and a **size source** (an existing circle, arc, or segment sets the radius).

## The flow

1. **Draw the host.** Pick a tool and place its points — the host previews dashed, the same look as a shape mid-draw.
2. **Tick the crossings.** Click where the host crosses other geometry. Each click drops a short **tick** mark centered on that crossing.
3. **Finish** with **Esc** or **Enter.** The host — its line/circle, its defining points, and every crossing you ticked — retires into a standing hidden helper group ("Hidden Lines" / "Hidden Circles"). Only the ticks stay visible.

## Ticks are real geometry

A tick isn't a special annotation — it's an ordinary short **segment** (straightedge) or **arc** (compass) whose endpoints ride the host. So a tick **styles, layers, exports, and deletes** like any other segment or arc, and it stays live on its host: move what the host was built from and the tick follows.

In the Layers panel a tick reads as **tick (segment)** or **tick (arc)** so you can tell it from ordinary geometry.

## Snapping to a hidden host

Even after the host is hidden, it stays a **live snap target** — you can still snap new points onto it and onto its crossings. That's what lets you keep building off a construction you've tucked away. (Ordinary hidden objects don't snap; only these construction hosts do, the same way guides stay snappable.)

## Adjusting ticks afterward

- **Resize:** select one or more ticks and press **Up / Down** to grow or shrink them. **Shift** moves ten times as far, **Option** a tenth. It's one undo step.
- **Add more ticks:** with any part of a tick system selected, invoke the matching tool again (Straightedge for a line system, Compass for a circle) — Locus reveals the retired host and drops you back into ticking mode instead of starting fresh.
- **Selecting a tick isolates its system:** click a tick and everything related — its anchor, its sibling ticks, the host and the host's points — fades back so you see just that construction, with the selected tick drawn opaque on top.

The default tick length is set in [Preferences](preferences) — separate lengths for straightedge and compass ticks.

> [!CAUTION]
> **Confirm against the build**
> This is a young feature. The tool names, the menu they sit under, and the tick-adjustment keys are current as of writing — confirm against your version if something doesn't match.

## Related

- [Circles & arcs](circles-arcs) · [Lines, rays & segments](lines)
- [Preferences](preferences) — tick length
