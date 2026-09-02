<!-- breadcrumb -->
[Home](Home) › [Datos](nodes-data) › Soldar vértices

‹ Anterior: [Dedupe](node-dedupe) | Siguiente: [Cleanup](node-cleanup) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-weld-vertices.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-weld-vertices.png" width="60" alt="Icono del nodo Soldar vértices">&nbsp;&nbsp;&nbsp;Soldar vértices (nodo)</h1>

*Fusiona vértices coincidentes dentro de un contorno y elimina las aristas de longitud cero que dejan.*

<p align="center"><a href="../images/es/diagrams/node-weld-vertices-effect.png"><img src="../images/es/diagrams/node-weld-vertices-effect.png" width="620" alt="Una esquina donde dos vértices coincidentes están separados por un pelo, unidos por una arista de longitud cero; una flecha de Soldar apunta a la derecha, hacia la misma esquina como un único vértice limpio."></a></p>

<p align="center"><a href="../images/es/diagrams/node-weld-vertices.png"><img src="../images/es/diagrams/node-weld-vertices.png" width="334" alt="Diagrama del nodo Soldar vértices"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Soldar vértices

## Entradas

- **Geometría** (cualquiera) — la geometría a limpiar.
- **Tolerancia** (número, editable — por defecto 0.02) — a qué distancia deben estar dos vértices, en milímetros, para fusionarse en uno.

## Salidas

- **Geometría** (cualquiera) — la misma geometría con los vértices coincidentes de cada contorno fusionados y las aristas de longitud cero entre ellos eliminadas.

## Para qué sirve Soldar vértices

Esta es la solución específica para un contorno que lleva **puntos duplicados apilados unos sobre otros** — el defecto que hace que [Fillet](node-fillet), [Chamfer](node-chamfer), o un booleano fallen en una esquina. Recorre cada contorno, fusiona cualquier par de vértices más cerca entre sí que **Tolerancia**, y elimina las aristas de longitud cero que deja la fusión.

Es el paso de fusión de vértices por sí solo. Para una limpieza más amplia — picos, astillas y contornos por debajo de un área mínima también — recurre a [Cleanup](node-cleanup), que incluye esto como uno de sus pasos. Usa [Vertices](node-vertices) primero si quieres *ver* los duplicados antes de soldarlos.

## Relacionados

- [Cleanup](node-cleanup) — el barrido completo de artefactos; Soldar vértices es solo su paso de fusión de vértices
- [Dedupe](node-dedupe) — elimina *formas* duplicadas enteras, no vértices duplicados
- [Fillet](node-fillet) — la operación que más a menudo necesita una soldadura primero
- [Vertices](node-vertices) — inspecciona un contorno para los duplicados a soldar
