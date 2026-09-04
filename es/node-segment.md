<!-- breadcrumb -->
[Home](Home) › [Primitivas](nodes-primitives) › Segmento

‹ Anterior: [Point: Polar](node-point-polar) | Siguiente: [Line](node-line) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-segment.png" width="60" alt="Icono del nodo Segmento">&nbsp;&nbsp;&nbsp;Segmento (nodo)</h1>

*Una arista finita entre dos puntos — conecta una lista de puntos con un punto único para obtener una lista de segmentos.*

<p align="center"><a href="../images/es/diagrams/node-segment-effect.png"><img src="../images/es/diagrams/node-segment-effect.png" width="460" alt="Un punto único compartido con una lista de tres puntos; un segmento va del punto compartido a cada punto de la lista — un abanico de tres segmentos."></a></p>

<p align="center"><a href="../images/es/diagrams/node-segment.png"><img src="../images/es/diagrams/node-segment.png" width="334" alt="Diagrama del nodo Segmento"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Segmento


## Entradas

- **Inicio** (punto) — el punto donde empieza el segmento.
- **Fin** (punto) — el punto donde termina el segmento.

Las listas de puntos se emparejan índice a índice. Conecta una *lista* de puntos en un lado y un punto *único* en el otro, y ese punto único se comparte con todos los puntos de la lista — un segmento por cada elemento de la lista.

## Salidas

- **Segmento** (curva) — la arista recta finita entre los dos puntos — un solo segmento, o una lista de segmentos cuando se conecta una lista.

## Relacionados

- **En la ventana de Modelado:** [Segmento](draw-segment) — dibuja el mismo segmento directamente en el lienzo.
