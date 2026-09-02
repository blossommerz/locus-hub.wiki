<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Conservar por patrón

‹ Anterior: [Conservar rango](node-keep-range) | Siguiente: [Matemática](node-math) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-keep-by-pattern.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-keep-by-pattern.png" width="60" alt="Icono del nodo Conservar por patrón">&nbsp;&nbsp;&nbsp;Conservar por patrón (nodo)</h1>

*Conserva elementos por una máscara de texto o una lista de índices; el resto va a Rechazados.*

<p align="center"><a href="../images/es/diagrams/node-keep-by-pattern.png"><img src="../images/es/diagrams/node-keep-by-pattern.png" width="334" alt="Diagrama del nodo Conservar por patrón"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Conservar por patrón

## Entradas

- **Geometría** (cualquiera) — la lista a filtrar.
- **Patrón** (cualquiera) — una **máscara de texto** (conecta un nodo [Texto](node-text)). Una máscara repetitiva **0/1 o T/F** donde 1/T = conservar (p. ej. `100` conserva cada tercer elemento), o una **lista de índices separados por comas** a conservar (p. ej. `0,2,5`; un índice negativo cuenta desde el final).

## Salidas

- **Conservados** (cualquiera) — los elementos que selecciona el patrón.
- **Rechazados** (cualquiera) — el resto, en vivo para poder estilizarlos o reutilizarlos.

## Para qué sirve Conservar por patrón

El más expresivo de la familia de conservar — especificas exactamente qué elementos conservar como **texto**. Una máscara corta **se repite** a lo largo de toda la lista: `110` conserva dos, descarta uno, conserva dos, descarta uno, y así sucesivamente. O nombra posiciones exactas con una lista de índices como `0,2,5`. Alimenta la máscara desde un nodo [Texto](node-text) conectado a **Patrón**.

Recurre a él cuando la selección no es un paso simple ([Conservar cada N](node-filter-by-index)) ni un bloque sólido ([Conservar rango](node-keep-range)) — cuando quieres un conjunto arbitrario, repetitivo o elegido a mano.

## Relacionados

- [Texto](node-text) — contiene la cadena de máscara que conectas a Patrón
- [Conservar cada N](node-filter-by-index) — un paso fijo en vez de una máscara
- [Conservar rango](node-keep-range) — un bloque contiguo en vez de una máscara
- [Listas y colecciones](lists-collections) — cómo viaja una lista por un solo cable
