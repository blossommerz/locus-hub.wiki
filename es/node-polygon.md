<!-- breadcrumb -->
[Inicio](Home) › [Primitivas](nodes-primitives) › Polígono

‹ Anterior: [Cuadrado](node-square) | Siguiente: [Cuadrícula](node-grid) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-polygon.png, ../images/es/diagrams/node-polygon.png -->
<h1><img src="../images/icons/node-polygon.png" width="60" alt="Icono del nodo Polígono">&nbsp;&nbsp;&nbsp;Polígono (nodo)</h1>

*Una región cerrada y rellena a través de una lista ordenada de puntos.*

<p align="center"><a href="../images/es/diagrams/node-polygon-effect.png"><img src="../images/es/diagrams/node-polygon-effect.png" width="440" alt="El nodo Polígono conecta una lista ordenada de puntos — del 1 al 5 — con segmentos rectos y cierra el último de vuelta al primero, produciendo una región rellena. El orden de los puntos es lo que determina la forma."></a></p>

<p align="center"><a href="../images/es/diagrams/node-polygon.png"><img src="../images/es/diagrams/node-polygon.png" width="334" alt="Diagrama del nodo Polígono"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Polígono

Polígono une una lista ordenada de **puntos** en una **región** cerrada y rellena — cada punto al siguiente con un segmento recto, y el último de vuelta al primero. Conecta un conjunto de puntos directamente, o [Recopila](node-collect) varios puntos primero. Menos de tres puntos no produce nada.

## Entradas

- **Puntos** (punto) — las esquinas ordenadas del polígono, tomadas como **una sola lista** en un único cable. El orden de la lista *es* el orden de las esquinas: Polígono la recorre 1 → 2 → 3 → … → última y cierra la última de vuelta a la primera, así que reordenar los puntos da nueva forma al polígono. Cualquier cosa que ya emita una lista de puntos — una [Cuadrícula](node-grid), una Descomposición, un campo de puntos — se conecta directamente. Los nodos [Punto](node-point) individuales emiten cada uno un *único* punto, así que para construir un polígono a partir de puntos separados, pásalos primero por [Recopilar](node-collect) para reunirlos en una lista ordenada, y luego conecta eso. Menos de tres puntos no produce nada.

## Salidas

- **Región** (región) — la forma cerrada y rellena.

## Relacionado

- [Región](node-region) — cierra curvas existentes en lugar de puntos.
- [Nodos de primitivas](nodes-primitives)
