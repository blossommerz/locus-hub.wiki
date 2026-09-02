<!-- breadcrumb -->
[Home](Home) › [Datos](nodes-data) › Ordenar

‹ Anterior: [Shift](node-shift) | Siguiente: [Dedupe](node-dedupe) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-sort.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-sort.png" width="60" alt="Icono del nodo Ordenar">&nbsp;&nbsp;&nbsp;Ordenar (nodo)</h1>

*Ordena elementos por una clave geométrica.*

<p align="center"><a href="../images/es/diagrams/node-sort.png"><img src="../images/es/diagrams/node-sort.png" width="334" alt="Diagrama del nodo Ordenar"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Ordenar

## Entradas

- **Geometría** (cualquiera) — la lista a ordenar.
- **Por** (número, editable — por defecto 0) — la clave de orden: **0** Área · **1** X · **2** Y · **3** Radio (distancia desde el origen) · **4** Ángulo (alrededor del origen).
- **Descendente** (booleano) — invierte el orden para que el mayor / el último por clave venga primero.

## Salidas

- **Geometría** (cualquiera) — los mismos elementos, reordenados por la clave.

## Para qué sirve Ordenar

Reordena una lista por una **propiedad medida** en vez de por posición: área, posición (X o Y), distancia desde el origen, o ángulo alrededor de él. Escribe el número de la clave en **Por**; activa **Descendente** para invertir la dirección.

Ordenar **por Ángulo** es la forma rápida de poner un conjunto disperso de puntos o teselas en un orden circular limpio antes de conectarlos a un [Polygon](node-polygon) o [Place](node-place) — la diferencia entre un anillo ordenado y un enredo. Ordenar **por Área** permite que un [Keep Range](node-keep-range) aguas abajo tome, por ejemplo, las tres caras más grandes.

## Relacionados

- [Reverse](node-reverse) · [Shift](node-shift) — los otros nodos de orden de listas
- [Area](node-area) — la medida detrás de la clave Área
- [Keep Range](node-keep-range) — toma las N mejores después de ordenar
- [Lists & collections](lists-collections) — cómo viaja una lista por un solo cable
