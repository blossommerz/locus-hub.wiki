<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Puntos de control

‹ Anterior: [Vértices](node-vertices) | Siguiente: [Separar por tipo](node-separate-by-type) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-control-points.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-control-points.png" width="60" alt="Icono del nodo Puntos de control">&nbsp;&nbsp;&nbsp;Puntos de control (nodo)</h1>

*Los puntos de control Bézier de cualquier arista cúbica, como puntos.*

<p align="center"><a href="../images/es/diagrams/node-control-points-effect.png"><img src="../images/es/diagrams/node-control-points-effect.png" width="560" alt="Una curva de Bézier cúbica entre dos puntos de anclaje huecos; cada anclaje tiene una línea discontinua de tirador hasta un punto de control relleno fuera de la curva."></a></p>

<p align="center"><a href="../images/es/diagrams/node-control-points.png"><img src="../images/es/diagrams/node-control-points.png" width="334" alt="Diagrama del nodo Puntos de control"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Puntos de control

## Entradas

- **Geometría** (cualquiera) — la geometría cuyos tiradores de curva quieres.

## Salidas

- **Puntos** (punto) — un punto en cada uno de los dos tiradores de control de cada arista cúbica, como una lista. **Vacío** para aristas de línea y arco, que no tienen tiradores.

## Para qué sirve Puntos de control

Donde [Vértices](node-vertices) te da las *esquinas* de una forma, Puntos de control te da sus *tiradores de curva* — los puntos de control Bézier fuera de la curva que dan forma a cada arista cúbica. Las aristas rectas y de arco no llevan tiradores, así que no devuelve nada para geometría puramente de línea/arco (una salida limpia de [Separar](node-split), por ejemplo).

Coloréalo distinto de Vértices y previsualiza ambos juntos para leer una curva: esquinas sobre el trazado, tiradores tirando de ella.

## Relacionados

- [Vértices](node-vertices) — los puntos de esquina, el compañero de los tiradores
- [Vista previa](node-preview) — muestra ambos conjuntos de puntos para leer la forma de una curva
