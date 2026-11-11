<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Reverse Direction

< Previous: [Move](node-move) | Next: [Correct Path Direction](node-correct-path-direction) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-reverse-direction.png" width="60" alt="Reverse Direction node icon">&nbsp;&nbsp;&nbsp;Reverse Direction (node)</h1>

*Flip which way a curve runs.*

<p align="center"><a href="images/diagrams/node-reverse-direction-effect.png"><img src="images/diagrams/node-reverse-direction-effect.png" width="520" alt="Two rows, each showing the same thing before and after, with an arrow between. The top row is an open green curve carrying green chevrons: on the left they run one way with start at the left end, on the right they run the other way and start has moved to the other end. The bottom row is a closed four-sided region with an orange fill and orange chevrons tracing its boundary: on the left they run one way round it, on the right the other way. The shape itself is identical in all four."></a></p>

<p align="center"><a href="images/diagrams/node-reverse-direction.png"><img src="images/diagrams/node-reverse-direction.png" width="334" alt="Reverse Direction node diagram"></a></p>

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Reverse Direction

Every curve runs one way. A segment goes from its start to its end, an arc sweeps around one way rather than the other, and things downstream read that direction. This flips it.

## Inputs

- **Geometry** (any): the curves to turn around.

## Outputs

- **Geometry** (any): the same curves, running the other way.

## Not the same as Reverse

[Reverse](node-reverse) turns a **list** back to front. This turns a **curve** back to front. Both readings of the word are reasonable, which is why they are two nodes rather than one with a switch, and why each names the other.

If you have five segments and you want the fifth one first, that is Reverse. If you want each of them pointing the other way, that is this node.

## Why direction matters

- A segment wired into [Move](node-move)'s Vector socket **is** a displacement, with its start and end standing for from and to. Reverse it and the move goes the other way, with no wires to swap.
- Direction is what tells one side of a curve from the other, so [Offset](node-offset) and the weave nodes read it to decide which side is which.

## A chain reverses as a whole

Turning a closed shape around is two things at once: every curve in it flips, **and** their order reverses. Doing only the first would leave the end of one curve no longer meeting the start of the next, and a closed loop would stop closing. This node does both together, so a region stays a region.

**Points pass through untouched.** A point has no direction, and inventing one for it would be a guess. A list of points comes back as the same list, in the same order.

< Previous: [Move](node-move) | Next: [Correct Path Direction](node-correct-path-direction) >

## Related

- [Reverse](node-reverse): reorders a list, rather than turning curves around.
- [Move](node-move): takes a segment as its vector, which is what makes reversing one useful.
- [Offset](node-offset): reads curve direction to tell one side from the other.
