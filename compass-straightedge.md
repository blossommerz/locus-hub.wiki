<!-- breadcrumb -->
[Home](Home) > Compass & straightedge

< Previous: [Ellipses](ellipses) | Next: [Rectangles & squares](rectangles) >

# Modeling - Drawing

<!-- /breadcrumb -->

# Compass & straightedge construction

*The paper-geometry move: draw a full line or circle, tick only the crossings you care about, and let the rest disappear.*

<p align="center"><a href="images/diagrams/cs-construction.png"><img src="images/diagrams/cs-construction.png" width="52%" alt="A finished construction: the host lines and circles have retired, leaving only the ticks and struck arcs - the crossings and curves that were kept - over the base line."></a></p>

Classical compass-and-straightedge constructions clutter up fast - every step leaves a whole line or circle on the page when all you needed was one crossing. Locus's straightedge-and-compass tools keep the **crossings** and tidy the **hosts** away.

The idea: draw a construction line or circle, click the intersections worth keeping to drop **ticks** on them, then finish - the full host retires into a hidden helper group, leaving just your ticks.

## The three tools

All three live in the **[Draw menu](menu-draw)** (and the command palette):

- **Straightedge**: a construction **line** through two points.
- **Compass**: a construction **circle** from a center and a point on it.
- **Compass: Radius** - a construction circle from a center and a **size source** (an existing circle, arc, or segment sets the radius). Select the finished circle and the status bar names its source, with that object faintly highlighted - see [Compass: Radius](draw-compass-radius).

## The flow

<p align="center"><a href="images/diagrams/straightedge-steps.png"><img src="images/diagrams/straightedge-steps.png" width="100%" alt="The three-step flow on a construction circle crossing a line: 1) draw the host (dashed construction circle); 2) tick the crossings and drag the arcs - the crossing points, tick marks, and a struck arc all appear on the live host; 3) finish - the host retires, leaving just the ticks and the struck arc."></a></p>

1. **Draw the host.** Pick a tool and place its points - the host previews dashed, the same look as a shape mid-draw.
2. **Tick the crossings.** Click where the host crosses other geometry. Each click drops a short **tick** mark centered on that crossing.
3. **Finish** with **Esc** or **Enter.** The host - its line/circle, its defining points, and every crossing you ticked - retires into a standing hidden helper group ("Hidden Lines" / "Hidden Circles"). Only the ticks stay visible. Points that were already in your drawing before you started are left where they are - only the scaffolding the construction itself created is tucked away.

## Striking arcs and segments

<p align="center">
<a href="images/diagrams/cs-construct-compass.png"><img src="images/diagrams/cs-construct-compass.png" width="41%" alt="Ticking and striking on a live compass circle (dotted host): black tick marks sit at the crossing points - one at an intersection (hollow-black ring), one at a snapped point (green snap ring) - and a black struck arc runs along the lower circle. Construction points are shown; the other circle's struck arc sits in the background."></a>
&nbsp;&nbsp;&nbsp;
<a href="images/diagrams/cs-construct-straightedge.png"><img src="images/diagrams/cs-construct-straightedge.png" width="24%" alt="Ticking and striking on a live straightedge line (dotted, infinite): with the compass marks already in place, a black struck segment lies along the line and black tick marks cross it, one at the intersection with a compass arc. Construction points are shown."></a>
</p>

Ticking marks a crossing; **striking** lays down the actual arc or segment you're constructing. In tick mode a **click** drops a tick - but a **drag** strikes a real object locked to the host: a **struck arc** along a compass circle, a **struck segment** along a straightedge line. It's the productive half of the classical compass-and-straightedge move.

On paper, once the compass point is planted you don't stop to switch tools - you drop the ticks you want and strike the full arcs you want in the same pass, all off that one setting of the compass. Locus keeps them unified for exactly that reason: ticking and striking aren't separate modes or separate steps, just a **click** versus a **drag** on the same live host.

1. **Drag along the host** instead of clicking. The preview rides the host - an arc bowing along the compass circle, a segment lying on the straightedge - with a dot at each end marking where it will anchor.
2. **Ends snap to what's already there.** Each end prefers, in order: a point already on the host, then a crossing of the host with other geometry, then a fresh point that slides along it - and both ends get the same treatment. The **first** end (where you press down) snaps exactly like the second (where you release), so a strike that starts right on an existing point or crossing is honest about it from the first pixel, not just once it's finished.
3. **The compass keeps its radius.** A struck arc takes the host circle's own center, so its radius *is* the compass radius - nothing to set, nothing to keep in sync. It winds the way you drag, not always the short way around.

An end you **create** by dragging is a glider on the host - a real, editable point, not throwaway scaffolding. It hides in place when you strike, tidying away with the rest of the construction, but you can reveal it from the Layers panel and drag it along its host to re-place the strike later. An end you **reuse** - an existing point or crossing - stays visible. A struck object is ordinary geometry: it styles, layers (reading as **struck arc** / **struck seg**), and exports like any arc or segment, it can itself be ticked, and selecting it lights up its whole host system just as a tick does.

A click and a drag are told apart on release, so a small wobble still counts as a click - and a plain click still just ticks.

## Ticks are real geometry

A tick isn't a special annotation - it's an ordinary short **segment** (straightedge) or **arc** (compass) whose endpoints ride the host. So a tick **styles, layers, exports, and deletes** like any other segment or arc, and it stays live on its host: move what the host was built from and the tick follows.

In the Layers panel a tick reads as **tick (segment)** or **tick (arc)** so you can tell it from ordinary geometry.

## Selecting a construction

<p align="center">
<a href="images/diagrams/cs-select-compass.png"><img src="images/diagrams/cs-select-compass.png" width="41%" alt="A compass construction selected: the retired host circle is revealed in blue, its ticks in black, and the selected struck arc in red."></a>
&nbsp;&nbsp;&nbsp;
<a href="images/diagrams/cs-select-ruler.png"><img src="images/diagrams/cs-select-ruler.png" width="24%" alt="A straightedge construction selected: the host line is revealed in blue and runs edge to edge, with the selected struck segment in red and a tick in black."></a>
</p>

Click any one piece of a construction - a tick, a struck arc, even the retired host - and Locus lights up the whole system it belongs to. The host circle (or line) is revealed and drawn in **blue**, together with the ticks and strikes built on it, while the exact piece you clicked is drawn in **red** on top. It answers two questions at a glance: what all moves together as one construction, and which mark you actually have hold of.

This still works when a struck object's ends aren't scaffolding of its own - a strike that **reused** an existing point, or landed on a crossing that's also the anchor of some other tick or strike, lights up the same whole chain either way. You don't lose the system view just because two constructions happen to share a point.

## Adding to a compass or straightedge system

While a construction is selected, invoke its tool again - **Compass** for a circle system, **Straightedge** for a line system - and Locus reopens that system instead of starting a new one: the retired host reappears and you drop back into tick-and-strike mode, free to add more ticks and struck arcs to it. Finish again to tuck it away.

## Snapping to a hidden host

Even after the host is hidden, it stays a **live snap target** - you can still snap new points onto it and onto its crossings. That's what lets you keep building off a construction you've tucked away. (Ordinary hidden objects don't snap; only these construction hosts do, the same way guides stay snappable.)

## Adjusting ticks afterward

- **Resize:** select one or more ticks and press **Up / Down** to grow or shrink them. **Shift** moves ten times as far, **Shift plus Option** a tenth. It's one undo step.
- **Add more ticks:** with any part of a tick system selected, invoke the matching tool again (Straightedge for a line system, Compass for a circle) - Locus reveals the retired host and drops you back into ticking mode instead of starting fresh.
- **Selecting a tick isolates its system:** click a tick and everything related - its anchor, its sibling ticks, the host and the host's points - fades back so you see just that construction, with the selected tick drawn opaque on top.

The default tick length is set in [Preferences](preferences) - separate lengths for compass and straightedge ticks.

> [!CAUTION]
> **Confirm against the build**
> This is a young feature. The tool names, the menu they sit under, and the tick-adjustment keys are current as of writing - confirm against your version if something doesn't match.

< Previous: [Ellipses](ellipses) | Next: [Rectangles & squares](rectangles) >

## Related

- [Circles & arcs](circles-arcs) | [Lines, rays & segments](lines)
- [Preferences](preferences): tick length
