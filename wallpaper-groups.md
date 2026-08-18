# The 17 wallpaper groups

*How Locus ships the 17 repeating-pattern symmetry types as drop-in cluster presets you feed a motif.*

Any pattern that repeats across a flat surface — a tile, a textile, a pendant face — belongs to exactly one of **17 symmetry types**. Mathematicians call them the wallpaper groups. They are the complete set: every edge-to-edge repeating 2D pattern in the world, no matter how ornate, is built on one of these 17 skeletons of mirrors, rotations, and slides. Learn to work with the groups and you can reproduce, vary, or invent any repeating design on purpose instead of by trial and error.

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

## The 17 groups, side by side

The chart below shows every group twice. The left panel is the **tiling** view — the same motif repeated under that group, with the fundamental-domain tile tinted, the `V1`/`V2` cell vectors marked, and the cluster's node card and legend. The right panel is the **symmetry-elements** view — the same cell in standard international notation, showing mirror lines (double lines), glide lines (dashed), and rotation centres (hexagon = 6-fold, square = 4-fold, triangle = 3-fold, diamond = 2-fold). Together they map the **Pattern**/**Domain** outputs (left) to the **Guides** output (right).

The 17 groups are organised by their underlying lattice.

### Oblique lattice

Only translations and, for `p2`, half-turns — no mirrors or glides.

| Group | Tiling — Pattern + Domain | Symmetry elements — Guides |
|---|---|---|
| **p1** — translations only | <img src="images/wallpaper-groups/p1_clean.png" width="330"> | <img src="images/wallpaper-groups/p1_notation.png" width="330"> |
| **p2** — 2-fold rotations | <img src="images/wallpaper-groups/p2_clean.png" width="330"> | <img src="images/wallpaper-groups/p2_notation.png" width="330"> |

### Rectangular lattice

Mirrors and/or glides running along the cell edges, with `pmg`/`pgg` adding half-turns.

| Group | Tiling — Pattern + Domain | Symmetry elements — Guides |
|---|---|---|
| **pm** — parallel mirror lines | <img src="images/wallpaper-groups/pm_clean.png" width="330"> | <img src="images/wallpaper-groups/pm_notation.png" width="330"> |
| **pg** — parallel glide lines | <img src="images/wallpaper-groups/pg_clean.png" width="330"> | <img src="images/wallpaper-groups/pg_notation.png" width="330"> |
| **pmm** — two perpendicular mirror families | <img src="images/wallpaper-groups/pmm_clean.png" width="330"> | <img src="images/wallpaper-groups/pmm_notation.png" width="330"> |
| **pmg** — mirrors one way, glides + 2-folds the other | <img src="images/wallpaper-groups/pmg_clean.png" width="330"> | <img src="images/wallpaper-groups/pmg_notation.png" width="330"> |
| **pgg** — perpendicular glides + 2-folds, no mirrors | <img src="images/wallpaper-groups/pgg_clean.png" width="330"> | <img src="images/wallpaper-groups/pgg_notation.png" width="330"> |

### Centred rectangular lattice

Alternating mirror and glide lines on a rhombic cell.

| Group | Tiling — Pattern + Domain | Symmetry elements — Guides |
|---|---|---|
| **cm** — alternating mirror and glide lines | <img src="images/wallpaper-groups/cm_clean.png" width="330"> | <img src="images/wallpaper-groups/cm_notation.png" width="330"> |
| **cmm** — perpendicular mirrors + 2-folds off the mirrors | <img src="images/wallpaper-groups/cmm_clean.png" width="330"> | <img src="images/wallpaper-groups/cmm_notation.png" width="330"> |

### Square lattice

4-fold rotations, with mirrors (`p4m`), diagonal mirrors + glides (`p4g`), or none (`p4`).

| Group | Tiling — Pattern + Domain | Symmetry elements — Guides |
|---|---|---|
| **p4** — 4-fold and 2-fold rotations, no mirrors | <img src="images/wallpaper-groups/p4_clean.png" width="330"> | <img src="images/wallpaper-groups/p4_notation.png" width="330"> |
| **p4m** — 4-folds sitting on mirror lines | <img src="images/wallpaper-groups/p4m_clean.png" width="330"> | <img src="images/wallpaper-groups/p4m_notation.png" width="330"> |
| **p4g** — 4-folds off the mirrors; diagonal mirrors, axial glides | <img src="images/wallpaper-groups/p4g_clean.png" width="330"> | <img src="images/wallpaper-groups/p4g_notation.png" width="330"> |

### Hexagonal lattice

3- and 6-fold rotations, with mirrors in the two mirror groups.

| Group | Tiling — Pattern + Domain | Symmetry elements — Guides |
|---|---|---|
| **p3** — 3-fold rotations only | <img src="images/wallpaper-groups/p3_clean.png" width="330"> | <img src="images/wallpaper-groups/p3_notation.png" width="330"> |
| **p3m1** — every 3-fold on a mirror line | <img src="images/wallpaper-groups/p3m1_clean.png" width="330"> | <img src="images/wallpaper-groups/p3m1_notation.png" width="330"> |
| **p31m** — mirrors along the cell edges; some 3-folds off them | <img src="images/wallpaper-groups/p31m_clean.png" width="330"> | <img src="images/wallpaper-groups/p31m_notation.png" width="330"> |
| **p6** — 6-, 3-, and 2-fold rotations, no mirrors | <img src="images/wallpaper-groups/p6_clean.png" width="330"> | <img src="images/wallpaper-groups/p6_notation.png" width="330"> |
| **p6m** — full 6-fold symmetry, mirrors in all six directions | <img src="images/wallpaper-groups/p6m_clean.png" width="330"> | <img src="images/wallpaper-groups/p6m_notation.png" width="330"> |

## The "Upright" option

Nine of the groups sit on a slanted or hexagonal grid, which means the finished block of pattern can come out as a leaning parallelogram rather than a neat rectangle. For those groups — `p1`, `p2`, `cm`, `cmm`, `p3`, `p6`, `p3m1`, `p31m`, `p6m` — the cluster exposes an **Upright** switch that de-skews the result into an axis-aligned block, easier to lay out, crop, and export. The eight always-rectangular groups don't need it, so they don't show the option.

> [!NOTE]
> Turning Upright on squares up the Pattern only. The Domain and Guides overlays keep their original orientation, so don't be surprised if those guide lines sit at an angle to a squared-up pattern.

## Refreshing a dropped cluster

When you drop a cluster into your graph, it brings its own **embedded copy** of the recipe. That makes your file self-contained — but it also means a dropped cluster is a snapshot. If the preset is later improved, an already-placed cluster won't change on its own. To pick up an updated version, **re-drop** a fresh copy from the palette.

> [!CAUTION]
> **Confirm against the build**
> The wallpaper groups here work through the shipped cluster presets — that path is real and all 17 groups are covered. A separate, dedicated built-in symmetry engine (a more polished, one-click way to switch groups) is still in development. Treat the clusters as the current way to work, and check your build before assuming a standalone engine is present.

## Related

- [Clusters](clusters) — how cluster presets behave in the graph.
- [Fundamental domains](fundamental-domains) — the region each group repeats from.
