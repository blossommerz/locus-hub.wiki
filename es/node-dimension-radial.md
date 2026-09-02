<!-- breadcrumb -->
[Inicio](Home) › [Construir](nodes-construct) › Dimensión: radial

‹ Anterior: [Dimensión: angular](node-dimension-angle) | Siguiente: [Estilo de flecha](node-arrow-style) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-radial.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-radial.png" width="60" alt="Icono del nodo Dimensión: radial">&nbsp;&nbsp;&nbsp;Dimensión: radial (nodo)</h1>

*Una dimensión de radio (o diámetro) a partir de un punto central y un punto del borde.*

<p align="center"><img src="../images/es/diagrams/node-dimension-radial.png" width="334" alt="Diagrama del nodo Dimensión: radial"></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Dimensión: radial

## Entradas

- **Centro** (punto) — el centro del círculo.
- **Borde** (punto) — un punto sobre el círculo; el radio es `|Borde − Centro|` y la línea guía apunta hacia él. No se necesita un círculo objetivo — los dos puntos lo definen.
- **Distancia** (cualquiera, editable) — la distancia de la etiqueta desde el centro, que elige la colocación **dentro** (< radio) o **fuera**. Conecta un **punto** (distancia desde el centro), o da un **número** o **campo**; por defecto la etiqueta se coloca en el borde.
- **Diámetro** (booleano) — conecta un [Interruptor](node-toggle) para etiquetar el **diámetro** (⌀) en vez del radio.

## Salidas

- **Dimensión** (cualquiera) — una carga útil de **dimensión**, materializada por [Realizar](node-realize). Una **lista**, así que [Recopilar](node-collect) reúne varias.

## Relacionados

- **En la vista de modelado:** [Dimensión: radial](draw-dimension-radial) — dibuja la misma dimensión a mano, con la misma colocación dentro/fuera.
- [Estilo de flecha](node-arrow-style) — fija la punta de flecha de la línea guía.
- [Dimensiones](dimensions) — medición, estilo y exportación.
