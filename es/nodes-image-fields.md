<!-- breadcrumb -->
[Home](Home) › Imagen y campos

‹ Anterior: [Polar Warp](node-polar-warp) | Siguiente: [Image](node-image) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-image-fields.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Nodos de Imagen y campos</h1>

*La categoría Imagen y campos de la paleta de nodos.*

<p align="center"><a href="../images/es/diagrams/image-fields-chain.png"><img src="../images/es/diagrams/image-fields-chain.png" width="100%" alt="Los tres nodos de Imagen y campos conectados en secuencia: un nodo Image mostrando una miniatura de degradado alimenta a Image Sample, cuya salida Field alimenta la entrada In de Graph Mapper; Graph Mapper la remapea con Out Min, Out Max y Preview"></a></p>

Añade estos desde **Imagen y campos** en el menú de nodos. Cada uno enlaza a su propia página.

*Los tres nodos en secuencia: **Image** guarda la imagen, **Image Sample** la convierte en un **campo** de valores, y **Graph Mapper** remapea ese campo. La salida del campo impulsa entonces cualquier nodo compatible con campos aguas abajo.*

<img src="../images/icons/node-image.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Image](node-image)** — una imagen de referencia anclada por dos entradas de punto (inferior-izquierda / inferior-derecha) con un Alfa; haz doble clic en el nodo para cargar una imagen, luego conéctala a Realize.

<img src="../images/icons/node-image-sample.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Image Sample](node-image-sample)** — convierte una imagen en un CAMPO de valores (brillo/R/G/B/alfa) para impulsar otros nodos; haz clic en las pastillas para fijar canal y envolvente (mosaico/espejo/estirar).

<img src="../images/icons/node-graph-mapper.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Graph Mapper](node-graph-mapper)** — remapea un valor (o un campo) a través de una curva editable estilo Curvas de Photoshop; arrastra puntos en el nodo, escala a Out Min/Max.
