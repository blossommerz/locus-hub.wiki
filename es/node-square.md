<!-- breadcrumb -->
[Home](Home) › [Primitivas](nodes-primitives) › Cuadrado

‹ Anterior: [Rectangle: Directed](node-rectangle-directed) | Siguiente: [Polygon](node-polygon) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-square.png" width="60" alt="Icono del nodo Cuadrado">&nbsp;&nbsp;&nbsp;Cuadrado (nodo)</h1>

*Un cuadrado a partir de un lado — dos esquinas adyacentes.*

<p align="center"><a href="../images/es/diagrams/node-square-effect.png"><img src="../images/es/diagrams/node-square-effect.png" width="400" alt="Un cuadrado a partir de dos puntos de esquina adyacentes, en acento, con una marca de ángulo recto."></a></p>

<p align="center"><a href="../images/es/diagrams/node-square.png"><img src="../images/es/diagrams/node-square.png" width="334" alt="Diagrama del nodo Cuadrado"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Cuadrado

Dale dos esquinas adyacentes — un lado del cuadrado — y construye el cuadrado completo sobre esa arista. La longitud del lado es la distancia entre las dos esquinas, y la orientación del cuadrado sigue la arista, así que inclinar las esquinas inclina el cuadrado. Empareja las dos listas de esquinas índice a índice, un cuadrado por par.

## Entradas

- **Esquina 1** (punto) — un extremo de un lado.
- **Esquina 2** (punto) — la esquina adyacente; la distancia entre ambas es la longitud del lado.

## Salidas

- **Geometría** (región) — un cuadrado por par de esquinas.

## Relacionados

- **En la ventana de Modelado:** [Cuadrado](draw-square) — dibuja el mismo cuadrado directamente en el lienzo.
