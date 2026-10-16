<!-- breadcrumb -->
[Home](Home) > CLI commands

< Previous: [CLI server](cli-server) | Next: [Keyboard shortcuts](shortcuts) >

# CLI

<!-- /breadcrumb -->

# CLI commands

*Every command you can write for the CLI server, what each one takes, and what it does.*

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
- **`#` starts a comment**, whole-line or trailing.
- **Commands live in a plain text file** with a `.locuscli` extension, one command per line.
- **Commands run in order, as one undo step.** A whole file commits together, and any failure rolls the whole thing back, so there is nothing to begin or commit by hand.

## Parameter types

Every parameter below carries its type in brackets.

| Type | What you pass |
|---|---|
| point | The name of a **point** already in the drawing. Not a coordinate. |
| object | The name of any object. |
| circle | The name of a circle; one command also takes an arc, and says so. |
| segment, line or ray | The name of one of those three. Nothing else can act as a direction or an axis. |
| group | The name of a group that already exists. |
| list of objects | Names separated by commas. |
| coordinate | A pair of numbers written `x,y`, in document units. This is the one place a raw position is passed. |
| number / true or false / text | Plain values. |

> [!WARNING]
> **`--side` does not mean the same thing everywhere.** `model tangent-point-circle` and `model tangent-circle-circle` take **0 or 1**; `model circle-center-tangent` takes **1 or -1**. The two engine calls underneath genuinely differ, and each refuses the other's values rather than quietly rounding, which is what keeps both choices reachable.

## Reading the tables

- Parameters in **bold** are required. The rest are optional.
- `--name` is optional everywhere it appears. Give one and the new object carries it in the Layers panel.


## Reading the drawing

*None of these change anything.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;summary</code></td><td nowrap valign="top">none</td><td valign="top">A survey of the drawing.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;find</code></td><td nowrap valign="top">--kind&nbsp;[text]<br>--name&nbsp;[text]<br>--in&nbsp;[text]<br>--style&nbsp;[text]<br>--visible&nbsp;[true&nbsp;or&nbsp;false]<br>--limit&nbsp;[number]<br>--fields&nbsp;[list&nbsp;of&nbsp;text]</td><td valign="top">Searches. Each flag narrows the result: by kind, by name, by the group something sits in, by style, by whether it is visible. <code>--limit</code> caps how many come back; <code>--fields</code> names which parts of each object to return.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;get</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]</td><td valign="top">One object in full.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;check</code></td><td nowrap valign="top">none</td><td valign="top">A consistency check over the whole drawing.</td></tr>
</tbody>
</table>


## Points

*All of these change the document.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;point</code></td><td nowrap valign="top"><strong>--at</strong>&nbsp;[coordinate]<br>--name&nbsp;[text]</td><td valign="top">Places a free point at a position.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;midpoint</code></td><td nowrap valign="top"><strong>--a</strong>&nbsp;[point]<br><strong>--b</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">The midpoint of two points.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;midpoint</code></td><td nowrap valign="top"><strong>--of</strong>&nbsp;[segment]<br>--name&nbsp;[text]</td><td valign="top">The midpoint of a segment. One form or the other, never both.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;glider</code></td><td nowrap valign="top"><strong>--host</strong>&nbsp;[object]<br><strong>--at</strong>&nbsp;[coordinate]<br>--name&nbsp;[text]</td><td valign="top">A point pinned to a host curve and free to slide along it. The coordinate only says where to start: the point lands at the nearest spot on the host.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;divide</code></td><td nowrap valign="top"><strong>--a</strong>&nbsp;[point]<br><strong>--b</strong>&nbsp;[point]<br><strong>--parts</strong>&nbsp;[number]</td><td valign="top">Divides the span between two points into equal pieces. <code>--parts</code> is how many pieces, so it makes one fewer points than that, and the answer lists every one.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;divide</code></td><td nowrap valign="top"><strong>--of</strong>&nbsp;[segment]<br><strong>--parts</strong>&nbsp;[number]</td><td valign="top">Divides a segment the same way.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;intersect</code></td><td nowrap valign="top"><strong>--a</strong>&nbsp;[object]<br><strong>--b</strong>&nbsp;[object]<br><strong>--near</strong>&nbsp;[coordinate]<br>--name&nbsp;[text]</td><td valign="top">The crossing of two objects. <code>--near</code> is a hint saying which crossing you meant; the point itself is exact and remembers its branch, so it survives a drag.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;move-point</code></td><td nowrap valign="top"><strong>--point</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[coordinate]</td><td valign="top">Moves a free point. It says which reason it refuses for: locked, managed by the node graph, or a point whose position is computed rather than stored.</td></tr>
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
<tr><td nowrap valign="top"><code>model&nbsp;bisector-two-points</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">The perpendicular bisector of two points.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;line-perpendicular</code></td><td nowrap valign="top"><strong>--base</strong>&nbsp;[segment,&nbsp;line&nbsp;or&nbsp;ray]<br><strong>--through</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">Perpendicular to the base, through a point.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;line-parallel</code></td><td nowrap valign="top"><strong>--base</strong>&nbsp;[segment,&nbsp;line&nbsp;or&nbsp;ray]<br><strong>--through</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">Parallel to the base, through a point.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;bisector-angle</code></td><td nowrap valign="top"><strong>--vertex</strong>&nbsp;[point]<br><strong>--arm1</strong>&nbsp;[point]<br><strong>--arm2</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">The bisector of the angle at the vertex.</td></tr>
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
<tr><td nowrap valign="top"><code>model&nbsp;arc</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--start</strong>&nbsp;[point]<br><strong>--end</strong>&nbsp;[point]<br>--ccw&nbsp;[true&nbsp;or&nbsp;false]<br>--name&nbsp;[text]</td><td valign="top">An arc on a center, from one point to another. <code>--ccw</code> decides which arc you get rather than only its orientation, so it is stated rather than inferred. Counter-clockwise by default.</td></tr>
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
<tr><td nowrap valign="top"><code>model&nbsp;strike</code></td><td nowrap valign="top"><strong>--host</strong>&nbsp;[line]<br><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br>--name&nbsp;[text]</td><td valign="top">The straightedge form. The piece of the line you actually drew. Both ends are points on the host, so it follows the construction when a parent point moves, and it remembers which host it ran along.</td></tr>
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
<tr><td nowrap valign="top"><code>model&nbsp;polygon</code></td><td nowrap valign="top"><strong>--from</strong>&nbsp;[point]<br><strong>--to</strong>&nbsp;[point]<br><strong>--sides</strong>&nbsp;[number]<br>--mode&nbsp;[text]<br>--name&nbsp;[text]</td><td valign="top"><code>--mode</code> says what the two points mean: <code>edge</code> (they are one side), <code>vertex</code> (the first is the center and the second a corner), or <code>midpoint</code> (the first is the center and the second an edge middle). Defaults to <code>edge</code>, and any other value is refused, since the wrong reading gives a polygon of the wrong size without any error.</td></tr>
</tbody>
</table>


## Dimensions

*All of these change the document.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;dimension-linear-points</code></td><td nowrap valign="top"><strong>--a</strong>&nbsp;[point]<br><strong>--b</strong>&nbsp;[point]<br><strong>--offset</strong>&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">Calls out the distance between two points. Nothing is built between them. <code>--offset</code> is how far off that line the dimension sits, and its sign puts it on one side or the other.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;dimension-radius-points</code></td><td nowrap valign="top"><strong>--center</strong>&nbsp;[point]<br><strong>--rim</strong>&nbsp;[point]<br><strong>--offset</strong>&nbsp;[number]<br>--diameter&nbsp;[true&nbsp;or&nbsp;false]<br>--leaderDist&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">A radius called out from two loose points. <code>--diameter</code> shows it as a diameter instead. <code>--leaderDist</code> is how far along the leader the text sits.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;dimension-radius-circle</code></td><td nowrap valign="top"><strong>--target</strong>&nbsp;[circle&nbsp;or&nbsp;arc]<br><strong>--offset</strong>&nbsp;[number]<br>--diameter&nbsp;[true&nbsp;or&nbsp;false]<br>--leaderDist&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">Reads the radius off a circle or arc that is already there and follows it, so changing the circle changes the dimension. The points form cannot do that.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;dimension-angle-points</code></td><td nowrap valign="top"><strong>--vertex</strong>&nbsp;[point]<br><strong>--arm1</strong>&nbsp;[point]<br><strong>--arm2</strong>&nbsp;[point]<br><strong>--offset</strong>&nbsp;[number]<br>--name&nbsp;[text]</td><td valign="top">Calls out the angle at the vertex, between the directions of the two arms.</td></tr>
</tbody>
</table>


## Changing what is there

*All of these change the document.*

<table>
<thead><tr><th align="left" width="33%">Command</th><th align="left" width="33%">Parameters</th><th align="left" width="34%">What it does</th></tr></thead>
<tbody>
<tr><td nowrap valign="top"><code>model&nbsp;rename</code></td><td nowrap valign="top"><strong>--ref</strong>&nbsp;[object]<br><strong>--name</strong>&nbsp;[text]</td><td valign="top">Renames one object.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;hide</code></td><td nowrap valign="top"><strong>--targets</strong>&nbsp;[list&nbsp;of&nbsp;objects]</td><td valign="top">Hides them. Hiding a group hides everything inside it, which is how a construction puts its scaffolding away.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;show</code></td><td nowrap valign="top"><strong>--targets</strong>&nbsp;[list&nbsp;of&nbsp;objects]</td><td valign="top">Shows them again.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;delete</code></td><td nowrap valign="top"><strong>--targets</strong>&nbsp;[list&nbsp;of&nbsp;objects]</td><td valign="top">Deletes them. Do not delete scaffolding: it is what keeps the result associative.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;group</code></td><td nowrap valign="top"><strong>--members</strong>&nbsp;[list&nbsp;of&nbsp;objects]<br><strong>--name</strong>&nbsp;[text]</td><td valign="top">Makes a new group. If one member already sits inside another, it refuses rather than flattening the nesting that was there.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;group-add</code></td><td nowrap valign="top"><strong>--group</strong>&nbsp;[group]<br><strong>--targets</strong>&nbsp;[list&nbsp;of&nbsp;objects]</td><td valign="top">Moves objects into a group that already exists, taking them out of the old one on the way in. A group that is not already there is refused rather than quietly becoming a second group of that name.</td></tr>
<tr><td nowrap valign="top"><code>model&nbsp;mirror</code></td><td nowrap valign="top"><strong>--axis</strong>&nbsp;[segment,&nbsp;line&nbsp;or&nbsp;ray]<br><strong>--targets</strong>&nbsp;[list&nbsp;of&nbsp;objects]</td><td valign="top">Reflects every target across one axis in a single call. They share one map of points, so a corner used by two targets is reflected once and reused.</td></tr>
</tbody>
</table>


## What you cannot write yet

- **Making a document.** Use New in the window.
- **Saving.** Not wired up from a script yet; use Save in the window.
- **Styling.** Objects take the active swatch, and a command cannot set how something looks.

< Previous: [CLI server](cli-server) | Next: [Keyboard shortcuts](shortcuts) >
