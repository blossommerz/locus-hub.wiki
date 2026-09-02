<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Conservar por área

‹ Anterior: [Separar por tipo](node-separate-by-type) | Siguiente: [Conservar cada N](node-filter-by-index) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1>Conservar por área (nodo)</h1>
<!-- icon pending: ../images/icons/node-filter-by-area.png — Blossom to design + upload -->

*Conserva o rechaza regiones cerradas por área. Los puntos y las curvas abiertas siempre pasan a Conservados.*

<p align="center"><a href="../images/es/diagrams/node-filter-by-area-effect.png"><img src="../images/es/diagrams/node-filter-by-area-effect.png" width="500" alt="Cuatro regiones de distintos tamaños; las dos de tamaño medio se conservan en acento, las demasiado pequeña y demasiado grande aparecen en gris."></a></p>

<p align="center"><a href="../images/es/diagrams/node-filter-by-area.png"><img src="../images/es/diagrams/node-filter-by-area.png" width="334" alt="Diagrama del nodo Conservar por área"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Conservar por área


Enruta cada región cerrada a **Conservados** o **Rechazados** según su área. Fija un **Mín** para descartar astillas, un **Máx** para descartar las piezas grandes, o ambos para conservar una banda. **Área máx. 0** significa sin límite superior. Los puntos sueltos y las curvas abiertas no son áreas, así que siempre pasan a Conservados.

Mín y Máx son editables en línea sobre la cara del nodo — doble clic y escribe, sin necesidad de conectar.

## Entradas

- **Geometría** (cualquiera) — la geometría a filtrar por área de región.
- **Área mín.** (número, editable — por defecto 0) — el área más pequeña a conservar, en **mm²**.
- **Área máx.** (número, editable — por defecto 0; 0 = sin límite superior) — el área más grande a conservar, en **mm²**.

## Salidas

- **Conservados** (cualquiera) — regiones dentro del rango, más todos los puntos y curvas abiertas
- **Rechazados** (región) — regiones fuera del rango
