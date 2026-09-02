<!-- breadcrumb -->
[Inicio](Home) › [Primitivas](nodes-primitives) › Arco elíptico

‹ Anterior: [Elipse](node-ellipse) | Siguiente: [Rectángulo: alineado a ejes](node-rectangle-xy-aligned) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-elliptical-arc.png" width="60" alt="Icono del nodo Arco elíptico">&nbsp;&nbsp;&nbsp;Arco elíptico (nodo)</h1>

*Un arco que recorre una elipse.*

<p align="center"><a href="../images/es/diagrams/node-elliptical-arc-effect.png"><img src="../images/es/diagrams/node-elliptical-arc-effect.png" width="420" alt="Un arco de una elipse, dibujado en acento."></a></p>

<p align="center"><a href="../images/es/diagrams/node-elliptical-arc.png"><img src="../images/es/diagrams/node-elliptical-arc.png" width="334" alt="Diagrama del nodo Arco elíptico"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Arco elíptico

El centro, el punto del eje mayor y el punto del eje menor definen una elipse subyacente exactamente como en [Elipse](node-ellipse); los puntos **Inicio** y **Fin** marcan entonces dónde comienza y termina el arco a lo largo de esa elipse. El resultado es una **curva** abierta, no una región cerrada. Empareja las cinco listas de puntos índice a índice, un arco por conjunto.

## Entradas

- **Centro** (punto) — el centro de la elipse subyacente.
- **Eje mayor** (punto) — un punto en el eje largo (radio mayor + inclinación).
- **Eje menor** (punto) — un punto en el eje corto (radio menor).
- **Inicio** (punto) — dónde comienza el arco a lo largo de la elipse.
- **Fin** (punto) — dónde termina el arco.

## Salidas

- **Arco** (curva) — un arco elíptico abierto por cada conjunto de puntos.

## Relacionados

- **En la vista de modelado:** [Arco elíptico](draw-elliptical-arc) — dibuja el mismo arco elíptico directamente en el lienzo.
