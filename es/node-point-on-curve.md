<!-- breadcrumb -->
[Inicio](Home) › [Construir](nodes-construct) › Punto en curva

‹ Anterior: [Dividir](node-divide) | Siguiente: [Punto en elipse](node-point-on-ellipse) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-on-curve.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-on-curve.png" width="60" alt="Icono del nodo Punto en curva">&nbsp;&nbsp;&nbsp;Punto en curva (nodo)</h1>

*Un punto que se desplaza a lo largo de una curva — `t` es una fracción (0–1) en un segmento, un ángulo (radianes) en un círculo o arco, una distancia a lo largo de un rayo, o una distancia con signo a lo largo de una línea infinita.*

<p align="center"><img src="../images/es/diagrams/node-point-on-curve.png" width="334" alt="Diagrama del nodo Punto en curva"></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Punto en curva

## Entradas

- **Curva** (curva) — el objeto anfitrión sobre el que se desplaza el punto: un segmento, rayo, línea infinita, círculo o arco.
- **t** (número, editable) — dónde a lo largo del anfitrión se sitúa el punto. Lo que significa `t` depende del anfitrión, y coincide exactamente con el deslizador de la vista de modelado:
  - **Segmento** — una **fracción** de 0 (inicio) a 1 (fin).
  - **Círculo** o **arco** — un **ángulo** en radianes.
  - **Rayo** — una **distancia** desde el inicio del rayo.
  - **Línea infinita** — una **distancia con signo** a lo largo de la línea desde su ancla (en cualquier dirección).

## Salidas

- **Punto** (punto) — el punto en `t` sobre la curva. Un punto por curva; conecta una lista de curvas, o controla `t` desde un [Deslizador](node-slider), para barrer muchos.

## Relacionado

- **En la vista de modelado:** [Punto sobre objeto](construct-point-on-object) — coloca el mismo punto deslizante directamente en el lienzo.
- [Convertir a nodos](convert-to-nodes) emite este nodo cuando reconstruye un deslizador; el valor de `t` sale como un **Deslizador** externo, así el punto sigue siendo ajustable.
- Para un punto que se desplaza sobre una **elipse**, consulta [Punto en elipse](node-point-on-ellipse) — una elipse no tiene una curva analítica sobre la que desplazarse, así que toma en su lugar los tres puntos de eje.
