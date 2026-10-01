<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Vector Math

< Previous: [Math](node-math) | Next: [Compare](node-compare) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-vector-math.png" width="60" alt="Vector Math node icon">&nbsp;&nbsp;&nbsp;Vector Math (node)</h1>

*Arithmetic on vectors, with the operation chosen on the node: Add, Subtract, Scale, Normalize, Dot and Cross.*

<p align="center"><a href="images/diagrams/node-vector-math.png"><img src="images/diagrams/node-vector-math.png" width="334" alt="Vector Math node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Numbers > Vector Math

> [!NOTE]
> This node used to be called **Vector Add**. It is the same node with more
> operations on it, so anything written about Vector Add applies here.

## A vector is a segment, not a point

This is the one thing to get straight before the rest makes sense. Throughout Locus, a vector is a **segment**, a line that runs from its own start to its own end. A bare point is a location, not a displacement, so a point on its own does not say how far or which way.

The node will still take one. A point handed to a vector input is read as the displacement **from Base to that point**, which is the only reading available. A segment is read as start to end, and Base has nothing to do with it.

**An unwired vector input counts as zero.** That is what makes Add with a single vector wired read as "move this by that much", the behavior the old Vector Add had.

## Inputs

- **Vector 1** (any): a segment, or a point read against Base.
- **Vector 2** (any): the same. Ignored by Scale and Normalize, which use Vector 1 alone.
- **Scalar** (number, editable): the multiplier for **Scale**, default 2. The other operations ignore it.
- **Base** (point): where the result is drawn from, and what a bare point input is measured against. Default is the origin.

## Outputs

- **Vector** (curve): the result as a segment, running from Base to Base plus the result.
- **Tip** (point): the far end of that segment, on its own.
- **Value** (number): a number that depends on the operation, below.

## The operations

Pick one from the pulldown on the node body, the same way [Math](node-math) works. The default is **Add**.

| Operation | What it gives back | Value carries |
| --- | --- | --- |
| **Add** | Vector 1 plus Vector 2 | the length of the result |
| **Subtract** | Vector 1 minus Vector 2 | the length of the result |
| **Scale** | Vector 1 times Scalar | the length of the result |
| **Normalize** | Vector 1 at length 1, same direction | the length of the result, which is 1 |
| **Dot** | nothing | the dot product |
| **Cross** | nothing | the cross product |

The first four are vector answers, so Vector and Tip carry the result and Value comes along free, which saves reaching for [Length](node-length).

**Dot** and **Cross** are number answers. There is no vector to draw, so Vector and Tip come back empty and Value is the whole result.

## Two details worth knowing

**Normalizing nothing gives nothing.** A vector of zero length has no direction to preserve, so Normalize hands back zero rather than dividing by almost nothing and throwing the result off to infinity.

**Cross is a signed number, and the sign is the useful part.** In two dimensions the cross product is one number: the signed area of the parallelogram the two vectors make. It is positive when Vector 2 turns counterclockwise from Vector 1 and negative when it turns clockwise. That makes it the short answer to "which side of this is that", which is a question that comes up far more often than the area does.

< Previous: [Math](node-math) | Next: [Compare](node-compare) >

## Related

- [Math](node-math): the same idea for plain numbers.
- [Move](node-move): the usual destination for the Vector output.
- [Array: Directed](node-array-directed): reads its direction inputs as vectors the same way this node does.
- [Length](node-length): when the length is all you were after.
