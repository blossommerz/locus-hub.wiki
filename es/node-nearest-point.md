<!-- breadcrumb -->
[Inicio](Home) › [Construir](nodes-construct) › Punto más cercano

‹ Anterior: [Punto en elipse](node-point-on-ellipse) | Siguiente: [Desfase perpendicular](node-perpendicular-offset) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-nearest-point.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-nearest-point.png" width="60" alt="Icono del nodo Punto más cercano">&nbsp;&nbsp;&nbsp;Punto más cercano (nodo)</h1>

*El único punto, de un conjunto, que está más cerca de una ubicación objetivo.*

<p align="center"><img src="../images/es/diagrams/node-nearest-point.png" width="334" alt="Diagrama del nodo Punto más cercano"></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Punto más cercano

## Entradas

- **Puntos** (punto) — un conjunto de puntos entre los que elegir.
- **X** (número, editable) / **Y** (número, editable) — la ubicación objetivo.

## Salidas

- **Punto** (punto) — el único punto del conjunto más cercano a (X, Y). Vacío si el conjunto está vacío.

## Para qué sirve

Cuando varios puntos salen de un nodo, Punto más cercano elige el que realmente quieres decir señalando *dónde* debería estar. Su uso principal es desambiguar un cruce: [Puntos de intersección](node-intersection-points) devuelve **cada** lugar donde se cruzan dos objetos, y una ubicación objetivo distingue el cruce concreto que quieres — de la misma manera que la vista de modelado recuerda qué cruce eligió una intersección.

## Relacionado

- [Puntos de intersección](node-intersection-points) — la fuente habitual del conjunto.
- [Convertir a nodos](convert-to-nodes) lo usa para reproducir el cruce elegido de una construcción: el objetivo es la semilla que guardó el original, así que el punto reconstruido cae en la misma intersección.
