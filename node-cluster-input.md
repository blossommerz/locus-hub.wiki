<!-- breadcrumb -->
[Home](Home) > Input

< Previous: [Working with clusters](clusters) | Next: [Output](node-cluster-output) >

# Clusters

<!-- /breadcrumb -->

<h1><img src="images/icons/node-cluster-input.png" width="60" alt="Input node icon">&nbsp;&nbsp;&nbsp;Input (node)</h1>

*Declare a cluster input socket; add one while editing a cluster.*

Only available inside a cluster.

<p align="center"><a href="images/diagrams/node-cluster-input.png"><img src="images/diagrams/node-cluster-input.png" width="334" alt="Cluster Input node diagram"></a></p>

**Category:** [Cluster](clusters) | **Add menu:** Cluster > Input


## Inputs

- **Order** (number, editable, default 1): where this socket sits on the cluster's face, counting from the top. Renumber it and the socket moves, and Tidy restacks the proxies inside to match.

Nothing is wired into this node, so Order is typed straight into its row rather than fed from elsewhere.

## Outputs

- **Out** (any): whatever arrives on this input from outside the cluster.

## What it is for

A cluster is a group of nodes folded into one node. This declares a socket on the outside of it: wire something into the cluster from the parent node graph and it arrives here, at this node's output, for the nodes inside to use.

Only available while you are editing a cluster. Add one per value the cluster needs from outside.


< Previous: [Working with clusters](clusters) | Next: [Output](node-cluster-output) >
