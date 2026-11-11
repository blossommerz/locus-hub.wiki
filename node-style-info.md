<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Style Info

< Previous: [Measure Each](node-measure-each) | Next: [Math](node-math) >

# Node Library

<!-- /breadcrumb -->

# Style Info (node)

*Read the ink a shape is already carrying back out as values.*

**Category:** [Data](nodes-data) | **Add menu:** Data > Style Info

## Inputs

- **Geometry** (any): the shapes to read.

## Outputs

One entry per shape, in the order the items arrive.

| Output | Type | What comes out |
|---|---|---|
| Fill | color | the interior color |
| Stroke | color | the outline color |
| Stroke W | number | stroke width in mm |
| Placement | number | the row of the pulldown it came from: **0** On, **1** Inner, **2** Outer |
| Cap | number | **0** Round, **1** Butt, **2** Projecting |
| Join | number | **0** Round, **1** Miter, **2** Bevel |
| Miter Limit | number | the limit, which only a miter join reads |
| Dash | number | dash length in mm |
| Gap | number | gap length in mm |
| Pattern | any | the whole dash list, for the cases Dash and Gap do not cover |
| Styled | boolean | whether the shape carried any style at all |

## What it is for

It is the inverse of [Style](node-style). **Every output wires straight back into Style**, field for field, so reading the ink off one set of shapes and writing it onto another is two nodes rather than a rebuild. That became possible when Style learned to take a list on all of its inputs.

**Styled is how you tell a bare shape from a deliberate one.** An absent field reports its default, so a shape nobody has styled reads Stroke W 0 exactly as a shape someone set deliberately to zero width does. Styled separates the two, and nothing else does.

## The three pulldowns come out as numbers

Placement, Cap and Join hand back **the row of the pulldown**, not its name. The table above is the whole mapping, and the same numbers go back into Style.

## What counts as one shape

For a **region**, an outer loop and its holes are one shape, so a hole does not take an entry of its own. For anything else, open curves, segments and points, each contour is one entry. That is the same grouping Style reads on its six per-item inputs, which is why a read and a write line up index for index.

< Previous: [Measure Each](node-measure-each) | Next: [Math](node-math) >

## Related

- [Style](node-style): write the ink back on
- [Color](node-color): build a color to write
- [Inspect](node-data-box): look at values without wiring them anywhere
- [Lists & collections](lists-collections): how a list travels one wire