<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Conservar rango

‹ Anterior: [Conservar cada N](node-filter-by-index) | Siguiente: [Conservar por patrón](node-keep-by-pattern) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-keep-range.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-keep-range.png" width="60" alt="Icono del nodo Conservar rango">&nbsp;&nbsp;&nbsp;Conservar rango (nodo)</h1>

*Conserva una serie contigua de elementos por posición; el resto va a Rechazados.*

<p align="center"><a href="../images/es/diagrams/node-keep-range.png"><img src="../images/es/diagrams/node-keep-range.png" width="334" alt="Diagrama del nodo Conservar rango"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Conservar rango

## Entradas

- **Geometría** (cualquiera) — la lista a recortar.
- **Inicio** (número, editable — por defecto 0) — el primer índice a conservar (base 0; **los negativos cuentan desde el final**).
- **Cantidad** (número, editable — por defecto 0) — cuántos elementos conservar desde Inicio. **0 o menos conserva hasta el final** de la lista.

## Salidas

- **Conservados** (cualquiera) — la serie contigua desde Inicio hasta Inicio + Cantidad.
- **Rechazados** (cualquiera) — todo elemento fuera de esa serie, en vivo para poder estilizarlo o reutilizarlo.

## Para qué sirve Conservar rango

Conservar rango toma un **fragmento** de una lista por posición — los elementos de Inicio a Inicio + Cantidad. Inicio puede contar desde el final (−1 es el último elemento), y una **Cantidad de 0 (o menos) significa "hasta el final"**, así `Inicio 3, Cantidad 0` conserva todo desde el elemento 3 en adelante. Ambas salidas permanecen en vivo, así que los elementos que descartas no se pierden — estilízalos de otra forma o enrútalos a otro lugar.

Es el miembro de bloque contiguo de la familia de conservar: [Conservar cada N](node-filter-by-index) reduce por un paso, [Conservar por patrón](node-keep-by-pattern) selecciona por una máscara, y Conservar rango toma un bloque sólido.

## Relacionados

- [Conservar cada N](node-filter-by-index) — conserva cada N-ésimo elemento en vez de un bloque
- [Conservar por patrón](node-keep-by-pattern) — conserva elementos por una máscara de texto o lista de índices
- [Elemento en índice](node-item-at-index) — extrae un solo elemento en vez de una serie
- [Listas y colecciones](lists-collections) — cómo viaja una lista por un solo cable
