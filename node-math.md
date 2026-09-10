<!-- breadcrumb -->
[Home](Home) › [Data](nodes-data) › Math

‹ Previous: [Keep by Pattern](node-keep-by-pattern) | Next: [Separate XY](node-separate-xy) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-math.png" width="60" alt="Math node icon">&nbsp;&nbsp;&nbsp;Math (node)</h1>

*Combine two numbers (Add / Subtract / Multiply / Divide / Modulo / Power) from an inline pulldown; guards divide-by-zero and non-finite results. List-aware.*

<p align="center"><a href="images/diagrams/node-math.png"><img src="images/diagrams/node-math.png" width="334" alt="Math node diagram"></a></p>

**Category:** [Data](nodes-data) · **Add menu:** Data ▸ Math


## Inputs

- **A** (number) — the first operand.
- **B** (number) — the second operand.

> [!NOTE]
> Any operand that stands for a length is in **millimeters**, like every other number on the node side. To read a result out in another unit, multiply by one of the conversion constants: `value × mmtoin` gives inches, `area × sqmmtosqin` gives square inches. See [Constants & unit conversions](constants).

## Outputs

- **Result** (number) — A and B combined by the chosen operation.

> [!NOTE]
> **Modulo** returns the remainder of A ÷ B and always **wraps positive** (unlike a raw `%`), so it's safe for wrapping an index or a negative offset back into range — a value just below 0 comes out just below B, not negative.
>
> **Power** raises A to the B (`A^B`) — so `A ^ 0.5` is a square root, the trick the [Phyllotaxis](phyllotaxis) recipe uses to grow its radius evenly.

## List-aware

A and B don't have to be single numbers. Feed a **list** into either and Math maps the operation over it: a list against a scalar **broadcasts** (the scalar applies to every element), and two lists **pair index-for-index** (to the shorter one). That's what turns a [Series](node-series) of indices into a whole list of angles or radii in one node. See [Lists & collections](lists-collections).
