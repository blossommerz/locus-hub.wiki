<!-- breadcrumb -->
[Home](Home) › [Datos](nodes-data) › Serie

‹ Anterior: [Area](node-area) | Siguiente: [Collect](node-collect) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-series.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-series.png" width="60" alt="Icono del nodo Serie">&nbsp;&nbsp;&nbsp;Serie (nodo)</h1>

*Una lista de números escalonados uniformemente — la secuencia de índices sobre la que se mapean los patrones guiados por índice.*

<p align="center"><a href="../images/es/diagrams/node-series.png"><img src="../images/es/diagrams/node-series.png" width="334" alt="Diagrama del nodo Serie"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Serie


## Entradas

- **Cantidad** (número) — cuántos valores emitir (por defecto 100).
- **Inicio** (número) — el primer valor (por defecto 0).
- **Paso** (número) — el incremento entre valores (por defecto 1).

## Salidas

- **Valores** (número) — una **lista**: `Inicio, Inicio+Paso, Inicio+2·Paso, …`, `Cantidad` valores. Una `Cantidad` de 0 o menos da una lista vacía.

## Para qué sirve Serie

**Serie** es el nodo que genera una secuencia simple de números — una lista de índices `0, 1, 2, … N−1` (con Inicio 0, Paso 1). Conéctala a **Matemática** compatible con listas para convertir índices en ángulos, radios, cantidades, lo que necesite el patrón, y a cualquier nodo que mapee sobre una lista ([Point: Polar](node-point-polar), y las entradas de transformación).

Una lista viaja por un **cable grueso**. Eso es lo que hace posibles los patrones paramétricos guiados por índice — cambia **Cantidad** y todo el patrón se escala.

## Relacionados

- [Point: Polar](node-point-polar) — construye puntos a partir de radios/ángulos de lista
- [Math](node-math) — mapea una operación sobre una lista
- [Lists & collections](lists-collections)
- [Phyllotaxis](phyllotaxis) — la receta insignia
