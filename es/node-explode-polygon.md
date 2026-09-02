<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Descomponer rectángulo / polígono

‹ Anterior: [Descomponer círculo](node-explode-circle) | Siguiente: [Vértices](node-vertices) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1>Descomponer rectángulo / polígono (nodo)</h1>
<!-- icon pending: ../images/icons/node-explode-polygon.png — Blossom to design + upload -->

*Los puntos de esquina y los segmentos de arista de una forma cerrada.*

<p align="center"><a href="../images/es/diagrams/node-explode-polygon-effect.png"><img src="../images/es/diagrams/node-explode-polygon-effect.png" width="460" alt="Un rectángulo descompuesto en sus puntos de esquina y sus segmentos de arista, ambos acentuados."></a></p>

<p align="center"><a href="../images/es/diagrams/node-explode-polygon.png"><img src="../images/es/diagrams/node-explode-polygon.png" width="334" alt="Diagrama del nodo Descomponer rectángulo / polígono"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Descomponer rectángulo / polígono


Descompone un rectángulo, cuadrado u otra forma cerrada de aristas rectas en sus partes: cada esquina como un punto, y cada arista como su propio segmento.

> [!NOTE]
> El conector de entrada es de tipo `cualquiera` (comodín gris), no específico de forma — ver [Descomponer segmento](node-explode-segment) para saber por qué toda la familia Descomponer funciona así.

## Entradas

- **Forma** (cualquiera) — la forma cerrada a descomponer.

## Salidas

- **Esquinas** (punto) — los puntos de esquina de la forma.
- **Aristas** (curva) — cada lado como su propio segmento.
