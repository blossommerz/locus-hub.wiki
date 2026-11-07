<!-- breadcrumb -->
[Home](Home) > CLI commands

< Previous: [Locus Shell](locus-shell) | Next: [Tangent circles](tangent-circles) >

# CLI

<!-- /breadcrumb -->

# CLI commands

*The commands you can write for the CLI server, what each one takes, and what it does.*

> [!IMPORTANT]
> **Under construction.** The CLI server is being built, and this list is being
> built with it. Commands may be added, renamed, or changed. Nothing here is a
> promise about the finished feature.

## How a command is written

A command is a verb and its parameters. Write each parameter on its own line, named, with a trailing backslash joining them:

    model glider \
      --host "Bisector A" \
      --at 20,34 \
      --name "s1"

- **Always name the parameter.** Never rely on argument order: a reader cannot tell order from looking.
- **Names are double-quoted**, and a list takes commas: `--members "Bisector A","Bisector B"`.
- **A coordinate is written `x,y`**, as one value.
- **A number or a true/false may be written as text**, so `"15"`, `"true"` and `"no"` all read correctly. A script has only text to send.
- **`#` starts a comment**, whole-line or trailing.
- **Commands live in a plain text file** with a `.locuscli` extension, one command per line.
- **Commands run in order, as one undo step.** A whole file commits together, and any failure rolls the whole thing back, so there is nothing to begin or commit by hand.

## How a command is named

A name states what the command takes. Where one tool can be driven more than one
way, each way has a name of its own, so you never pass a mode to say which way
you meant.

- A tangent line is `model tangent-point-circle` from a point to a circle, or `model tangent-circle-circle` between two circles.
- A rectangle is `model rect-corner-corner` from two opposite corners, or `model rect-edge-width` from one edge and a width.
- A circle is `model circle-center-point` from its center and a point on it, `model circle-3-points` from three points on it, `model circle-center-radius` from its center and a radius, or `model circle-center-tangent` from its center and something for it to touch.

Read the name and you know what to pass before you look the command up. It is
also why the tables below give every form its own row: two forms of one tool are
two commands, not one command with a switch.

## Parameter types

Every parameter below carries its type in brackets.

| Type | What you pass |
|---|---|
| point | The name of a **point** already in the drawing. Not a coordinate. |
| object | The name of any object. |
| circle | The name of a circle; a few commands also take an arc, and say so. |
| segment, line or ray | The name of one of those three. Nothing else can act as a direction, an edge or an axis. |
| group | The name of a group that already exists. |
| node | A node in the node graph, by id, label or type. |
| list of objects | Names separated by commas. |
| coordinate | A pair of numbers written `x,y`, in document units, **both written out**. This is the one place a raw position is passed. |
| number / true or false / text | Plain values. |

> [!WARNING]
> **`--side` does not mean the same thing everywhere.** `model tangent-point-circle`, `model tangent-circle-circle` and `model bisector-angle-edges` take **0 or 1**, because the engine reads those as a flag. `model circle-center-tangent` takes **1 or -1**. Each refuses the other's values rather than quietly rounding, which is what keeps both choices reachable.

> [!CAUTION]
> **Ten commands here have no test file.** They are marked *No test file yet* in the table. Most were smoke-tested against a live server and came back clean; `model arc-to-object` was not among them. Treat all ten as new rather than as proven.

## Reading the tables

- Parameters in **bold** are required. The rest are optional.
- `--name` is optional everywhere it appears. Give one and the new object carries it in the Layers panel.
- **One form, one entry.** Where a command can be written two ways, each way has its own row with its own required set.


## Reading the drawing

*None of these change anything.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;summary</code></td><td nowrap valign="top">none</td><td valign="top">A survey of the drawing. Its hidden count now follows ownership, so a member of a hidden group counts as hidden.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;find</code></td><td nowrap valign="top">--kind&nbsp;[text]<br>--name&nbsp;[text]<br>--in&nbsp;[text]<br>--style&nbsp;[text]<br>--visible&nbsp;[true&nbsp;or&nbsp;false]<br>--limit&nbsp;[number]<br>--fields&nbsp;[list&nbsp;of&nbsp;text]</td><td valign="top">Searches. Each flag narrows the result. <code>--visible</code> follows ownership too, so hiding a group hides its members from this filter.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;get</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]</td><td valign="top">One object in full. It also names <code>hiddenBy</code>, the nearest owner hiding it, or nothing when the object's own flag is the one that is off.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;check</code></td><td nowrap valign="top">none</td><td valign="top">A consistency check over the whole drawing.</td></tr>
</tbody>
</table>

## Points

*All of these change the document.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;point</code></td><td nowrap valign="top"><strong>--at</strong>&nbsp;[coordinate]<br>--name&nbsp;[text]</td><td valign="top">Places a free point at a position.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;glider</code></td><td nowrap valign="top"><strong>--host</strong>&nbsp;[object]<br><strong>--at</strong>&nbsp;[coordinate]<br>--name&nbsp;[text]</td><td valign="top">A point pinned to a host curve and free to slide along it. The coordinate only says where to start: the point lands at the nearest spot on the host.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;intersect</code></td><td nowrap valign="top"><strong>--a</strong>&nbsp;[object]<br><strong>--b</strong>&nbsp;[object]<br><strong>--near</strong>&nbsp;[coordinate]<br>--name&nbsp;[text]</td><td valign="top">The crossing of two objects. <code>--near</code> is a hint saying which crossing you meant; the point itself is exact and remembers its branch, so it survives a drag.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;intersect-all</code></td><td nowrap valign="top"><strong>--members</strong>&nbsp;[list&nbsp;of&nbsp;objects]<br>--name&nbsp;[text]</td><td valign="top"><strong>No test file yet.</strong> Every crossing among a set of objects, rather than one pair. Crossings that already had a point are reported as existing rather than duplicated.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;move-point</code></td><td nowrap valign="top"><strong>--point</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[coordinate]</td><td valign="top">Moves a free point. It says which reason it refuses for: locked, managed by the node graph, or a point whose position is computed rather than stored.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;midpoint-two-points</code></td><td nowrap valign="top"><strong>--a</strong>&nbsp;[point]<br><strong>--b</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top"><strong>No test file yet.</strong> The midpoint of two points. Bound to the points.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;midpoint-segment</code></td><td nowrap valign="top"><strong>--of</strong>&nbsp;[segment]<br>--name&nbsp;[text]</td><td valign="top"><strong>No test file yet.</strong> The midpoint of a segment. Bound to the segment, so it follows if the segment is redefined.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;divide-two-points</code></td><td nowrap valign="top"><strong>--a</strong>&nbsp;[point]<br><strong>--b</strong>&nbsp;[point]<br><strong>--parts</strong>&nbsp;[number]</td><td valign="top"><strong>No test file yet.</strong> Divides the span between two points into equal pieces. <code>--parts</code> is how many pieces, so it makes one fewer points than that.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;divide-segment</code></td><td nowrap valign="top"><strong>--of</strong>&nbsp;[segment]<br><strong>--parts</strong>&nbsp;[number]</td><td valign="top"><strong>No test file yet.</strong> Divides a segment the same way.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;divide-arc</code></td><td nowrap valign="top"><strong>--of</strong>&nbsp;[arc]<br><strong>--parts</strong>&nbsp;[number]</td><td valign="top"><strong>No test file yet.</strong> Divides an arc the same way. The old divide refused an arc outright.</td></tr>
</tbody>
</table>

## Lines and rays

*All of these change the document.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;segment</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">A segment between two points.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;line-through-points</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">An infinite line through two points.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;ray</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--through</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">A ray from one point through another.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;bisector-two-points</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">The perpendicular bisector of two points, bound to the points.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;bisector-segment</code></td><td nowrap valign="top"><strong>--of</strong>&nbsp;[segment]<br>--name&nbsp;[text]</td><td valign="top"><strong>No test file yet.</strong> The perpendicular bisector of a segment, bound to the segment. A different construction from the two-point form, not a convenience.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;bisector-angle</code></td><td nowrap valign="top"><strong>--vertex</strong>&nbsp;[point]<br><strong>--arm1</strong>&nbsp;[point]<br><strong>--arm2</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">The bisector of the angle at the vertex, from three points.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;bisector-angle-edges</code></td><td nowrap valign="top"><strong>--edge1</strong>&nbsp;[segment,&nbsp;line&nbsp;or&nbsp;ray]<br><strong>--edge2</strong>&nbsp;[segment,&nbsp;line&nbsp;or&nbsp;ray]<br>--side&nbsp;[0&nbsp;or&nbsp;1]<br>--name&nbsp;[text]</td><td valign="top"><strong>No test file yet.</strong> The bisector of the angle between two crossing edges. Two bisectors exist, so <code>--side</code> picks, and it reads as a flag: 0 or 1.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;line-perpendicular</code></td><td nowrap valign="top"><strong>--base</strong>&nbsp;[segment,&nbsp;line&nbsp;or&nbsp;ray]<br><strong>--through</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">Perpendicular to the base, through a point.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;line-parallel</code></td><td nowrap valign="top"><strong>--base</strong>&nbsp;[segment,&nbsp;line&nbsp;or&nbsp;ray]<br><strong>--through</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">Parallel to the base, through a point.</td></tr>
</tbody>
</table>

## Circles, arcs and ellipses

*All of these change the document.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;circle-center-point</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--through</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">A circle on a center, through a point.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;circle-3-points</code></td><td nowrap valign="top"><strong>--a</strong>&nbsp;[point]<br><strong>--b</strong>&nbsp;[point]<br><strong>--c</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">The circle through three points.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;circle-center-radius</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--radiusOf</strong>&nbsp;[object]<br>--name&nbsp;[text]</td><td valign="top">A circle whose radius is taken from another object and keeps tracking it: change the source and the circle follows. Only a circle, arc or segment has a size to lend.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;circle-center-tangent</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--target</strong>&nbsp;[object]<br>--side&nbsp;[1&nbsp;or&nbsp;-1]<br>--name&nbsp;[text]</td><td valign="top">A circle on a center, tangent to a target. Two satisfy it, one each side, and <code>--side</code> picks.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;arc</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--start</strong>&nbsp;[point]<br><strong>--end</strong>&nbsp;[point]<br>--ccw&nbsp;[true&nbsp;or&nbsp;false]<br>--name&nbsp;[text]</td><td valign="top">An arc on a center, from one point to another. <code>--ccw</code> decides which arc you get rather than only its orientation. Counter-clockwise by default.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;arc-to-object</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--start</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[object]<br><strong>--near</strong>&nbsp;[coordinate]<br>--ccw&nbsp;[true&nbsp;or&nbsp;false]<br>--name&nbsp;[text]</td><td valign="top"><strong>No test file yet.</strong> An arc that runs until it meets another object, building and hiding its own defining circle, so the far end tracks that object rather than sitting where a point was placed by eye.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;ellipse</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--major</strong>&nbsp;[point]<br><strong>--minor</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">An ellipse from its two axis points.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;ellipse-arc</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--major</strong>&nbsp;[point]<br><strong>--minor</strong>&nbsp;[point]<br><strong>--start</strong>&nbsp;[point]<br><strong>--end</strong>&nbsp;[point]<br>--ccw&nbsp;[true&nbsp;or&nbsp;false]<br>--name&nbsp;[text]</td><td valign="top">Part of an ellipse. <code>--ccw</code> works as it does for an arc.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;tangent-point-circle</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--circle</strong>&nbsp;[circle]<br><strong>--near</strong>&nbsp;[coordinate]<br>--name&nbsp;[text]</td><td valign="top">A tangent from a point to a circle, taking the one nearest a coordinate.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;tangent-point-circle</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--circle</strong>&nbsp;[circle]<br><strong>--side</strong>&nbsp;[0&nbsp;or&nbsp;1]<br>--name&nbsp;[text]</td><td valign="top">The same tangent, picked by side instead. Two exist, so one of these two forms is required: with neither it refuses rather than taking the first.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;tangent-circle-circle</code></td><td nowrap valign="top"><strong>--a</strong>&nbsp;[circle]<br><strong>--b</strong>&nbsp;[circle]<br><strong>--near</strong>&nbsp;[coordinate]<br>--name&nbsp;[text]</td><td valign="top">A tangent to two circles, taking the one nearest a coordinate.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;tangent-circle-circle</code></td><td nowrap valign="top"><strong>--a</strong>&nbsp;[circle]<br><strong>--b</strong>&nbsp;[circle]<br><strong>--inner</strong>&nbsp;[true&nbsp;or&nbsp;false]<br><strong>--side</strong>&nbsp;[0&nbsp;or&nbsp;1]<br>--name&nbsp;[text]</td><td valign="top">The same, picked by <code>--inner</code> plus <code>--side</code>. Four common tangents exist, so one of these two forms is required.</td></tr>
</tbody>
</table>

## Straightedge and compass

*Both change the document.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;tick</code></td><td nowrap valign="top"><strong>--host</strong>&nbsp;[line]<br><strong>--at</strong>&nbsp;[point]<br>--len&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">The straightedge form. A short segment collinear with the line host, centered on the point you name. It lies <strong>along</strong> its host, not across it. 4 mm by default, from the same preference the Straightedge tool reads, and <code>--len</code> overrides it.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;tick</code></td><td nowrap valign="top"><strong>--host</strong>&nbsp;[circle]<br><strong>--at</strong>&nbsp;[point]<br>--len&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">The compass form. A short arc of the circle host, centered on the point you name. The host kind is what picks the form, so it is one command rather than two.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;strike</code></td><td nowrap valign="top"><strong>--host</strong>&nbsp;[line]<br><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">The straightedge form. The piece of the line you actually drew. Both ends are points on the host, so it follows the construction when a parent point moves.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;strike</code></td><td nowrap valign="top"><strong>--host</strong>&nbsp;[circle]<br><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">The compass form. The arc you actually drew. It takes the host circle's own center, so its radius is the compass opening and there is nothing to keep in sync.</td></tr>
</tbody>
</table>

## Polygons and rectangles

*All of these change the document.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;rect-corner-corner</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">From two <strong>diagonal</strong> corners, and it refuses two on one edge. The other two corners are derived, as the window's own tool makes them, so they cannot be moved directly.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;rect-edge-width</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br><strong>--width</strong>&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">One edge from the first point to the second, then a width square to it, so this one is not axis-aligned. A negative width puts it on the other side.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;square</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">A square on one edge.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;polygon-edge</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br><strong>--sides</strong>&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">The two points are one <strong>side</strong> of the polygon.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;polygon-center-vertex</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--vertex</strong>&nbsp;[point]<br><strong>--sides</strong>&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">Center, and a <strong>corner</strong> to reach.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;polygon-center-midpoint</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--midpoint</strong>&nbsp;[point]<br><strong>--sides</strong>&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">Center, and the <strong>middle of an edge</strong> to reach.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;ungroup</code></td><td nowrap valign="top"><strong>--target</strong>&nbsp;[text]</td><td valign="top">Dissolves one group, leaving its members in the drawing.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;clean-up</code></td><td nowrap valign="top"><strong>--within</strong>&nbsp;[number]</td><td valign="top">Merges points closer together than the distance given. See <a href="cleanup">Cleanup</a>.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;detach</code></td><td nowrap valign="top"><strong>--target</strong>&nbsp;[text]</td><td valign="top">Cuts an object loose from what it was built on. See <a href="duplicate-detach">Duplicate, detach &amp; ownership</a>.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;rename-to-scheme</code></td><td nowrap valign="top">(none)</td><td valign="top">Renames every object to the standard scheme, the same as Update Object Names in the window.</td></tr>
</tbody>
</table>

> [!NOTE]
> **`model polygon` is a retired name.** It used to take a `--mode` saying what
> the two points meant. Send it now and it is refused with the three names above,
> so an old file tells you what to write instead of failing quietly. `model
> divide` went the same way.
>
> **`--sides` runs from 3 to 1000**, and a value outside that is refused with the
> range in the message rather than quietly clamped to the nearest end.

## Splines and anchors

*All of these change the document.*

**A handle can be written as a percentage of its span.** That percentage is the
same number the [Fit Curve](fit-curve) panel shows, so a script can type what
the panel just told you, and `55%` comes out a circular arc. The other two
forms are an angle with a length, `135,5`, and a plain length, `5`.

**An anchor is named by its number along the spline.** `--index` is that number.
`--sub` says which piece of a compound spline to count along, and defaults to
the first piece, so a spline of one piece never needs it. Every one of the
anchor commands takes it.

**Holding the curve and letting it move are separate names**, as they are
everywhere else on this page. `model remove-anchor` takes an anchor out and lets
the curve move. `model dissolve-anchor` takes the same anchor out and holds the
curve, refitting its neighbors around the gap, and reports how far the curve
moved in spite of that.

**An end anchor has one neighbor rather than two**, so the commands that work
from both sides of an anchor refuse it and say which anchor they mean. An end
anchor cannot be dissolved, and it cannot be slid, because there is no span on
one side to look along.

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;spline</code></td><td nowrap valign="top"><strong>--anchor</strong>&nbsp;[text,&nbsp;one&nbsp;per&nbsp;anchor]<br>--closed&nbsp;[true&nbsp;or&nbsp;false]<br>--name&nbsp;[text]</td><td valign="top">Places a whole spline in one line. Each <code>--anchor</code> is a coordinate, and may carry <code>smooth</code> or <code>corner</code> and an <code>in:</code> or <code>out:</code> handle with it. Repeat it once per anchor. A closed spline needs three anchors at least: two would double back along themselves.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;convert-to-spline</code></td><td nowrap valign="top"><strong>--members</strong>&nbsp;[list&nbsp;of&nbsp;objects]<br>--name&nbsp;[text]</td><td valign="top">Turns curves that are already in the drawing into splines, and names and numbers what it makes. See <a href="edit-convert-to-spline">Convert to Spline</a>.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;insert-anchor</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]<br><strong>--span</strong>&nbsp;[text]<br><strong>--at</strong>&nbsp;[text]<br>--sub&nbsp;[number]</td><td valign="top">Adds an anchor partway along a span and <strong>leaves the curve exactly as it was</strong>, refitting the handles around the new anchor rather than reshaping the spline under it.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;remove-anchor</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]<br><strong>--index</strong>&nbsp;[number]<br>--sub&nbsp;[number]</td><td valign="top">Takes an anchor out and lets the curve move to suit what is left.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;dissolve-anchor</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]<br><strong>--index</strong>&nbsp;[number]<br>--sub&nbsp;[number]<br>--max-deviation&nbsp;[number]</td><td valign="top">Takes an anchor out and <strong>holds the curve</strong>, refitting its two neighbors. It reports how far the curve changed, and <code>--max-deviation</code> refuses a refit worse than a limit you set rather than accepting it quietly. An end anchor cannot be dissolved.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;anchor-kind</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]<br><strong>--index</strong>&nbsp;[number]<br><strong>--kind</strong>&nbsp;[corner&nbsp;or&nbsp;smooth]<br>--sub&nbsp;[number]</td><td valign="top">Makes an anchor a corner or a smooth one. Smooth is a shape rather than a label, so asking for it brings the two handles into line instead of only recording the word.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;anchor-handle</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]<br><strong>--index</strong>&nbsp;[number]<br><strong>--side</strong>&nbsp;[text]<br><strong>--handle</strong>&nbsp;[text]<br>--sub&nbsp;[number]<br>--mirror-length&nbsp;[true&nbsp;or&nbsp;false]</td><td valign="top">Sets one handle long after the spline was drawn, in any of the three forms above, or <code>clear</code> to hand that handle back to the solver. On a smooth anchor the far handle swings to match, as it does under the cursor.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;nudge-anchor</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]<br><strong>--index</strong>&nbsp;[number,&nbsp;repeatable]<br><strong>--by</strong>&nbsp;[text]<br>--sub&nbsp;[number]</td><td valign="top">Shifts an anchor by a step, with the handles around it scaling, so the curve keeps its shape rather than being dragged out of it. Several <code>--index</code> values move together in one call.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;move-anchor</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]<br><strong>--index</strong>&nbsp;[number]<br><strong>--to</strong>&nbsp;[coordinate]<br>--sub&nbsp;[number]<br>--keep-handles&nbsp;[true&nbsp;or&nbsp;false]</td><td valign="top">Sends an anchor straight to a position.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;slide-anchor</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]<br><strong>--index</strong>&nbsp;[number]<br><strong>--to</strong>&nbsp;[text]<br>--sub&nbsp;[number]</td><td valign="top">Slides an anchor onto the nearest <strong>extreme</strong> or <strong>inflection</strong> of a span it sits on, and <code>--to</code> names which of the two to look for. It refuses when neither span has one and when the anchor is already there: a straight span has neither, and a span bending one way only has no inflection. See <a href="add-extremes">Add Extremes</a>.</td></tr>
</tbody>
</table>

> [!NOTE]
> **Every number in a comma pair has to be written out.** There is no implied
> zero: `--at 12,` and `--at ,5` are both refused, with a message saying both
> numbers are needed, and the same holds for `--to`, `--by` and `--from`
> anywhere in the CLI, and for a handle, so `135,` is refused rather than read
> as a length of 0. A dash pattern is the exception and still takes any number
> of values.

> [!NOTE]
> **A lock holds against a script.** An anchor edit sent from a script is
> refused on a locked spline, and a lock on a group the spline belongs to counts
> as well, so a lock protects a drawing from both directions rather than from
> the window alone.

## Regions and booleans

*All of these change the document.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;region-from-edges</code></td><td nowrap valign="top"><strong>--members</strong>&nbsp;[list&nbsp;of&nbsp;segments&nbsp;or&nbsp;arcs]<br>--name&nbsp;[text]</td><td valign="top">A region from edges that close. Too few edges and edges that do not close are told apart, rather than both reading as one failure.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;region-from-points</code></td><td nowrap valign="top"><strong>--members</strong>&nbsp;[list&nbsp;of&nbsp;3&nbsp;or&nbsp;more&nbsp;points]<br>--name&nbsp;[text]</td><td valign="top">A region from points. It makes its own boundary segments rather than reusing one already running between two of them, so adjacent tiles stay independent.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;region-auto</code></td><td nowrap valign="top"><strong>--members</strong>&nbsp;[list&nbsp;of&nbsp;objects]</td><td valign="top">Finds the regions enclosed by what you give it. The one command that makes many objects at once, so it answers with a list, plus the inputs it skipped. An input enclosing nothing is not an error.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;region-union</code></td><td nowrap valign="top"><strong>--members</strong>&nbsp;[list&nbsp;of&nbsp;objects]<br>--name&nbsp;[text]</td><td valign="top">The union. A closed curve counts as a boundary, so circles, ellipses, traced regions and earlier booleans all qualify.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;region-intersect</code></td><td nowrap valign="top"><strong>--members</strong>&nbsp;[list&nbsp;of&nbsp;objects]<br>--name&nbsp;[text]</td><td valign="top">The overlap. Not to be confused with <code>model intersect</code>, which makes points where things cross.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;region-difference</code></td><td nowrap valign="top"><strong>--members</strong>&nbsp;[list&nbsp;of&nbsp;objects]<br>--name&nbsp;[text]</td><td valign="top">The first member with the rest taken out of it, so the order of the list is what decides the result.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;region-split</code></td><td nowrap valign="top"><strong>--members</strong>&nbsp;[list&nbsp;of&nbsp;objects]<br>--name&nbsp;[text]</td><td valign="top">Divides them against each other. Unlike the other three it answers with a group of faces rather than one shape.</td></tr>
</tbody>
</table>

## Dimensions

*All of these change the document.*

**A dimension is placed on points.** The linear, radius and angle forms all take
points, so place points where you want the measurement to start and end, then
call the dimension out between them. Nothing is built between the points; the
dimension only reads them.

Two forms read an object instead, and follow it as it changes:
`model dimension-radius-circle` takes a circle or arc, and
`model dimension-angle-edges` takes two edges.

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;dimension-linear-points</code></td><td nowrap valign="top"><strong>--a</strong>&nbsp;[point]<br><strong>--b</strong>&nbsp;[point]<br><strong>--offset</strong>&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">Calls out the distance between two points. Nothing is built between them. <code>--offset</code> is how far off that line the dimension sits, and its sign puts it on one side or the other.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;dimension-radius-points</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--rim</strong>&nbsp;[point]<br><strong>--offset</strong>&nbsp;[number]<br>--diameter&nbsp;[true&nbsp;or&nbsp;false]<br>--leaderDist&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">A radius called out from two loose points. <code>--diameter</code> shows it as a diameter instead.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;dimension-radius-circle</code></td><td nowrap valign="top"><strong>--target</strong>&nbsp;[circle&nbsp;or&nbsp;arc]<br><strong>--offset</strong>&nbsp;[number]<br>--diameter&nbsp;[true&nbsp;or&nbsp;false]<br>--leaderDist&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">Reads the radius off a circle or arc that is already there and follows it, so changing the circle changes the dimension. The points form cannot do that.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;dimension-angle-points</code></td><td nowrap valign="top"><strong>--vertex</strong>&nbsp;[point]<br><strong>--arm1</strong>&nbsp;[point]<br><strong>--arm2</strong>&nbsp;[point]<br><strong>--offset</strong>&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">The angle at a vertex, between the directions of two arm points.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;dimension-angle-edges</code></td><td nowrap valign="top"><strong>--edge1</strong>&nbsp;[segment,&nbsp;line&nbsp;or&nbsp;ray]<br><strong>--edge2</strong>&nbsp;[segment,&nbsp;line&nbsp;or&nbsp;ray]<br><strong>--offset</strong>&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top"><strong>No test file yet.</strong> The angle between two edges, which is the other half of what the window's own tool offers.</td></tr>
</tbody>
</table>

> [!NOTE]
> **The arrowheads are set in the window, not from a script.** A dimension's
> **Heads** - the style, whether each end carries one, and the size - cannot be
> written by a command, though a dimension's other properties can. See
> [Dimensions](dimensions).

## Labels

*Changes the document.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;label</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br><strong>--text</strong>&nbsp;[text]<br>--size&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">A text box on two corner points. The corners are borrowed, not owned, so deleting the label leaves them and anything built on them. Two points in line are refused by name, since a box with no width or height could not be seen or picked. Empty text is allowed, as it is in the window.</td></tr>
</tbody>
</table>

## Fill and stroke

*Changes the document.*

**A script can finish a drawing rather than leave it in outline.** `model style`
inks objects you name, and it reads the same properties the
[Style node](node-style) does, so a drawing inked from a script and one inked in
the node graph come out the same.

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;style</code></td><td nowrap valign="top"><strong>--targets</strong>&nbsp;[list&nbsp;of&nbsp;objects]<br>--fill&nbsp;[text]<br>--stroke&nbsp;[text]<br>--stroke-width&nbsp;[number]<br>--dash&nbsp;[text]<br>--placement&nbsp;[text]<br>--cap&nbsp;[text]<br>--join&nbsp;[text]<br>--miter-limit&nbsp;[number]<br>--clear&nbsp;[text]</td><td valign="top">Inks the objects named in <code>--targets</code>. A color may carry an alpha, so <code>#cc222280</code> is a translucent red, and <code>none</code> clears a fill or a stroke. <code>--placement</code>, <code>--cap</code>, <code>--join</code> and <code>--miter-limit</code> take the choices the Style node offers.</td></tr>
</tbody>
</table>

**A dash is one list rather than two numbers.** `--dash` takes millimeter
lengths alternating dash and gap, so `2,1` is a 2 mm dash with a 1 mm gap
between, and `none` is solid. The Style node asks for the dash and the gap
separately; this is the same setting written as one value.

> [!IMPORTANT]
> **A width of zero means no stroke.** It does not mean fall back to a default,
> so a filled shape given a width of zero carries its fill and nothing else.
> That is the same rule an export follows, which
> [Export SVG](export-svg) sets out from the file's side.

> [!NOTE]
> **A style can be set but not read back.** The command writes; there is no
> command that answers with the fill and stroke an object is carrying. Reading
> the drawing back is otherwise something a script is good at, so this one is
> worth knowing before you plan around it.
>
> **Choosing a color and clicking an area is still a window task.** The
> [Fill](combine-fill) and [Paint](combine-paint) tools pick what to ink by where
> you click, which a script has no pointer to do. `model style` goes the other
> way: name the objects, and it inks those.

## Changing what is there

*All of these change the document.*

**Grouping and hiding are separate.** `model group` arranges, `model hide`
hides, and neither implies the other: you can group without hiding and hide
without grouping.

**An object is in one group, never two.** `model group-add` moves it, so adding
it to a group takes it out of whatever group it was in before.

**Hiding a group hides what is inside it**, which is how a construction puts its
scaffolding away. The catch is on the way back: showing one object inside a
hidden group does not bring it back. The group is the thing that has to be
shown.

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;rename</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]<br><strong>--name</strong>&nbsp;[text]</td><td valign="top">Renames one object. A name another object already holds is refused, and the refusal says which name is taken rather than blaming the object. Nothing is renamed: two objects answering to one name make every later reference to it ambiguous.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;hide</code></td><td nowrap valign="top"><strong>--targets</strong>&nbsp;[list&nbsp;of&nbsp;objects]</td><td valign="top">Hides them. Hiding a group hides everything inside it, which is how a construction puts its scaffolding away. Showing one member of a hidden group does not reveal it, and the answer says so.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;show</code></td><td nowrap valign="top"><strong>--targets</strong>&nbsp;[list&nbsp;of&nbsp;objects]</td><td valign="top">Shows them again.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;delete</code></td><td nowrap valign="top"><strong>--targets</strong>&nbsp;[list&nbsp;of&nbsp;objects]</td><td valign="top">Deletes them, and reports every cascaded dependent by name rather than a count. Every target is resolved before anything is removed, so a bad name halfway down a list leaves the drawing whole.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;group</code></td><td nowrap valign="top"><strong>--members</strong>&nbsp;[list&nbsp;of&nbsp;objects]<br><strong>--name</strong>&nbsp;[text]</td><td valign="top">Makes a new group. An object has one parent, so grouping moves it out of whatever group it was in, and it refuses a group together with something already inside it rather than flattening that nesting.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;group-add</code></td><td nowrap valign="top"><strong>--group</strong>&nbsp;[group]<br><strong>--targets</strong>&nbsp;[list&nbsp;of&nbsp;objects]</td><td valign="top">Moves objects into a group that already exists. A group that is not already there is refused rather than quietly becoming a second group of that name.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;mirror</code></td><td nowrap valign="top"><strong>--axis</strong>&nbsp;[segment,&nbsp;line&nbsp;or&nbsp;ray]<br><strong>--targets</strong>&nbsp;[list&nbsp;of&nbsp;objects]</td><td valign="top">Reflects every target across one axis in a single call, sharing one map of points, so a corner used by two targets is reflected once and reused. It cannot mirror a perpendicular, a parallel or either kind of tangent line, and says so up front.</td></tr>
</tbody>
</table>

## The node graph

*Reading, plus one write. A script can read a node graph and change a parameter; it cannot build one.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>graph&nbsp;summary</code></td><td nowrap valign="top">none</td><td valign="top">A survey of the node graph.</td></tr>
<tr><td nowrap valign="top"><code>graph&nbsp;wires</code></td><td nowrap valign="top">none</td><td valign="top">Every connection in the node graph.</td></tr>
<tr><td nowrap valign="top"><code>graph&nbsp;node</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[node]</td><td valign="top">One node in full. The reference can be an id, a label or a type.</td></tr>
<tr><td nowrap valign="top"><code>graph&nbsp;trace</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[node]<br>--depth&nbsp;[number]</td><td valign="top">Walks back from one node through everything that feeds it.</td></tr>
<tr><td nowrap valign="top"><code>graph&nbsp;set-param</code></td><td nowrap valign="top"><strong>--node</strong>&nbsp;[node]<br><strong>--key</strong>&nbsp;[text]<br><strong>--value</strong>&nbsp;[whatever&nbsp;that&nbsp;parameter&nbsp;takes]</td><td valign="top">Sets one parameter on one node. The key is checked against the keys that node really has, and an unknown one is refused rather than accepted and ignored.</td></tr>
<tr><td nowrap valign="top"><code>graph&nbsp;evaluate</code></td><td nowrap valign="top">none</td><td valign="top">Runs the node graph, and says whether work is still pending.</td></tr>
</tbody>
</table>

## The document, the windows and self-description

*None of these change the drawing. `document save` writes a file.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>document&nbsp;state</code></td><td nowrap valign="top">none</td><td valign="top">The open document, whether it has unsaved changes, and how many objects and nodes it holds.</td></tr>
<tr><td nowrap valign="top"><code>document&nbsp;save</code></td><td nowrap valign="top">none</td><td valign="top">Saves in place. It refuses on a document that has never been saved, rather than leaving a script in front of a Save As dialog it cannot answer.</td></tr>
<tr><td nowrap valign="top"><code>window&nbsp;state</code></td><td nowrap valign="top">none</td><td valign="top">Which windows are open. It also warns when the node editor is in its own window, because changes made from outside can be lost there.</td></tr>
<tr><td nowrap valign="top"><code>window&nbsp;nodes</code></td><td nowrap valign="top"><strong>--placement</strong>&nbsp;[text]</td><td valign="top">Moves the node editor. The value is <code>docked</code> (in the main window), <code>separate</code> (its own window), or <code>closed</code>.</td></tr>
<tr><td nowrap valign="top"><code>describe&nbsp;node</code></td><td nowrap valign="top"><strong>--type</strong>&nbsp;[text]</td><td valign="top">Full detail for one node type, named as the app lists it.</td></tr>
</tbody>
</table>

## What you cannot write yet

- **Making a document.** Use New in the window.

## Two things that hold everywhere

**Hyphenated parameter names work on every command.** `--from-port` and
`--to-port` are written the way they read, and any parameter with two words in
it takes the hyphen.

**A refused command comes back in the same words wherever it was sent from.** The
shell, a piped file and a program on the socket all get one wording for one
mistake, so a message you learn once is a message you can recognize again.

## What is not coming

These are settled, not pending, so there is nothing to wait for.

- **Fill** and **Paint** are window features. Choosing a color and clicking an area is the whole task. `model style` goes the other way and inks objects you can name.
- **A bend point on a wire.** There is no command to place one. A wire's shape is
  layout rather than meaning, and the two commands that tidy layout, `graph tidy`
  and `graph bus`, do the job a hand-placed bend was reaching for.
- **Tangent Circle** stays out: one set of references can have up to six answers, and two of them can share a contact signature, so there is no way to name which one you meant. Build it the Euclidean way and hide the scaffolding, which [Tangent circles](tangent-circles) works through step by step.

> [!NOTE]
> **What this covers.** The modeling window's tools are done: 39 of 42 have commands and 3 are out on purpose. The command palette also holds 33 entries that run a command rather than picking a tool. Of those, six have commands already and five more are worth building; thirteen are selection commands, which a script has no selection to use; and nine are window or file operations. The node graph can be read, built, rewired and re-run; see [The node graph from the command line](reading-the-node-graph).

< Previous: [Locus Shell](locus-shell) | Next: [Tangent circles](tangent-circles) >
