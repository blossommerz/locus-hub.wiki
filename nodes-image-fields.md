<!-- breadcrumb -->
[Home](Home) > Image & Fields

< Previous: [Polar Warp](node-polar-warp) | Next: [Image](node-image) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/nodes-image-fields.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Image & Fields nodes</h1>

*The Image & Fields category of the node palette.*

<p align="center"><a href="images/diagrams/image-fields-chain.png"><img src="images/diagrams/image-fields-chain.png" width="100%" alt="The three Image and Fields nodes wired in sequence: an Image node showing a gradient thumbnail feeds Image Sample, whose Field output feeds Graph Mapper's In; Graph Mapper remaps it with Out Min, Out Max and Preview"></a></p>

Add these from **Image & Fields** in the node menu. Each links to its own page.

*The four nodes in sequence: **Image** holds the picture, **Image Sample** turns it into a value **field**, and **Graph Mapper** remaps that field. The field output then drives any field-aware node downstream.*

<img src="images/icons/node-image.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Image](node-image)** - a reference image pinned by two point inputs (lower-left / lower-right) with an Alpha; double-click the node to load a picture, then wire it to Realize.

<img src="images/icons/node-image-sample.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Image Sample](node-image-sample)** - turn an image into a FIELD of values (brightness/R/G/B/alpha) to drive other nodes; click the pills to set channel and wrap (tile/mirror/stretch).

<img src="images/icons/node-graph-mapper.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Graph Mapper](node-graph-mapper)** - remap a value (or a field) through an editable Photoshop-Curves-style curve; drag points on the node, scale into Out Min/Max.

<img src="images/icons/node-blur.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Blur](node-blur)** - soften an image or a field over a disc of the given Radius; Strength mixes the result back with the original.

< Previous: [Polar Warp](node-polar-warp) | Next: [Image](node-image) >
