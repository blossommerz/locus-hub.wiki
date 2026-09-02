<!-- breadcrumb -->
[Inicio](Home) › [Construir](nodes-construct) › Desfase perpendicular

‹ Anterior: [Punto más cercano](node-nearest-point) | Siguiente: [Marca](node-tick) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-perpendicular-offset.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-perpendicular-offset.png" width="60" alt="Icono del nodo Desfase perpendicular">&nbsp;&nbsp;&nbsp;Desfase perpendicular (nodo)</h1>

*Un punto empujado desde una arista en ángulo recto — desde un punto base, perpendicular a la línea a→b, por una distancia.*

<p align="center"><img src="../images/es/diagrams/node-perpendicular-offset.png" width="334" alt="Diagrama del nodo Desfase perpendicular"></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Desfase perpendicular

## Entradas

- **Desde** (punto) — el punto base desde el que arranca el desfase.
- **Inicio de arista** (punto) / **Fin de arista** (punto) — la arista **a→b** cuya perpendicular fija la *dirección* del desfase.
- **Tirador** (punto) — opcional. Cuando está conectado, la distancia de desfase es la propia distancia perpendicular de este tirador a la línea a→b — el caso del tirador de ancho arrastrable, así puedes dimensionar el desfase arrastrando un punto.
- **Distancia** (número, editable) — la distancia de desfase cuando no hay ningún Tirador conectado.
- **Longitud de arista** (booleano) — cuando está activado, la distancia sigue la longitud en vivo de a→b (así un cuadrado se mantiene cuadrado al redimensionarlo); solo el **signo** de Distancia elige entonces qué lado.

## Salidas

- **Punto** (punto) — `Desde` más la perpendicular unitaria de a→b por la distancia.

## Cómo se decide la distancia

El punto es `Desde + perpUnit(a→b) · d`. La distancia `d` es, en orden:

1. la distancia perpendicular con signo del **Tirador** a la línea a→b, si hay un Tirador conectado;
2. si no, con **Longitud de arista** activado, la longitud con signo de a→b (su signo tomado de Distancia);
3. si no, la **Distancia** literal.

## Relacionado

- **En la vista de modelado:** las esquinas lejanas de un [Rectángulo (dirigido)](draw-rect-directed) y un [Cuadrado](draw-square) son desfases perpendiculares desde la arista base — este nodo es su gemelo.
- [Convertir a nodos](convert-to-nodes) lo emite para una esquina de rectángulo dirigido o cuadrado. Distancia se queda como un valor fijo ahí, no un deslizador — el ancho de una esquina es el del rectángulo, no un grado de libertad libre.
