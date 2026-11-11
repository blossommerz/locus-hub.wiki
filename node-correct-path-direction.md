<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Correct Path Direction

< Previous: [Reverse Direction](node-reverse-direction) | Next: [Translate XY](node-translate-xy) >

# Node Library

<!-- /breadcrumb -->

# Correct Path Direction (node)

*Turn each closed loop the way its nesting says it should run.*

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Correct Path Direction

## Inputs

- **Geometry** (any): the shapes to settle.

## Outputs

- **Geometry** (any): the same shapes, with each loop turned the way it should run.

## What it is for

**Mirroring is why anyone needs this.** A reflection reverses the way a loop runs, so a motif and its mirrored copy wind opposite ways, and a pattern built on mirror lines then fills solid in one cell and inside out in the next. This node works out which way each loop should run and turns it: counterclockwise on its own, and against whatever contains it, which is what makes a hole read as a hole rather than as a second solid.

[Reverse Direction](node-reverse-direction) is the manual version. It turns whatever you hand it, whether or not that is the way round you wanted.

Nesting is judged **within each region**, so a loop is settled against the loops containing it rather than against everything in the drawing. Open runs and points have no direction and pass through untouched.

< Previous: [Reverse Direction](node-reverse-direction) | Next: [Translate XY](node-translate-xy) >

## Related

- [Reverse Direction](node-reverse-direction): turn a loop by hand
- [Correct Path Direction](correct-path-direction): the same job on the modeling side
- [Compound Path](node-compound-path): settles directions as part of compounding
- [Regions & booleans](regions-booleans): what a direction decides