<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Conservar cada N

‹ Anterior: [Conservar por área](node-filter-by-area) | Siguiente: [Conservar rango](node-keep-range) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-filter-by-index.png" width="60" alt="Icono del nodo Conservar cada N">&nbsp;&nbsp;&nbsp;Conservar cada N (nodo)</h1>
<!-- Renamed "Filter by Index" → "Keep Every Nth" (v0.1.33x). Page slug/filename kept as node-filter-by-index to preserve inbound links; type id is still filterByIndex. Icon (Vera, 2026-08-25) reuses the filterByIndex glyph. -->

*Conserva cada elemento N-ésimo y rechaza el resto — Cada fija el paso, Desfase la fase. Ambas salidas son en vivo.*

<p align="center"><a href="../images/es/diagrams/node-filter-by-index-effect.png"><img src="../images/es/diagrams/node-filter-by-index-effect.png" width="460" alt="Una lista de ocho elementos indexados de 0 a 7. Con Cada 2 y Desfase 0, la salida Conservados contiene los elementos 0, 2, 4, 6 (mostrados en acento) y la salida Rechazados contiene los elementos 1, 3, 5, 7 (mostrados en fantasma) — las dos salidas dividen la lista por posición, y ninguna se pierde."></a></p>

<p align="center"><a href="../images/es/diagrams/node-filter-by-index-grid-effect.png"><img src="../images/es/diagrams/node-filter-by-index-grid-effect.png" width="520" alt="Dos cuadrículas de 6 por 6 lado a lado con 36 elementos, indexados de 0 a 35 en orden de lectura. Con Cada 4, la cuadrícula izquierda resalta en acento los elementos Conservados (0, 4, 8, 12, …, 32); la cuadrícula derecha resalta en neutro su complemento exacto, los elementos Rechazados. Las celdas en fantasma de cada cuadrícula muestran lo que esa salida descarta."></a></p>

<p align="center"><a href="../images/es/diagrams/node-filter-by-index.png"><img src="../images/es/diagrams/node-filter-by-index.png" width="334" alt="Diagrama del nodo Conservar cada N"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Conservar cada N


Enruta cada elemento a **Conservados** o **Rechazados** según su posición en la lista. **Cada** fija el paso — Cada 2 conserva uno de cada dos elementos, Cada 3 conserva uno de cada tres. **Desfase** desplaza la fase, así el patrón puede empezar en un elemento distinto; envuelve, así un Desfase negativo también cae dentro del rango. Como **Rechazados** también es una salida en vivo, puedes estilizar los elementos descartados de otra forma en vez de perderlos.

Cada y Desfase son editables en línea sobre la cara del nodo — doble clic y escribe, sin necesidad de conectar.

## Entradas

- **Geometría** (cualquiera) — la lista de elementos a filtrar por posición.
- **Cada** (número, editable — por defecto 2)
- **Desfase** (número, editable — por defecto 0)

## Salidas

- **Conservados** (cualquiera) — los elementos en cada posición N-ésima
- **Rechazados** (cualquiera) — los elementos intermedios
