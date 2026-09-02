<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Descomponer círculo

‹ Anterior: [Descomponer arco](node-explode-arc) | Siguiente: [Descomponer rectángulo / polígono](node-explode-polygon) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1>Descomponer círculo (nodo)</h1>
<!-- icon pending: ../images/icons/node-explode-circle.png — Blossom to design + upload -->

*El centro y el radio de un círculo.*

<p align="center"><a href="../images/es/diagrams/node-explode-circle-effect.png"><img src="../images/es/diagrams/node-explode-circle-effect.png" width="380" alt="Un círculo con su Centro extraído como un punto acentuado y un radio discontinuo a modo de radio de rueda."></a></p>

<p align="center"><a href="../images/es/diagrams/node-explode-circle.png"><img src="../images/es/diagrams/node-explode-circle.png" width="334" alt="Diagrama del nodo Descomponer círculo"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Descomponer círculo

> [!NOTE]
> El conector de entrada es de tipo `cualquiera` (comodín gris), no específico de círculo — ver [Descomponer segmento](node-explode-segment) para saber por qué toda la familia Descomponer funciona así.


## Entradas

- **Círculo** (cualquiera) — el círculo a descomponer.

## Salidas

- **Centro** (punto) — el punto central del círculo.
- **Radio** (número) — el radio del círculo, en **mm**.
