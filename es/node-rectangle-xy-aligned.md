<!-- breadcrumb -->
[Inicio](Home) › [Primitivas](nodes-primitives) › Rectángulo: Alineado a ejes

‹ Anterior: [Arco elíptico](node-elliptical-arc) | Siguiente: [Rectángulo: Dirigido](node-rectangle-directed) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rectangle-xy-aligned.png" width="60" alt="Icono del nodo Rectángulo: Alineado a ejes">&nbsp;&nbsp;&nbsp;Rectángulo: Alineado a ejes (nodo)</h1>

*Un rectángulo alineado a los ejes a partir de dos esquinas opuestas.*

<p align="center"><a href="../images/es/diagrams/node-rectangle-xy-aligned-effect.png"><img src="../images/es/diagrams/node-rectangle-xy-aligned-effect.png" width="400" alt="Un rectángulo alineado a los ejes a partir de dos puntos de esquina opuestos, dibujado en acento."></a></p>

<p align="center"><a href="../images/es/diagrams/node-rectangle-xy-aligned.png"><img src="../images/es/diagrams/node-rectangle-xy-aligned.png" width="334" alt="Diagrama del nodo Rectángulo: Alineado a ejes"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Rectángulo: Alineado a ejes

Dos esquinas diagonalmente opuestas definen un rectángulo vertical cuyos lados corren a lo largo de X e Y — las esquinas fijan su ancho y alto, y nunca se inclina. Empareja las dos listas de esquinas índice a índice, un rectángulo por par. Para un rectángulo que pueda situarse en cualquier ángulo, usa [Rectángulo: Dirigido](node-rectangle-directed).

## Entradas

- **Esquina** (punto) — una esquina.
- **Opuesta** (punto) — la esquina diagonalmente opuesta.

## Salidas

- **Geometría** (región) — un rectángulo por par de esquinas.

## Relacionado

- **En la vista de modelado:** [Rectángulo (alineado a ejes)](draw-rect-xy) — dibuja el mismo rectángulo directamente en el lienzo.
