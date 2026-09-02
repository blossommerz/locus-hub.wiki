<!-- breadcrumb -->
[Inicio](Home) › [Primitivas](nodes-primitives) › Punto: Polar

‹ Anterior: [Punto](node-point) | Siguiente: [Segmento](node-segment) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-polar.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-polar.png" width="60" alt="Icono del nodo Punto: Polar">&nbsp;&nbsp;&nbsp;Punto: Polar (nodo)</h1>

*Un punto a partir de un radio y un ángulo, alrededor de un centro — la manera limpia de colocar sobre un anillo o una espiral.*

<p align="center"><a href="../images/es/diagrams/node-point-polar.png"><img src="../images/es/diagrams/node-point-polar.png" width="334" alt="Diagrama del nodo Punto: Polar"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Punto: Polar


## Entradas

- **Radio** (número) — distancia desde el centro, en **mm** (por defecto 50). Compatible con listas.
- **Ángulo** (número) — en **grados**, la misma convención que el Ángulo° de Rotar (por defecto 0). Compatible con listas.
- **Centro** (punto) — el punto desde el que se mide todo (por defecto el origen).

## Salidas

- **Punto** (punto) — el punto resultante. Cuando Radio y/o Ángulo son **listas**, esto es una **lista de puntos**, emparejados índice a índice — así una lista de radios y una lista de ángulos colocan un anillo o una espiral entera de una vez.

## Cómo coloca el punto

**Punto: Polar** construye su punto hacia afuera desde el centro:

`P = Centro + (Radio·cos(Ángulo°), Radio·sin(Ángulo°))`

Como Radio y Ángulo son compatibles con listas, conecta una [Serie](node-series) (vía [Matemática](node-math)) a ellos para disponer muchos puntos a lo largo de una curva en un solo nodo — el corazón de la receta [Filotaxis](phyllotaxis).

Contrástalo con [Punto](node-point), que toma X/Y literales — recurre a Punto: Polar siempre que la colocación se describa de forma natural como "qué tan lejos, a qué ángulo".

## Relacionado

- [Serie](node-series) — la secuencia de índices para controlar Radio y Ángulo
- [Punto](node-point) — la versión X/Y
- [Rotar](node-rotate) — la misma convención de grados
- [Filotaxis](phyllotaxis) — la receta insignia
