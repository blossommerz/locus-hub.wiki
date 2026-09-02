<!-- breadcrumb -->
[Home](Home) › [Datos](nodes-data) › Vértices

‹ Anterior: [Explode Rectangle / Polygon](node-explode-polygon) | Siguiente: [Control Points](node-control-points) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-vertices.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-vertices.png" width="60" alt="Icono del nodo Vértices">&nbsp;&nbsp;&nbsp;Vértices (nodo)</h1>

*Los puntos de esquina de una región o curva, como puntos.*

<p align="center"><a href="../images/es/diagrams/node-vertices-effect.png"><img src="../images/es/diagrams/node-vertices-effect.png" width="520" alt="Un pentágono con un punto marcado en cada una de sus cinco esquinas; una llamada señala que cada esquina se convierte en un punto."></a></p>

<p align="center"><a href="../images/es/diagrams/node-vertices.png"><img src="../images/es/diagrams/node-vertices.png" width="334" alt="Diagrama del nodo Vértices"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Vértices

## Entradas

- **Geometría** (cualquiera) — la región o curva cuyas esquinas quieres.

## Salidas

- **Puntos** (punto) — un punto en cada esquina del contorno (vértice), como lista.

## Para qué sirve Vértices

Vértices extrae los puntos de esquina de lo que le conectes. Es sobre todo una herramienta de **inspección**: conéctalo a un [Preview](node-preview) con **Números** activado y podrás leer una construcción — contar sus esquinas, o detectar **vértices coincidentes/duplicados** que están uno encima del otro, el tipo que hace que [Fillet](node-fillet) o un booleano se comporten mal. (Cuando los encuentres, [Weld Vertices](node-weld-vertices) es la solución.)

Coloréalo distinto de [Control Points](node-control-points) para diferenciar las esquinas de una forma de sus tiradores de curva.

## Relacionados

- [Control Points](node-control-points) — los tiradores Bézier, el compañero de las esquinas
- [Weld Vertices](node-weld-vertices) — fusiona los vértices duplicados que Vértices te ayuda a encontrar
- [Preview](node-preview) — activa Números para inspeccionar los puntos
