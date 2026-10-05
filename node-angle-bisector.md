<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Angle Bisector

< Previous: [Perpendicular Bisector](node-perpendicular-bisector) | Next: [Tangent](node-tangent) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-angle-bisector.png" width="60" alt="Angle Bisector node icon">&nbsp;&nbsp;&nbsp;Angle Bisector (node)</h1>

*Bisects an angle: vertex + two arms (points, or segments/rays/lines).*

<p align="center"><a href="images/diagrams/node-angle-bisector-effect.png"><img src="images/diagrams/node-angle-bisector-effect.png" width="620" alt="Two frames. Left, Line (default): a vertex with two arms and the bisector in curve green drawn as a full line running both ways through the vertex; equal-angle tick marks show the two halves are equal. Right, Only Ray: the same angle, but the bisector is a ray anchored at the vertex and running forward only."></a></p>

<p align="center"><a href="images/diagrams/node-angle-bisector.png"><img src="images/diagrams/node-angle-bisector.png" width="334" alt="Angle Bisector node diagram"></a></p>

Two lines with no vertex bisect their crossing. 'Only Ray' toggle outputs a ray from the vertex instead of a full line.

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Angle Bisector


## Inputs

- **Vertex** (point): the corner point the bisector sits at (ignored in the two-line form).
- **Arm 1** (any): the first arm, as a point or as a line/ray/segment.
- **Arm 2** (any): the second arm, as a point or as a line/ray/segment.
- **Side** (on/off): which side of the arms the bisector is taken on when the two-line form is ambiguous.
- **Only Ray** (on/off): output a forward ray from the vertex instead of a full line.

## Outputs

- **Line** (curve): the bisecting line (or ray, with Only Ray on).

## Two ways to give the arms

**Arm 1** and **Arm 2** are typed *any*, and the node has two forms depending on what they are:

- **Two points + a Vertex**: the bisector sits at the Vertex, splitting the angle between the Vertex->Arm 1 and Vertex->Arm 2 directions. (Point lists pair index-for-index.)
- **Two lines / rays / segments, with no Vertex**: the bisector runs through the two lines' crossing; the Vertex input is ignored. (Parallel lines bisect to the line midway between them.)
- **Mixed**: one line arm and one point arm, with a Vertex - each arm contributes a direction outward from the Vertex, and the bisector sits at the Vertex.

Turn on **Only Ray** to emit a ray from the anchor instead of a full line.

< Previous: [Perpendicular Bisector](node-perpendicular-bisector) | Next: [Tangent](node-tangent) >

## Related

- **In the modeling view:** [Line: Angle Bisector](construct-angle-bisector) - construct the same angle bisector directly on the canvas.
