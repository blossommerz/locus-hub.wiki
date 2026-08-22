<!-- breadcrumb -->
[Home](Home) › [Data](nodes-data) › Math

‹ Previous: [Filter by Index](node-filter-by-index) | Next: [Separate XY](node-separate-xy) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-math.png" width="60" alt="Math node icon">&nbsp;&nbsp;&nbsp;Math (node)</h1>

*Combine two numbers (Add / Subtract / Multiply / Divide / Modulo) from an inline pulldown; guards divide-by-zero and non-finite results.*

<p align="center"><a href="images/diagrams/node-math.png"><img src="images/diagrams/node-math.png" width="334" alt="Math node diagram"></a></p>

**Category:** [Data](nodes-data) · **Add menu:** Data ▸ Math


## Inputs

- **A** (number) — the first operand.
- **B** (number) — the second operand.

## Outputs

- **Result** (number) — A and B combined by the chosen operation.

> [!NOTE]
> **Modulo** returns the remainder of A ÷ B and always **wraps positive** (unlike a raw `%`), so it's safe for wrapping an index or a negative offset back into range — a value just below 0 comes out just below B, not negative.
