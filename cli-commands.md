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

One command per line, each beginning with `locus`:

    locus model circle-center-point --center "Center" --through "East" --name "Rim"
    locus model arc "Center" "East" "North" --ccw true
    locus model group --members "Bisector A","Bisector B" --name "Construction"
    locus model hide --targets "Construction"

The parts, in order: `locus`, the group (`model`), the command, then its arguments.

- **Some arguments are positional.** They come first, in the order the table gives, and are usually object names. Names with spaces go in double quotes.
- **The rest are flags**, written `--name value`. A flag with no value reads as true.
- **A list flag takes commas**: `--members "Bisector A","Bisector B"`.
- **A coordinate is written `x,y`**, as one argument.
- **Lines run in order, as one undo step.** A whole file commits together, so there is nothing to begin or commit by hand.

## Parameter types

Every argument below carries its type in brackets.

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

## Reading the tables

- Numbered arguments are positional, in that order. The rest are flags.
- Anything in **bold** is required.
- `--name` is optional everywhere it appears. Give one and the new object carries it in the Layers panel.


## Reading the drawing

*None of these change anything.*

| Command | Arguments | What it does |
|---|---|---|
| `locus model summary` | none | A survey of the drawing. |
| `locus model check` | none | A consistency check over the whole drawing. |
| `locus model get` | 1 **ref** [object] | One object in full. |
| `locus model find` | --kind [text]<br>--name [text]<br>--in [text]<br>--style [text]<br>--visible [true or false]<br>--limit [number]<br>--fields [list of text] | Searches. Each flag narrows the result: by kind, by name, by the group something sits in (`--in`), by style, by whether it is visible. `--limit` caps how many come back; `--fields` names which parts of each object to return. |


## Points

*All of these change the document.*

| Command | Arguments | What it does |
|---|---|---|
| `locus model point` | 1 **at** [coordinate]<br>--name [text] | Places a free point at a position. |
| `locus model midpoint` | 1 a [point]<br>2 b [point]<br>--of [segment]<br>--name [text] | The midpoint of two points, or of a segment. Give the two points, or give `--of`, never both. |
| `locus model glider` | 1 **host** [object]<br>2 **at** [coordinate]<br>--name [text] | A point pinned to a host curve and free to slide along it. The coordinate only says where to start: the point lands at the nearest spot on the host. |
| `locus model divide` | 1 a [point]<br>2 b [point]<br>--of [segment]<br>**--parts** [number] | Divides a segment, or the span between two points, into equal pieces. `--parts` is how many pieces, so it makes one fewer points than that, and the answer lists every one. |
| `locus model intersect` | 1 **a** [object]<br>2 **b** [object]<br>**--near** [coordinate]<br>--name [text] | The crossing of two objects. `--near` is a hint saying which crossing you meant; the point itself is exact and remembers its branch, so it survives a drag. |
| `locus model move-point` | 1 **point** [point]<br>2 **to** [coordinate] | Moves a free point. It says which reason it refuses for: locked, managed by the node graph, or a point whose position is computed rather than stored. |


## Lines and rays

*All of these change the document.*

| Command | Arguments | What it does |
|---|---|---|
| `locus model segment` | 1 **from** [point]<br>2 **to** [point]<br>--name [text] | A segment between two points. |
| `locus model line-through-points` | 1 **from** [point]<br>2 **to** [point]<br>--name [text] | An infinite line through two points. |
| `locus model ray` | 1 **from** [point]<br>2 **through** [point]<br>--name [text] | A ray from one point through another. |
| `locus model bisector-two-points` | **--from** [point]<br>**--to** [point]<br>--name [text] | The perpendicular bisector of two points. |
| `locus model line-perpendicular` | 1 **base** [segment, line or ray]<br>2 **through** [point]<br>--name [text] | Perpendicular to the base, through a point. |
| `locus model line-parallel` | 1 **base** [segment, line or ray]<br>2 **through** [point]<br>--name [text] | Parallel to the base, through a point. |
| `locus model bisector-angle` | 1 **vertex** [point]<br>2 **arm1** [point]<br>3 **arm2** [point]<br>--name [text] | The bisector of the angle at the vertex. |
| `locus model tangent-point-circle` | 1 **from** [point]<br>2 **circle** [circle]<br>--near [coordinate]<br>--side [number]<br>--name [text] | A tangent from a point to a circle. Two exist, so give `--near` (which one you meant) or `--side` (1 or -1). With neither, it refuses rather than picking one for you. |


## Circles, arcs and ellipses

*All of these change the document.*

| Command | Arguments | What it does |
|---|---|---|
| `locus model circle-center-point` | **--center** [point]<br>**--through** [point]<br>--name [text] | A circle on a center, through a point. |
| `locus model circle-center-radius` | 1 **center** [point]<br>2 **radiusOf** [object]<br>--name [text] | A circle whose radius is taken from another object, the way a compass carries a span. |
| `locus model circle-center-tangent` | 1 **center** [point]<br>2 **target** [object]<br>--side [number]<br>--name [text] | A circle on a center, tangent to a target. Two satisfy it, one each side, and `--side` (1 or -1) picks. A wrong value is refused rather than rounded to the nearer answer. |
| `locus model arc` | 1 **center** [point]<br>2 **start** [point]<br>3 **end** [point]<br>--ccw [true or false]<br>--name [text] | An arc on a center, from one point to another. `--ccw` is the sweep direction, and it decides which arc you get rather than only its orientation. Counter-clockwise by default. |
| `locus model ellipse` | 1 **center** [point]<br>2 **major** [point]<br>3 **minor** [point]<br>--name [text] | An ellipse from its two axis points. |
| `locus model ellipse-arc` | 1 **center** [point]<br>2 **major** [point]<br>3 **minor** [point]<br>4 **start** [point]<br>5 **end** [point]<br>--ccw [true or false]<br>--name [text] | Part of an ellipse. `--ccw` works as it does for an arc. |


## Polygons and rectangles

*All of these change the document.*

| Command | Arguments | What it does |
|---|---|---|
| `locus model rect-corner-corner` | 1 **from** [point]<br>2 **to** [point]<br>--name [text] | Axis-aligned, from two opposite corners. |
| `locus model rect-edge-width` | 1 **from** [point]<br>2 **to** [point]<br>**--width** [number]<br>--name [text] | One edge from the first point to the second, then a width square to it, so this one is not axis-aligned. A negative width puts it on the other side. |
| `locus model square` | 1 **from** [point]<br>2 **to** [point]<br>--name [text] | A square on one edge. |
| `locus model polygon` | 1 **from** [point]<br>2 **to** [point]<br>**--sides** [number]<br>--mode [text]<br>--name [text] | `--mode` says what the two points mean: `edge` (they are one side), `vertex` (the first is the center and the second a corner), or `midpoint` (the first is the center and the second an edge middle). Defaults to `edge`, and any other value is refused, since the wrong reading gives a polygon of the wrong size without any error. |


## Dimensions

*All of these change the document.*

| Command | Arguments | What it does |
|---|---|---|
| `locus model dimension-linear-points` | 1 **a** [point]<br>2 **b** [point]<br>3 **offset** [number]<br>--name [text] | Calls out the distance between two points. Nothing is built between them. The offset is how far off that line the dimension sits, and its sign puts it on one side or the other. |
| `locus model dimension-radius-points` | 1 **center** [point]<br>2 **rim** [point]<br>3 **offset** [number]<br>--diameter [true or false]<br>--leaderDist [number]<br>--name [text] | A radius called out from two loose points. `--diameter` shows it as a diameter instead. `--leaderDist` is how far along the leader the text sits. |
| `locus model dimension-radius-circle` | 1 **target** [circle or arc]<br>2 **offset** [number]<br>--diameter [true or false]<br>--leaderDist [number]<br>--name [text] | Reads the radius off a circle or arc that is already there and follows it, so changing the circle changes the dimension. The points form cannot do that. |
| `locus model dimension-angle-points` | 1 **vertex** [point]<br>2 **arm1** [point]<br>3 **arm2** [point]<br>4 **offset** [number]<br>--name [text] | Calls out the angle at the vertex, between the directions of the two arms. |


## Changing what is there

*All of these change the document.*

| Command | Arguments | What it does |
|---|---|---|
| `locus model rename` | 1 **ref** [object]<br>**--name** [text] | Renames one object. |
| `locus model hide` | **--targets** [list of objects] | Hides them. Hiding a group hides everything inside it. |
| `locus model show` | **--targets** [list of objects] | Shows them again. |
| `locus model delete` | **--targets** [list of objects] | Deletes them. Do not delete construction scaffolding: it is what keeps the result associative. |
| `locus model group` | **--members** [list of objects]<br>**--name** [text] | Makes a new group. If one member already sits inside another, it refuses rather than flattening the nesting that was there. |
| `locus model group-add` | 1 **group** [group]<br>**--targets** [list of objects] | Moves objects into a group that already exists, taking them out of the old one on the way in. A group that is not already there is refused rather than quietly becoming a second group of that name. |
| `locus model mirror` | 1 **axis** [segment, line or ray]<br>**--targets** [list of objects] | Reflects every target across one axis in a single call. They share one map of points, so a corner used by two targets is reflected once and reused. |


## What you cannot write yet

- **`locus new`.** Document creation is not in the protocol; use New in the window.
- **`locus save`.** Saving is not in the protocol; use Save in the window.
- **`locus pencil`.** Styling is not in the protocol, so objects take the active swatch.
- **A command at a prompt.** The commands above are read from a file and sent to the running app. There is no `locus` program to type at a shell yet.

< Previous: [CLI server](cli-server) | Next: [Keyboard shortcuts](shortcuts) >
