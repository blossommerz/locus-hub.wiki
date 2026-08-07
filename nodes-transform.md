<h1><img src="images/icons/nodes-transform.svg" width="60" alt="">&nbsp;&nbsp;&nbsp;Transform nodes</h1>

*The Transform category of the node palette.*

Add these from **Transform** in the node menu. Each links to its own page.

|  |  |
| :-: | :-- |
| <img src="images/icons/node-move.svg" width="39" alt=""> | **[Move](node-move)** — copy geometry stepped along a from→to vector (n copies); the geometry-vector twin of Translate XY. |
| <img src="images/icons/node-translate-xy.svg" width="39" alt=""> | **[Translate XY](node-translate-xy)** — copy geometry stepped by a typed X/Y offset (n copies), each a distinct group; the numeric twin of Move. |
| <img src="images/icons/node-rotate.svg" width="39" alt=""> | **[Rotate](node-rotate)** — n rotated copies of geometry about a centre point; or wire a value Field into Angle to rotate each item in place by the image (a flow/orientation field). |
| <img src="images/icons/node-scale.svg" width="39" alt=""> | **[Scale](node-scale)** — resize geometry by a uniform factor about a centre (its own centroid if no Center is wired); wire a value Field into Scale for per-item image-driven halftones. |
| <img src="images/icons/node-mirror.svg" width="39" alt=""> | **[Mirror](node-mirror)** — reflect geometry across an axis line through Axis Start → Axis End; Add OG keeps the original alongside the mirror. |
| <img src="images/icons/node-offset.svg" width="39" alt=""> | **[Offset](node-offset)** — offset geometry by a signed distance; corner 0 Sharp/1 Round/2 Chamfer/3 None. |
| <img src="images/icons/node-fillet.svg" width="39" alt=""> | **[Fillet](node-fillet)** — round corners with tangent arcs of a set radius (corners where two straight edges meet; radius auto-clamped to fit each corner). |
| <img src="images/icons/node-chamfer.svg" width="39" alt=""> | **[Chamfer](node-chamfer)** — bevel corners with straight edges (the straight cousin of Fillet); Edges = bevel segments per corner (1 = a flat bevel, higher = a faceted round). |
| <img src="images/icons/node-array.svg" width="39" alt=""> | **[Array](node-array)** — copy geometry into a countX × countY grid at Spacing X / Y. |
| <img src="images/icons/node-array-directed.svg" width="39" alt=""> | **[Array: Directed](node-array-directed)** — lattice array along two basis vectors; Vector 1/2 as a segment (a→b) or a point tip + Base point (tip − base); for sheared / oblique / hex lattices; Upright (0/1/2) keeps it from leaning. |
| <img src="images/icons/node-place.svg" width="39" alt=""> | **[Place](node-place)** — stamp a copy of a geometry onto every point in a list; its Base Point lands on each point (centroid if unwired). |
| <img src="images/icons/node-placevariant.svg" width="39" alt=""> | **[PlaceVariant](node-placevariant)** — stamp one member of a Collection onto each site, chosen by Index (0-based, wraps). |
|  | **[RotateVariant](node-rotatevariant)** — the rotational twin of PlaceVariant: at each site it stamps a rotational rosette whose every copy is an independent member of a Collection, rotated about Base. |
|  | **[MirrorVariant](node-mirrorvariant)** — the reflection twin of PlaceVariant: at each site a mirrored pair whose original and reflection are each an independent member of a Collection, across an Axis (Axis A→Axis B). |
|  | **[RotateMirrorVariant](node-rotatemirrorvariant)** — the dihedral twin: at each site a mirrored rotational rosette (kaleidoscope) whose every copy is an independent member of a Collection — each rotation slot gets the tile AND its reflection. |
| <img src="images/icons/node-polar-warp.svg" width="39" alt=""> | **[Polar Warp](node-polar-warp)** — wrap a geometry's bounding-box domain onto an annulus (inner/outer radius); its X becomes angle (edges meet on +Y), its Y becomes radius. |
