<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Descomponer segmento

‹ Anterior: [Datos](nodes-data) | Siguiente: [Descomponer línea](node-explode-line) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1>Descomponer segmento (nodo)</h1>
<!-- icon pending: ../images/icons/node-explode-segment.png — Blossom to design + upload -->

*Los dos extremos de un segmento (Inicio, Fin).*

<p align="center"><a href="../images/es/diagrams/node-explode-segment-effect.png"><img src="../images/es/diagrams/node-explode-segment-effect.png" width="460" alt="Un segmento neutro con sus dos extremos extraídos como puntos acentuados, Inicio y Fin."></a></p>

<p align="center"><a href="../images/es/diagrams/node-explode-segment.png"><img src="../images/es/diagrams/node-explode-segment.png" width="334" alt="Diagrama del nodo Descomponer segmento"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Descomponer segmento

> [!NOTE]
> **La entrada es un comodín.** Su conector es de tipo `cualquiera` (gris), no segmento/curva (verde). Cada nodo Descomponer toma geometría de tipo `cualquiera` y extrae las partes que su nombre implica — una consecuencia de que los conectores de salida de un nodo quedan fijados cuando se define. Así puedes introducir geometría mixta y obtener de vuelta solo los extremos de los segmentos. *(Si Descomponer segmento debería en cambio rechazar entradas que no sean segmentos está en revisión — [#162](https://github.com/blossommerz/locus-hub/issues/162).)*

## Entradas

- **Segmento** (cualquiera) — el segmento a descomponer.

## Salidas

- **Inicio** (punto) — el primer extremo del segmento.
- **Fin** (punto) — el otro extremo del segmento.
