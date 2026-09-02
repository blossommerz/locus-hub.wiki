<!-- breadcrumb -->
[Inicio](Home) › [Construir](nodes-construct) › Dimensión: angular

‹ Anterior: [Dimensión: lineal](node-dimension-linear) | Siguiente: [Dimensión: radial](node-dimension-radial) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-angle.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-angle.png" width="60" alt="Icono del nodo Dimensión: angular">&nbsp;&nbsp;&nbsp;Dimensión: angular (nodo)</h1>

*Una dimensión angular a partir de tres puntos — vértice más dos brazos.*

<p align="center"><img src="../images/es/diagrams/node-dimension-angle.png" width="334" alt="Diagrama del nodo Dimensión: angular"></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Dimensión: angular

## Entradas

- **Vértice** (punto) — la esquina desde la que se abre el ángulo.
- **Brazo 1** (punto) / **Brazo 2** (punto) — un punto en cada brazo.
- **Radio** (cualquiera, editable) — el radio del arco (a qué distancia hacia fuera se dibuja el arco de la dimensión). Conecta un **punto** y el radio es su distancia desde el vértice, o da un **número** o un **campo** de valores.
- **Reflejo** (booleano) — conecta un [Interruptor](node-toggle) para medir el ángulo **reflejo** (> 180°) en vez del menor.

## Salidas

- **Dimensión** (cualquiera) — una carga útil de **dimensión**, materializada por [Realizar](node-realize). Es una **lista**, así que [Recopilar](node-collect) reúne varias.

## Relacionados

- **En la vista de modelado:** [Dimensión: angular](draw-dimension-angle) — dibuja la misma dimensión a mano.
- [Estilo de flecha](node-arrow-style) — fija las puntas de flecha del arco.
- [Dimensiones](dimensions) — medición, estilo y exportación.
