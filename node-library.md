# The node library

*Every node you can drop into the graph, grouped by the category it lives under in the node menu.*

The node graph is built from **nodes** — boxes with typed input and output sockets that you wire together. The node menu groups them into categories; each category below has its own page listing its nodes, and every node has a page of its own with its inputs, outputs, and parameters.

## Categories

- **[Input](nodes-input)** — sources: Slider, Number, Toggle, Color, Random.
- **[Primitives](nodes-primitives)** — points, segments, lines, circles, arcs, rectangles, grids.
- **[Construct](nodes-construct)** — derived geometry: perpendiculars, bisectors, tangents, midpoints, divisions.
- **[Transform](nodes-transform)** — move, rotate, mirror, scale, array, offset, fillet, chamfer, and the variant scatterers.
- **[Image & Fields](nodes-image-fields)** — reference images, image sampling, and the graph mapper.
- **[Combine](nodes-combine)** — booleans and intersection points.
- **[Data](nodes-data)** — math, measurements, lists, and cleanup helpers.
- **[Display](nodes-display)** — Style, Preview, Realize, and Data Box.

## Clusters

Clusters bundle a sub-graph behind a single node with its own inputs and outputs. See the [Clusters](clusters) section, including the cluster **[Input](node-cluster-input)** and **[Output](node-cluster-output)** nodes.

> [!NOTE]
> Socket types are colour-coded in the graph. See [How the graph works](overview) and the [Data-type reference](data-types).
