<!-- breadcrumb -->
[Inicio](Home) › [Primitivas](nodes-primitives) › Línea

‹ Anterior: [Segmento](node-segment) | Siguiente: [Rayo](node-ray) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-line.png" width="60" alt="Icono del nodo Línea">&nbsp;&nbsp;&nbsp;Línea (nodo)</h1>

*La línea infinita que pasa por dos puntos (una línea larga, no un segmento finito) — conecta una lista de puntos con un punto único para obtener una lista de líneas.*

<p align="center"><a href="../images/es/diagrams/node-line-effect.png"><img src="../images/es/diagrams/node-line-effect.png" width="480" alt="Un punto único compartido con una lista de tres puntos; una línea infinita pasa por el punto compartido y cada punto de la lista — un haz de tres líneas."></a></p>

<p align="center"><a href="../images/es/diagrams/node-line.png"><img src="../images/es/diagrams/node-line.png" width="334" alt="Diagrama del nodo Línea"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Línea


## Entradas

- **Punto 1** (punto) — el primer punto por el que pasa la línea.
- **Punto 2** (punto) — el segundo punto por el que pasa la línea.

Las listas de puntos se emparejan índice a índice. Conecta una *lista* de puntos en un lado y un punto *único* en el otro, y ese punto único se comparte con todos los puntos de la lista — una línea por cada elemento de la lista. Cuando ambas listas tienen más de un elemento pero longitudes distintas, se emparejan según la longitud de la lista más corta.

## Salidas

- **Línea** (curva) — la línea infinita que pasa por cada par de puntos — una sola línea, o una lista de líneas cuando se conecta una lista.

## Relacionado

- **En la vista de modelado:** [Línea](draw-line) — dibuja la misma línea directamente en el lienzo.
