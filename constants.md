<!-- breadcrumb -->
[Home](Home) > Constants & unit conversions

< Previous: [Lists & collections](lists-collections) | Next: [Overview](node-library) >

# The Nodes Window

<!-- /breadcrumb -->

# Constants & unit conversions

*Named values you can drop straight into the node graph - math constants and millimeter <-> working-unit conversions - just by typing their name.*

In the node palette, type a constant's **name** and press Enter: Locus drops a [Number](node-number) node holding that value, named after the constant. The names are **fuzzy-matched**, so a few letters find them (`gold` -> `goldenAngle`, `mmto` -> the mm-to-unit family). See [Adding & connecting nodes](adding-nodes) for the quick-entry palette.

## Math constants

| Name | Value | Notes |
|---|---|---|
| `pi` | 3.14159... | π |
| `tau` | 6.28319... | 2π - a full turn; `tau / N` divides the circle into N |
| `e` | 2.71828... | Euler's number |
| `phi` | 1.61803... | the golden ratio |
| `sqrt 2` | 1.41421... | |
| `sqrt 3` | 1.73205... | |
| `sqrt 5` | 2.23607... | |
| `silver` | 2.41421... | the silver ratio, 1 + sqrt 2 |
| `goldenAngle` | 137.50776 degrees | in **degrees**, matching Rotate's Angle |

## Unit-conversion constants

Because [node numbers are always millimeters](preferences#the-node-graph-is-always-millimeters), these constants convert to and from your **working unit**. Multiply a value by one to move it across units.

| Name | Value | Use |
|---|---|---|
| `intomm` | 25.4 | inches -> mm |
| `mmtoin` | 0.03937... | mm -> inches |
| `fttomm` / `mmtoft` | 304.8 / 0.00328... | feet <-> mm |
| `mtomm` / `mmtom` | 1000 / 0.001 | meters <-> mm |
| `sqintosqmm` / `sqmmtosqin` | 645.16 / 0.00155... | square inches <-> mm2 |

The same four (length both ways, area both ways) exist for every non-mm unit, and any new unit added to the app gets its set automatically.

---

## Examples

### `goldenAngle` - a phyllotaxis scatter

<p align="center"><a href="images/diagrams/const-golden-angle.png"><img src="images/diagrams/const-golden-angle.png" width="100%" alt="A phyllotaxis sunflower scatter - points placed at successive 137.5 degrees turns, radius growing with the square root of the index"></a></p>

Place each item `goldenAngle` further round than the last and the turns never line up - the even, non-repeating spread that packs a sunflower. **Node setup:** [Series](node-series) -> [Math](node-math) x `goldenAngle` (the angles) and Math `^ 0.5` x spacing (the radii) -> [Point: Polar](node-point-polar) -> [Place](node-place). Full walkthrough on the [Phyllotaxis](phyllotaxis) page.

### `tau` - even N-fold symmetry

<p align="center"><a href="images/diagrams/const-tau.png"><img src="images/diagrams/const-tau.png" width="60%" alt="A dart rotated by tau over 6 into a clean six-fold rosette"></a></p>

A full turn is `tau`, so `tau / N` divides the circle into exactly N - no typing 60 and hoping. **Node setup:** [Number](node-number) `tau` -> [Math](node-math) (/ 6) -> [Rotate](node-rotate) (Angle from the result, Repeat 6, Center at the origin) -> a clean six-fold rosette.

### `mmtoin` - working in inches

<p align="center"><a href="images/diagrams/const-unit-convert.png"><img src="images/diagrams/const-unit-convert.png" width="80%" alt="A 25.4 mm value multiplied by mmtoin gives 1.00 in"></a></p>

The node graph is always in millimeters; multiply a value by `mmtoin` to read or export it in inches (`intomm` goes the other way, `sqmmtosqin` for areas). **Node setup:** the value -> [Math](node-math) (x `mmtoin`).

< Previous: [Lists & collections](lists-collections) | Next: [Overview](node-library) >

## Related

- [Adding & connecting nodes](adding-nodes): the quick-entry palette | [Math](node-math) | [Phyllotaxis](phyllotaxis)
