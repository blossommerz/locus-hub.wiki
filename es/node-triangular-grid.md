<!-- breadcrumb -->
[Home](Home) › [Primitivas](nodes-primitives) › Cuadrícula triangular

‹ Anterior: [Grid](node-grid) | Siguiente: [Construct](nodes-construct) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-triangular-grid.png" width="60" alt="Icono del nodo Cuadrícula triangular">&nbsp;&nbsp;&nbsp;Cuadrícula triangular (nodo)</h1>

*Una retícula triangular equilátera de puntos. (Se muestra como **Tri Grid** en el lienzo.)*

<p align="center"><a href="../images/es/diagrams/node-triangular-grid-effect.png"><img src="../images/es/diagrams/node-triangular-grid-effect.png" width="500" alt="El nodo Cuadrícula triangular produce una retícula triangular equilátera: cada fila está escalonada medio paso y colocada a la altura equilátera, así que cada celda es un triángulo equilátero. Un único Espaciado fija toda la retícula. La salida Segmentos dibuja las aristas de la malla en las tres direcciones."></a></p>

<p align="center"><a href="../images/es/diagrams/node-triangular-grid.png"><img src="../images/es/diagrams/node-triangular-grid.png" width="360" alt="Diagrama del nodo Cuadrícula triangular"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Tri Grid

Como [Grid](node-grid), pero con un **único** espaciado: cada fila está escalonada medio paso y colocada a la altura equilátera, así que cada celda es un triángulo equilátero. Como Cuadrícula, tiene **dos salidas**: **Puntos**, la retícula desnuda, y **Segmentos**, las aristas de la malla en las tres direcciones.

## Entradas

- **Cantidad X** (número) — puntos por fila.
- **Cantidad Y** (número) — número de filas.
- **Espaciado** (número) — el paso único, en **mm**; tanto el paso horizontal como (a través de la altura equilátera) el espaciado entre filas derivan de él.

## Salidas

- **Puntos** (punto) — la retícula triangular desnuda.
- **Segmentos** (curva) — las aristas de la malla, en las tres direcciones.
