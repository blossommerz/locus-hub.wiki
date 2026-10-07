<!-- breadcrumb -->
[Home](Home) > Output

< Previous: [Input](node-cluster-input) | Next: [Auto Mirror](auto-mirror) >

# Clusters

<!-- /breadcrumb -->

<h1><img src="images/icons/node-cluster-output.png" width="60" alt="Output node icon">&nbsp;&nbsp;&nbsp;Output (node)</h1>

*Declare a cluster output socket; add one while editing a cluster.*

Only available inside a cluster.

<p align="center"><a href="images/diagrams/node-cluster-output.png"><img src="images/diagrams/node-cluster-output.png" width="334" alt="Cluster Output node diagram"></a></p>

**Category:** [Cluster](clusters) | **Add menu:** Cluster > Output


## Inputs

- **In** (any): the value inside the cluster that should come out. Whatever you wire here becomes the cluster's output on this socket.
- **Order** (number, editable, default 1): where this socket sits on the cluster's face, counting from the top. Renumber it and the socket moves, and Tidy restacks the proxies inside to match.

## Outputs

None on this node. Its socket appears on the outside of the cluster, not here.

## What it is for

The other half of the pair. Wire a result to this node inside a cluster and it becomes a socket on the outside, so the parent node graph can take that result out.

Only available while editing a cluster. Add one per value the cluster should hand back.


< Previous: [Input](node-cluster-input) | Next: [Auto Mirror](auto-mirror) >
