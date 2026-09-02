<!-- breadcrumb -->
[Home](Home) › [Primitivas](nodes-primitives) › Arco

‹ Anterior: [Círculo: 3 puntos](node-circle-3-points) | Siguiente: [Elipse](node-ellipse) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-arc.png" width="60" alt="Icono del nodo Arco">&nbsp;&nbsp;&nbsp;Arco (nodo)</h1>

*Un arco circular a partir de un centro, un punto de inicio y un punto de fin.*

<p align="center"><a href="../images/es/diagrams/node-arc-effect.png"><img src="../images/es/diagrams/node-arc-effect.png" width="400" alt="Un arco producido a partir de los puntos Centro, Inicio y Fin; en color de acento, con radios discontinuos."></a></p>

<p align="center"><a href="../images/es/diagrams/node-arc.png"><img src="../images/es/diagrams/node-arc.png" width="334" alt="Diagrama del nodo Arco"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Arco

El arco es la porción de un círculo centrado en **Centro** que corre desde el punto **Inicio** hasta el punto **Fin**. El radio es la distancia del centro al inicio; el punto de fin fija dónde se detiene el arco. Empareja las tres listas de puntos índice a índice, un arco por tripleta. A diferencia de los nodos de círculo cerrado, su salida es una **curva** abierta.

## Entradas

- **Centro** (punto) — el centro del círculo subyacente.
- **Inicio** (punto) — dónde empieza el arco; su distancia al centro es el radio.
- **Fin** (punto) — la dirección hacia la que barre el arco, donde termina.

## Salidas

- **Arco** (curva) — un arco abierto por cada tripleta de puntos.

## Relacionado

- **En la vista de modelado:** [Arco](draw-arc) — dibuja el mismo arco directamente en el lienzo.
