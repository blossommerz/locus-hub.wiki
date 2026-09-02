<!-- breadcrumb -->
[Inicio](Home) › [Construir](nodes-construct) › Dimensión: lineal

‹ Anterior: [Marca](node-tick) | Siguiente: [Dimensión: angular](node-dimension-angle) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-linear.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-linear.png" width="60" alt="Icono del nodo Dimensión: lineal">&nbsp;&nbsp;&nbsp;Dimensión: lineal (nodo)</h1>

*Una dimensión lineal entre dos puntos — construye una anotación de medida directamente en el grafo.*

<p align="center"><img src="../images/es/diagrams/node-dimension-linear.png" width="334" alt="Diagrama del nodo Dimensión: lineal"></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Dimensión: lineal

## Entradas

- **Punto 1** (punto) / **Punto 2** (punto) — el tramo a medir.
- **Distancia** (cualquiera, editable) — a qué distancia flota la línea de cota respecto al tramo. Conecta un **punto** y la línea pasa por él (el conector de distancia, como el Ancho del [Rectángulo dirigido](node-rectangle-directed)), o da un **número** o un **campo** de valores.
- **Tipo** — un desplegable: **Alineada** (distancia a lo largo de a→b), **Horizontal** (|Δx|), o **Vertical** (|Δy|). Un entero conectado lo anula por índice (0/1/2).

## Salidas

- **Dimensión** (cualquiera) — una carga útil de **dimensión**, materializada en una dimensión real del modelo por [Realizar](node-realize). La salida es una **lista** (cada entrada indexa sus propios puntos), así que conéctala a través de [Recopilar](node-collect) para reunir varias dimensiones a la vez.

## Relacionados

- **En la vista de modelado:** [Dimensión: lineal](draw-dimension) — dibuja la misma dimensión a mano.
- [Estilo de flecha](node-arrow-style) — fija las puntas de flecha antes de realizarla.
- [Dimensiones](dimensions) — qué miden las dimensiones, cómo se estilizan y cómo se exportan.
- Una dimensión creada por nodos se comporta y se **exporta** exactamente como una dibujada a mano, en la misma capa de Anotaciones.
