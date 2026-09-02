<!-- breadcrumb -->
[Home](Home) › [Construir](nodes-construct) › Marca

‹ Anterior: [Perpendicular Offset](node-perpendicular-offset) | Siguiente: [Dimension: Linear](node-dimension-linear) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-tick.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-tick.png" width="60" alt="Icono del nodo Marca">&nbsp;&nbsp;&nbsp;Marca (nodo)</h1>

*Una marca centrada en un punto que se sitúa sobre una línea o un círculo — un segmento corto en una línea, un arco corto en un círculo.*

<p align="center"><img src="../images/es/diagrams/node-tick.png" width="334" alt="Diagrama del nodo Marca"></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Marca

## Entradas

- **Ancla** (punto) — el punto base sobre el objeto anfitrión donde se centra la marca.
- **Anfitrión** (cualquiera) — la línea o el círculo sobre el que se sitúa la marca.
- **Longitud** (número, editable) — la longitud total de la marca.

## Salidas

- **Marca** (curva) — la marca:
  - sobre un anfitrión de tipo **línea**, un **segmento** corto a lo largo de la dirección de la línea, centrado en el ancla;
  - sobre un anfitrión de tipo **círculo**, un **arco** corto de ese círculo centrado en el ángulo del ancla (su semiespacio angular es Longitud ÷ 2 ÷ radio).

## Relacionados

- **En la ventana de Modelado:** las marcas hechas con [Straightedge](draw-straightedge) y [Compass](draw-compass).
- [Convert to Nodes](convert-to-nodes) genera esto para una marca convertida; **Longitud** sale como un **Deslizador** externo — el mismo tamaño que desplazan las flechas del teclado en el lienzo.
