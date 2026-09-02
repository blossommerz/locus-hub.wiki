<!-- breadcrumb -->
[Home](Home) › [Construir](nodes-construct) › Estilo de flecha

‹ Anterior: [Dimensión: radial](node-dimension-radial) | Siguiente: [Transformar](nodes-transform) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-arrow-style.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-arrow-style.png" width="60" alt="Icono del nodo Estilo de flecha">&nbsp;&nbsp;&nbsp;Estilo de flecha (nodo)</h1>

*Pon puntas de flecha en lo que fluya — el gemelo de cota del nodo [Estilo](node-style).*

<p align="center"><img src="../images/es/diagrams/node-arrow-style.png" width="334" alt="Diagrama del nodo Estilo de flecha"></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Estilo de flecha

## Entradas

- **Geometría** (cualquiera) — a qué ponerle puntas. Una **cota** recibe su conjunto de puntas de flecha; **cualquier curva abierta** recibe puntas **fijadas** (baked) en sus extremos. Las formas cerradas (regiones, círculos) y los puntos no tienen extremos, así que pasan directamente.
- **Punta** — el estilo de punta: **Triángulo** (rellena), **Abierta** (una V simple), o **Marca** (una barra oblicua arquitectónica). Un entero conectado anula por índice.
- **Inicio** (booleano) / **Fin** (booleano) — activa o desactiva la punta en cada extremo.
- **Longitud** (número, editable) / **Ancho** (número, editable) — el tamaño de la punta, en **milímetros**. Lo que fijas es lo que se dibuja y se exporta.

## Salidas

- **Geometría** (cualquiera) — la misma geometría, pasada con sus puntas fijadas (en una cota) o incorporadas (en una curva abierta). Es un modificador en línea — nunca altera la geometría de origen en sí.

## Cómo funciona

Como [Estilo](node-style), Estilo de flecha se sitúa **en línea** en el cable. Para una cota, estampa la punta en la cota, que el propio dibujo y exportación de la cota respetan después. Para cualquier otra curva abierta, incorpora la punta como un contorno relleno real en el extremo, orientado según la tangente del extremo — así las flechas exportadas sobreviven el viaje a Illustrator, DXF y herramientas de láser.

## Relacionado

- [Estilo](node-style) — el gemelo de trazo/relleno al que esto es paralelo.
- [Dimensión: lineal](node-dimension-linear) · [Dimensión: ángulo](node-dimension-angle) · [Dimensión: radial](node-dimension-radial) — las cotas a las que pone puntas.
- [Cotas](dimensions) — estilos de punta de flecha y exportación fiel.
