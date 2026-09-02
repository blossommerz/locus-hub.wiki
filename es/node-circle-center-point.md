<!-- breadcrumb -->
[Home](Home) › [Primitivas](nodes-primitives) › Círculo: centro y punto

‹ Anterior: [Rayo](node-ray) | Siguiente: [Círculo: centro y radio](node-circle-center-radius) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-circle-center-point.png" width="60" alt="Icono del nodo Círculo: centro y punto">&nbsp;&nbsp;&nbsp;Círculo: centro y punto (nodo)</h1>

*Un círculo en cada centro, por un segundo punto sobre él — el radio es la distancia entre ellos.*

<p align="center"><a href="../images/es/diagrams/node-circle-center-point-effect.png"><img src="../images/es/diagrams/node-circle-center-point-effect.png" width="340" alt="Un círculo producido a partir de un Centro y un Punto sobre él; en color de acento, con un radio discontinuo."></a></p>

<p align="center"><a href="../images/es/diagrams/node-circle-center-point.png"><img src="../images/es/diagrams/node-circle-center-point.png" width="334" alt="Diagrama del nodo Círculo: centro y punto"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Círculo: centro y punto

Dale un centro y un punto que esté sobre el círculo, y dibuja el círculo que pasa por ese punto — así el radio sigue a los dos puntos a medida que se mueven, sin necesitar un número. Conecta listas de centros y puntos sobre el círculo y las empareja índice a índice, un círculo por par. Para un radio fijado por un número, un arco, o un campo de valores en su lugar, usa [Círculo: centro y radio](node-circle-center-radius).

## Entradas

- **Centro** (punto) — el centro del círculo.
- **Sobre círculo** (punto) — un punto por el que pasa el círculo; su distancia al centro es el radio.

## Salidas

- **Geometría** (región) — un círculo por cada par centro/punto.

## Relacionado

- **En la vista de modelado:** [Círculo](draw-circle) — dibuja el mismo círculo directamente en el lienzo.
