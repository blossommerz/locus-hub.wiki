<!-- breadcrumb -->
[Inicio](Home) › [Construir](nodes-construct) › Punto en elipse

‹ Anterior: [Punto en curva](node-point-on-curve) | Siguiente: [Punto más cercano](node-nearest-point) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-on-ellipse.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-on-ellipse.png" width="60" alt="Icono del nodo Punto en elipse">&nbsp;&nbsp;&nbsp;Punto en elipse (nodo)</h1>

*Un punto en una elipse en un ángulo paramétrico — dados el centro de la elipse y sus dos puntos de eje.*

<p align="center"><img src="../images/es/diagrams/node-point-on-ellipse.png" width="334" alt="Diagrama del nodo Punto en elipse"></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Punto en elipse

## Entradas

- **Centro** (punto) — el centro de la elipse.
- **Eje mayor** (punto) — el extremo del eje mayor; fija un radio y la rotación de la elipse.
- **Eje menor** (punto) — el extremo del eje menor; fija el otro radio.
- **Ángulo** (número, editable) — el ángulo paramétrico en radianes.

## Salidas

- **Punto** (punto) — el punto en ese ángulo sobre la elipse. Las listas de puntos se emparejan índice a índice.

## Por qué los tres puntos en lugar de una curva

Una elipse no se lleva como una curva analítica de la manera en que lo son un segmento o un círculo, así que un punto no puede simplemente *desplazarse* sobre ella como [Punto en curva](node-point-on-curve) lo hace con las demás. En su lugar, este nodo reconstruye la elipse a partir de su centro y sus dos puntos de eje y devuelve el punto en `Ángulo` — la misma matemática que usa la vista de modelado para un deslizador sobre una elipse.

## Relacionado

- **En la vista de modelado:** [Punto sobre objeto](construct-point-on-object) en una elipse o un arco elíptico.
- [Elipse](node-ellipse) — construye la elipse que describen estos puntos de eje.
- [Convertir a nodos](convert-to-nodes) emite esto para un deslizador sobre una elipse o un arco elíptico; `Ángulo` sale como un **Deslizador** externo.
