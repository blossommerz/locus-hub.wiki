# The 17 wallpaper groups

*How Locus ships the 17 repeating-pattern symmetry types as drop-in cluster presets you feed a motif.*

Any pattern that repeats across a flat surface — a tile, a textile, a pendant face — belongs to exactly one of **17 symmetry types**. Mathematicians call them the wallpaper groups. They are the complete set: every edge-to-edge repeating 2D pattern in the world, no matter how ornate, is built on one of these 17 skeletons of mirrors, rotations, and slides. Learn to work with the groups and you can reproduce, vary, or invent any repeating design on purpose instead of by trial and error.

The short codes used throughout this page — `p4m`, `cmm`, `p6m` — are **international (Hermann–Mauguin) notation**, the standard crystallographers' names for these groups. For how to read them (what each letter and number means), how the short and full forms relate, and a downloadable copy of the classic reference chart, see **[Reading the symmetry notation](symmetry-notation)**.

## How the groups ship

Locus gives you each group as a ready-made **cluster preset** — a self-contained bundle of construction steps you drop into your node graph. The presets are named with the standard shorthand: `p1`, `p2`, `pm`, `pg`, `cm`, `pmm`, `pmg`, `pgg`, `cmm`, `p4`, `p4g`, `p4m`, `p3`, `p31m`, `p3m1`, `p6`, and `p6m`. You don't wire up the mirrors and rotations by hand; the cluster carries the whole recipe for that group's symmetry.

To use one:

1. Search the node palette for the group you want (for example, `p4m`) and drop its cluster in.
2. Feed it your **motif** — the small drawing you want repeated.
3. Set the cell size and how many times it repeats across and down.

Each cluster gives you three outputs:

- **Pattern** — the finished tiling.
- **Domain** — the fundamental domain, the smallest region the group repeats from. See [Fundamental domains](fundamental-domains).
- **Guides** — the mirror lines and rotation centres, drawn so you can position your motif against the group's actual symmetry.

## The 17 groups

Each group below is shown as three figures, top to bottom. First, the **tiling** view (full width) — the motif repeated under that group, with the fundamental-domain tile tinted, the `V1`/`V2` cell vectors marked, and a legend for what the cluster makes. Next, the group's **cluster node** — the preset you drop into your node graph, with its `Motif` and `V1` inputs and its **Pattern**, **Domain**, and **Guides** outputs. Last, the **symmetry-elements** view (full width) — the same cell in standard international notation, showing mirror lines (double lines), glide lines (dashed), and rotation centres (hexagon = 6-fold, square = 4-fold, triangle = 3-fold, diamond = 2-fold). The tiling and its tinted domain are the **Pattern**/**Domain** outputs; the notation is the **Guides** output.

The 17 groups are organised by their underlying lattice.

### Oblique lattice

Only translations and, for `p2`, half-turns — no mirrors or glides.

**`p1`** — translations only

<img src="images/wallpaper-groups/p1_clean.png" width="100%" alt="p1 tiling — translations only: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/p1_node.png" width="325" alt="p1 cluster node — Motif and V1 inputs, RepeatX / RepeatY / Upright, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/p1_notation.png" width="100%" alt="p1 symmetry elements — translations only: mirror lines, glide lines and rotation centres in international notation"></a>

**`p2`** — 2-fold rotations

<img src="images/wallpaper-groups/p2_clean.png" width="100%" alt="p2 tiling — 2-fold rotations: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/p2_node.png" width="325" alt="p2 cluster node — Motif and V1 inputs, RepeatX / RepeatY / Upright, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/p2_notation.png" width="100%" alt="p2 symmetry elements — 2-fold rotations: mirror lines, glide lines and rotation centres in international notation"></a>

### Rectangular lattice

Mirrors and/or glides running along the cell edges, with `pmg`/`pgg` adding half-turns.

**`pm`** — parallel mirror lines

<img src="images/wallpaper-groups/pm_clean.png" width="100%" alt="pm tiling — parallel mirror lines: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/pm_node.png" width="325" alt="pm cluster node — Motif and V1 inputs, RepeatX / RepeatY, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/pm_notation.png" width="100%" alt="pm symmetry elements — parallel mirror lines: mirror lines, glide lines and rotation centres in international notation"></a>

**`pg`** — parallel glide lines

<img src="images/wallpaper-groups/pg_clean.png" width="100%" alt="pg tiling — parallel glide lines: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/pg_node.png" width="325" alt="pg cluster node — Motif and V1 inputs, RepeatX / RepeatY, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/pg_notation.png" width="100%" alt="pg symmetry elements — parallel glide lines: mirror lines, glide lines and rotation centres in international notation"></a>

**`pmm`** — two perpendicular mirror families

<img src="images/wallpaper-groups/pmm_clean.png" width="100%" alt="pmm tiling — two perpendicular mirror families: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/pmm_node.png" width="325" alt="pmm cluster node — Motif and V1 inputs, RepeatX / RepeatY, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/pmm_notation.png" width="100%" alt="pmm symmetry elements — two perpendicular mirror families: mirror lines, glide lines and rotation centres in international notation"></a>

**`pmg`** — mirrors one way, glides + 2-folds the other

<img src="images/wallpaper-groups/pmg_clean.png" width="100%" alt="pmg tiling — mirrors one way, glides + 2-folds the other: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/pmg_node.png" width="325" alt="pmg cluster node — Motif and V1 inputs, RepeatX / RepeatY, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/pmg_notation.png" width="100%" alt="pmg symmetry elements — mirrors one way, glides + 2-folds the other: mirror lines, glide lines and rotation centres in international notation"></a>

**`pgg`** — perpendicular glides + 2-folds, no mirrors

<img src="images/wallpaper-groups/pgg_clean.png" width="100%" alt="pgg tiling — perpendicular glides + 2-folds, no mirrors: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/pgg_node.png" width="325" alt="pgg cluster node — Motif and V1 inputs, RepeatX / RepeatY, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/pgg_notation.png" width="100%" alt="pgg symmetry elements — perpendicular glides + 2-folds, no mirrors: mirror lines, glide lines and rotation centres in international notation"></a>

### Centred rectangular lattice

Alternating mirror and glide lines on a rhombic cell.

**`cm`** — alternating mirror and glide lines

<img src="images/wallpaper-groups/cm_clean.png" width="100%" alt="cm tiling — alternating mirror and glide lines: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/cm_node.png" width="325" alt="cm cluster node — Motif and V1 inputs, RepeatX / RepeatY / Upright, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/cm_notation.png" width="100%" alt="cm symmetry elements — alternating mirror and glide lines: mirror lines, glide lines and rotation centres in international notation"></a>

**`cmm`** — perpendicular mirrors + 2-folds off the mirrors

<img src="images/wallpaper-groups/cmm_clean.png" width="100%" alt="cmm tiling — perpendicular mirrors + 2-folds off the mirrors: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/cmm_node.png" width="325" alt="cmm cluster node — Motif and V1 inputs, RepeatX / RepeatY / Upright, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/cmm_notation.png" width="100%" alt="cmm symmetry elements — perpendicular mirrors + 2-folds off the mirrors: mirror lines, glide lines and rotation centres in international notation"></a>

### Square lattice

4-fold rotations, with mirrors (`p4m`), diagonal mirrors + glides (`p4g`), or none (`p4`).

**`p4`** — 4-fold and 2-fold rotations, no mirrors

<img src="images/wallpaper-groups/p4_clean.png" width="100%" alt="p4 tiling — 4-fold and 2-fold rotations, no mirrors: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/p4_node.png" width="325" alt="p4 cluster node — Motif and V1 inputs, RepeatX / RepeatY, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/p4_notation.png" width="100%" alt="p4 symmetry elements — 4-fold and 2-fold rotations, no mirrors: mirror lines, glide lines and rotation centres in international notation"></a>

**`p4m`** — 4-folds sitting on mirror lines

<img src="images/wallpaper-groups/p4m_clean.png" width="100%" alt="p4m tiling — 4-folds sitting on mirror lines: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/p4m_node.png" width="325" alt="p4m cluster node — Motif and V1 inputs, RepeatX / RepeatY, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/p4m_notation.png" width="100%" alt="p4m symmetry elements — 4-folds sitting on mirror lines: mirror lines, glide lines and rotation centres in international notation"></a>

**`p4g`** — 4-folds off the mirrors; diagonal mirrors, axial glides

<img src="images/wallpaper-groups/p4g_clean.png" width="100%" alt="p4g tiling — 4-folds off the mirrors; diagonal mirrors, axial glides: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/p4g_node.png" width="325" alt="p4g cluster node — Motif and V1 inputs, RepeatX / RepeatY, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/p4g_notation.png" width="100%" alt="p4g symmetry elements — 4-folds off the mirrors; diagonal mirrors, axial glides: mirror lines, glide lines and rotation centres in international notation"></a>

### Hexagonal lattice

3- and 6-fold rotations, with mirrors in the two mirror groups.

**`p3`** — 3-fold rotations only

<img src="images/wallpaper-groups/p3_clean.png" width="100%" alt="p3 tiling — 3-fold rotations only: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/p3_node.png" width="325" alt="p3 cluster node — Motif and V1 inputs, RepeatX / RepeatY / Upright, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/p3_notation.png" width="100%" alt="p3 symmetry elements — 3-fold rotations only: mirror lines, glide lines and rotation centres in international notation"></a>

**`p3m1`** — every 3-fold on a mirror line

<img src="images/wallpaper-groups/p3m1_clean.png" width="100%" alt="p3m1 tiling — every 3-fold on a mirror line: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/p3m1_node.png" width="325" alt="p3m1 cluster node — Motif and V1 inputs, RepeatX / RepeatY / Upright, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/p3m1_notation.png" width="100%" alt="p3m1 symmetry elements — every 3-fold on a mirror line: mirror lines, glide lines and rotation centres in international notation"></a>

**`p31m`** — mirrors along the cell edges; some 3-folds off them

<img src="images/wallpaper-groups/p31m_clean.png" width="100%" alt="p31m tiling — mirrors along the cell edges; some 3-folds off them: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/p31m_node.png" width="325" alt="p31m cluster node — Motif and V1 inputs, RepeatX / RepeatY / Upright, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/p31m_notation.png" width="100%" alt="p31m symmetry elements — mirrors along the cell edges; some 3-folds off them: mirror lines, glide lines and rotation centres in international notation"></a>

**`p6`** — 6-, 3-, and 2-fold rotations, no mirrors

<img src="images/wallpaper-groups/p6_clean.png" width="100%" alt="p6 tiling — 6-, 3-, and 2-fold rotations, no mirrors: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/p6_node.png" width="325" alt="p6 cluster node — Motif and V1 inputs, RepeatX / RepeatY / Upright, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/p6_notation.png" width="100%" alt="p6 symmetry elements — 6-, 3-, and 2-fold rotations, no mirrors: mirror lines, glide lines and rotation centres in international notation"></a>

**`p6m`** — full 6-fold symmetry, mirrors in all six directions

<img src="images/wallpaper-groups/p6m_clean.png" width="100%" alt="p6m tiling — full 6-fold symmetry, mirrors in all six directions: the motif repeated with the fundamental-domain tile tinted and the V1/V2 cell vectors marked">

<p align="center"><img src="images/wallpaper-groups/p6m_node.png" width="325" alt="p6m cluster node — Motif and V1 inputs, RepeatX / RepeatY / Upright, and Pattern / Domain / Guides outputs"></p>

<a href="symmetry-notation"><img src="images/wallpaper-groups/p6m_notation.png" width="100%" alt="p6m symmetry elements — full 6-fold symmetry, mirrors in all six directions: mirror lines, glide lines and rotation centres in international notation"></a>

## The "Upright" option

Nine of the groups sit on a slanted or hexagonal grid, which means the finished block of pattern can come out as a leaning parallelogram rather than a neat rectangle. For those groups — `p1`, `p2`, `cm`, `cmm`, `p3`, `p6`, `p3m1`, `p31m`, `p6m` — the cluster exposes an **Upright** switch that de-skews the result into an axis-aligned block, easier to lay out, crop, and export. The eight always-rectangular groups don't need it, so they don't show the option.

> [!NOTE]
> Turning Upright on squares up the Pattern only. The Domain and Guides overlays keep their original orientation, so don't be surprised if those guide lines sit at an angle to a squared-up pattern.

## Refreshing a dropped cluster

When you drop a cluster into your node graph, it brings its own **embedded copy** of the recipe. That makes your file self-contained — but it also means a dropped cluster is a snapshot. If the preset is later improved, an already-placed cluster won't change on its own. To pick up an updated version, **re-drop** a fresh copy from the palette.

> [!CAUTION]
> **Confirm against the build**
> The wallpaper groups here work through the shipped cluster presets — that path is real and all 17 groups are covered. A separate, dedicated built-in symmetry engine (a more polished, one-click way to switch groups) is still in development. Treat the clusters as the current way to work, and check your build before assuming a standalone engine is present.

## Related

- [Clusters](clusters) — how cluster presets behave in the node graph.
- [Fundamental domains](fundamental-domains) — the region each group repeats from.
