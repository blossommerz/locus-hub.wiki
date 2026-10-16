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

| Command | Parameters | What it does |
|---|---|---|
| `model summary` | none | A survey of the drawing. |
| `model find` | --kind [text]<br>--name [text]<br>--in [text]<br>--style [text]<br>--visible [true or false]<br>--limit [number]<br>--fields [list of text] | Searches. Each flag narrows the result: by kind, by name, by the group something sits in, by style, by whether it is visible. `--limit` caps how many come back; `--fields` names which parts of each object to return. |
| `model get` | **--ref** [object] | One object in full. |
| `model check` | none | A consistency check over the whole drawing. |


## Points

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model point` | **--at** [coordinate]<br>--name [text] | Places a free point at a position. |
| `model midpoint` | --a [point]<br>--b [point]<br>--of [segment]<br>--name [text] | The midpoint of two points, or of a segment. Give `--a` and `--b`, or give `--of`, never both. |
| `model glider` | **--host** [object]<br>**--at** [coordinate]<br>--name [text] | A point pinned to a host curve and free to slide along it. The coordinate only says where to start: the point lands at the nearest spot on the host. |
| `model divide` | **--parts** [number]<br>--a [point]<br>--b [point]<br>--of [segment] | Divides a segment, or the span between two points, into equal pieces. `--parts` is how many pieces, so it makes one fewer points than that, and the answer lists every one. |
| `model intersect` | **--a** [object]<br>**--b** [object]<br>**--near** [coordinate]<br>--name [text] | The crossing of two objects. `--near` is a hint saying which crossing you meant; the point itself is exact and remembers its branch, so it survives a drag. |
| `model move-point` | **--point** [point]<br>**--to** [coordinate] | Moves a free point. It says which reason it refuses for: locked, managed by the node graph, or a point whose position is computed rather than stored. |


## Lines and rays

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model segment` | **--from** [point]<br>**--to** [point]<br>--name [text] | A segment between two points. |
| `model line-through-points` | **--from** [point]<br>**--to** [point]<br>--name [text] | An infinite line through two points. |
| `model ray` | **--from** [point]<br>**--through** [point]<br>--name [text] | A ray from one point through another. |
| `model bisector-two-points` | **--from** [point]<br>**--to** [point]<br>--name [text] | The perpendicular bisector of two points. |
| `model line-perpendicular` | **--base** [segment, line or ray]<br>**--through** [point]<br>--name [text] | Perpendicular to the base, through a point. |
| `model line-parallel` | **--base** [segment, line or ray]<br>**--through** [point]<br>--name [text] | Parallel to the base, through a point. |
| `model bisector-angle` | **--vertex** [point]<br>**--arm1** [point]<br>**--arm2** [point]<br>--name [text] | The bisector of the angle at the vertex. |


## Circles, arcs and ellipses

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model circle-center-point` | **--center** [point]<br>**--through** [point]<br>--name [text] | A circle on a center, through a point. |
| `model circle-3-points` | **--a** [point]<br>**--b** [point]<br>**--c** [point]<br>--name [text] | The circle through three points. |
| `model circle-center-radius` | **--center** [point]<br>**--radiusOf** [object]<br>--name [text] | A circle whose radius is taken from another object and keeps tracking it: change the source and the circle follows. Only a circle, arc or segment has a size to lend. |
| `model circle-center-tangent` | **--center** [point]<br>**--target** [object]<br>--side [1 or -1]<br>--name [text] | A circle on a center, tangent to a target. Two satisfy it, one each side, and `--side` picks. |
| `model arc` | **--center** [point]<br>**--start** [point]<br>**--end** [point]<br>--ccw [true or false]<br>--name [text] | An arc on a center, from one point to another. `--ccw` decides which arc you get rather than only its orientation, so it is stated rather than inferred. Counter-clockwise by default. |
| `model ellipse` | **--center** [point]<br>**--major** [point]<br>**--minor** [point]<br>--name [text] | An ellipse from its two axis points. |
| `model ellipse-arc` | **--center** [point]<br>**--major** [point]<br>**--minor** [point]<br>**--start** [point]<br>**--end** [point]<br>--ccw [true or false]<br>--name [text] | Part of an ellipse. `--ccw` works as it does for an arc. |
| `model tangent-point-circle` | **--from** [point]<br>**--circle** [circle]<br>--near [coordinate]<br>--side [0 or 1]<br>--name [text] | A tangent from a point to a circle. Two exist, so give `--near` (which one you meant) or `--side`. With neither, it refuses rather than picking one for you. |
| `model tangent-circle-circle` | **--a** [circle]<br>**--b** [circle]<br>--near [coordinate]<br>--inner [true or false]<br>--side [0 or 1]<br>--name [text] | A tangent to two circles. Four exist, so pick with `--near`, or with `--inner` plus `--side`. |


## Straightedge and compass

*Both change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model tick` | **--host** [object]<br>**--at** [point]<br>--len [number]<br>--name [text] | The short mark. It lies **along** its host, not across it: a short segment collinear with a line host, a short arc of a circle host, centered on the point you name. 4 mm by default, from the same preference the Straightedge and Compass tools read, and `--len` overrides it. |
| `model strike` | **--host** [object]<br>**--from** [point]<br>**--to** [point]<br>--name [text] | The piece you keep: the part of the line or circle you actually drew. Both ends are points on the host, so it follows the construction when a parent point moves, and it remembers which host it ran along. On a circle it takes that circle's own center, so its radius is the compass opening. |


## Polygons and rectangles

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model rect-corner-corner` | **--from** [point]<br>**--to** [point]<br>--name [text] | From two **diagonal** corners, and it refuses two on one edge. The other two corners are derived, as the window's own tool makes them, so they cannot be moved directly. |
| `model rect-edge-width` | **--from** [point]<br>**--to** [point]<br>**--width** [number]<br>--name [text] | One edge from the first point to the second, then a width square to it, so this one is not axis-aligned. A negative width puts it on the other side. |
| `model square` | **--from** [point]<br>**--to** [point]<br>--name [text] | A square on one edge. |
| `model polygon` | **--from** [point]<br>**--to** [point]<br>**--sides** [number]<br>--mode [text]<br>--name [text] | `--mode` says what the two points mean: `edge` (they are one side), `vertex` (the first is the center and the second a corner), or `midpoint` (the first is the center and the second an edge middle). Defaults to `edge`, and any other value is refused, since the wrong reading gives a polygon of the wrong size without any error. |


## Dimensions

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model dimension-linear-points` | **--a** [point]<br>**--b** [point]<br>**--offset** [number]<br>--name [text] | Calls out the distance between two points. Nothing is built between them. `--offset` is how far off that line the dimension sits, and its sign puts it on one side or the other. |
| `model dimension-radius-points` | **--center** [point]<br>**--rim** [point]<br>**--offset** [number]<br>--diameter [true or false]<br>--leaderDist [number]<br>--name [text] | A radius called out from two loose points. `--diameter` shows it as a diameter instead. `--leaderDist` is how far along the leader the text sits. |
| `model dimension-radius-circle` | **--target** [circle or arc]<br>**--offset** [number]<br>--diameter [true or false]<br>--leaderDist [number]<br>--name [text] | Reads the radius off a circle or arc that is already there and follows it, so changing the circle changes the dimension. The points form cannot do that. |
| `model dimension-angle-points` | **--vertex** [point]<br>**--arm1** [point]<br>**--arm2** [point]<br>**--offset** [number]<br>--name [text] | Calls out the angle at the vertex, between the directions of the two arms. |


## Changing what is there

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model rename` | **--ref** [object]<br>**--name** [text] | Renames one object. |
| `model hide` | **--targets** [list of objects] | Hides them. Hiding a group hides everything inside it, which is how a construction puts its scaffolding away. |
| `model show` | **--targets** [list of objects] | Shows them again. |
| `model delete` | **--targets** [list of objects] | Deletes them. Do not delete scaffolding: it is what keeps the result associative. |
| `model group` | **--members** [list of objects]<br>**--name** [text] | Makes a new group. If one member already sits inside another, it refuses rather than flattening the nesting that was there. |
| `model group-add` | **--group** [group]<br>**--targets** [list of objects] | Moves objects into a group that already exists, taking them out of the old one on the way in. A group that is not already there is refused rather than quietly becoming a second group of that name. |
| `model mirror` | **--axis** [segment, line or ray]<br>**--targets** [list of objects] | Reflects every target across one axis in a single call. They share one map of points, so a corner used by two targets is reflected once and reused. |


## What you cannot write yet

- **Making a document.** Use New in the window.
- **Saving.** Not wired up from a script yet; use Save in the window.
- **Styling.** Objects take the active swatch, and a command cannot set how something looks.

< Previous: [CLI server](cli-server) | Next: [Keyboard shortcuts](shortcuts) >
