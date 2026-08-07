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
