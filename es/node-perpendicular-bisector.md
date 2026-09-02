<!-- breadcrumb -->
[Inicio](Home) › [Construir](nodes-construct) › Mediatriz

‹ Anterior: [Paralela](node-parallel) | Siguiente: [Bisectriz de ángulo](node-angle-bisector) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-perpendicular-bisector.png" width="60" alt="Icono del nodo Mediatriz">&nbsp;&nbsp;&nbsp;Mediatriz (nodo)</h1>

*La línea perpendicular al segmento AB que pasa por su punto medio.*

<p align="center"><a href="../images/es/diagrams/node-perpendicular-bisector-effect.png"><img src="../images/es/diagrams/node-perpendicular-bisector-effect.png" width="440" alt="Puntos A y B unidos por el segmento AB; el nodo dibuja la línea a través del punto medio de AB a 90 grados de él, con marcas de igualdad en las dos mitades y una marca de ángulo recto en el punto medio."></a></p>

<p align="center"><a href="../images/es/diagrams/node-perpendicular-bisector.png"><img src="../images/es/diagrams/node-perpendicular-bisector.png" width="334" alt="Diagrama del nodo Mediatriz"></a></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Mediatriz

Hay dos formas de darle el segmento a bisecar, y usas **una u otra**: conecta un **Segmento** ya hecho, o dale los dos extremos como **Punto A** y **Punto B**. Si hay un segmento conectado, tiene prioridad y las dos entradas de punto se ignoran; sin nada en Segmento, el nodo recurre a A y B.

## Entradas

- **Segmento** (curva) — un segmento (o cualquier geometría que contenga segmentos rectos) cuyos extremos fijan el segmento a bisecar. Construida así, la mediatriz sigue a esos extremos mientras se mueven. Cada segmento recto conectado produce su propia mediatriz.
- **Punto A** (punto) / **Punto B** (punto) — el respaldo, usado solo cuando no hay un segmento conectado: la mediatriz cruza el punto medio de A→B en ángulo recto. Las listas de puntos se emparejan índice a índice, una línea por par.

## Salidas

- **Línea** (curva) — la línea de la mediatriz.

## Relacionado

- **En la vista de modelado:** [Mediatriz](construct-perpendicular-bisector) — construye la misma mediatriz directamente en el lienzo.
