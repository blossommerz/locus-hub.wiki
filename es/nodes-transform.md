<!-- breadcrumb -->
[Home](Home) › Transformar

‹ Anterior: [Arrow Style](node-arrow-style) | Siguiente: [Move](node-move) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-transform.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Nodos de Transformar</h1>

*La categoría Transformar de la paleta de nodos.*

Añade estos desde **Transformar** en el menú de nodos. Cada uno enlaza a su propia página.

<img src="../images/icons/node-move.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Move](node-move)** — copia la geometría escalonada a lo largo de un vector de→hasta (n copias); el gemelo geométrico-vectorial de Translate XY.

<img src="../images/icons/node-translate-xy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Translate XY](node-translate-xy)** — copia la geometría escalonada por un desplazamiento X/Y escrito (n copias), cada una un grupo distinto; el gemelo numérico de Move.

<img src="../images/icons/node-rotate.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Rotate](node-rotate)** — n copias rotadas de la geometría alrededor de un punto central; o conecta un campo de Valor a Angle para rotar cada elemento en su sitio según la imagen (un campo de flujo/orientación).

<img src="../images/icons/node-scale.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Scale](node-scale)** — redimensiona la geometría por un factor uniforme alrededor de un centro (su propio centroide si no se conecta Center); conecta un campo de Valor a Scale para semitonos por elemento guiados por imagen.

<img src="../images/icons/node-mirror.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Mirror](node-mirror)** — refleja la geometría a través de una línea de eje desde Axis Start → Axis End; Add OG conserva el original junto al reflejo.

<img src="../images/icons/node-offset.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Offset](node-offset)** — desfasa la geometría por una distancia con signo; esquina 0 Sharp/1 Round/2 Chamfer/3 None.

<img src="../images/icons/node-fillet.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Fillet](node-fillet)** — redondea esquinas con arcos tangentes de un radio fijo (esquinas donde se encuentran dos aristas rectas; el radio se ajusta automáticamente para caber en cada esquina).

<img src="../images/icons/node-chamfer.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Chamfer](node-chamfer)** — bisela esquinas con aristas rectas (el primo recto de Fillet); Edges = segmentos de bisel por esquina (1 = un bisel plano, más = un redondeo facetado).

<img src="../images/icons/node-array.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Array](node-array)** — copia la geometría en una cuadrícula countX × countY con Spacing X / Y.

<img src="../images/icons/node-array-directed.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Array: Directed](node-array-directed)** — matriz reticular a lo largo de dos vectores base; Vector 1/2 como segmento (a→b) o punta de punto + punto Base (punta − base); para retículas cizalladas / oblicuas / hexagonales; Upright (0/1/2) evita que se incline.

<img src="../images/icons/node-place.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Place](node-place)** — estampa una copia de una geometría sobre cada punto de una lista; su Base Point cae sobre cada punto (centroide si no se conecta).

<img src="../images/icons/node-placevariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[PlaceVariant](node-placevariant)** — estampa un miembro de una Colección en cada sitio, elegido por Index (base 0, con envolvente).

<img src="../images/icons/node-rotatevariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[RotateVariant](node-rotatevariant)** — el gemelo rotacional de PlaceVariant: en cada sitio estampa una roseta rotacional cuya cada copia es un miembro independiente de una Colección, rotada alrededor de Base.

<img src="../images/icons/node-mirrorvariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[MirrorVariant](node-mirrorvariant)** — el gemelo de reflexión de PlaceVariant: en cada sitio un par reflejado cuyo original y reflexión son cada uno un miembro independiente de una Colección, a través de un Axis (Axis A→Axis B).

<img src="../images/icons/node-rotatemirrorvariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[RotateMirrorVariant](node-rotatemirrorvariant)** — el gemelo diédrico: en cada sitio una roseta rotacional reflejada (caleidoscopio) cuya cada copia es un miembro independiente de una Colección — cada ranura de rotación recibe la tesela Y su reflexión.

<img src="../images/icons/node-polar-warp.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Polar Warp](node-polar-warp)** — envuelve el dominio del cuadro delimitador de una geometría sobre un anillo (radio interior/exterior); su X se vuelve ángulo (las aristas se encuentran en +Y), su Y se vuelve radio.
