<!-- breadcrumb -->
[Inicio](Home) › [Primitivas](nodes-primitives) › Elipse

‹ Anterior: [Arco](node-arc) | Siguiente: [Arco elíptico](node-elliptical-arc) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-ellipse.png" width="60" alt="Icono del nodo Elipse">&nbsp;&nbsp;&nbsp;Elipse (nodo)</h1>

*Una elipse rellena a partir de un centro y dos puntos de eje.*

<p align="center"><a href="../images/es/diagrams/node-ellipse-effect.png"><img src="../images/es/diagrams/node-ellipse-effect.png" width="420" alt="Una elipse a partir de los puntos Centro, Eje mayor y Eje menor; acentuada, con ejes discontinuos."></a></p>

<p align="center"><a href="../images/es/diagrams/node-ellipse.png"><img src="../images/es/diagrams/node-ellipse.png" width="334" alt="Diagrama del nodo Elipse"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Elipse

Un centro más un punto en el eje largo y un punto en el eje corto definen la elipse — los dos puntos de eje dan sus dos radios, y la dirección del punto del eje mayor fija la inclinación, así una elipse puede inclinarse en cualquier ángulo. Empareja las tres listas de puntos índice a índice, una elipse por tripleta. Para un fragmento abierto de una elipse en vez de la forma cerrada completa, usa [Arco elíptico](node-elliptical-arc).

## Entradas

- **Centro** (punto) — el centro de la elipse.
- **Eje mayor** (punto) — un punto en el eje largo; su distancia desde el centro es el radio mayor, y su dirección fija la inclinación.
- **Eje menor** (punto) — un punto en el eje corto; su distancia desde el centro es el radio menor.

## Salidas

- **Geometría** (región) — una elipse por cada tripleta de puntos.

## Relacionados

- **En la vista de modelado:** [Elipse](draw-ellipse) — dibuja la misma elipse directamente en el lienzo.
