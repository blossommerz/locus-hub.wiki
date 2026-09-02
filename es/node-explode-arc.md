<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Descomponer arco

‹ Anterior: [Descomponer rayo](node-explode-ray) | Siguiente: [Descomponer círculo](node-explode-circle) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1>Descomponer arco (nodo)</h1>
<!-- icon pending: ../images/icons/node-explode-arc.png — Blossom to design + upload -->

*El centro, los extremos y el radio de un arco.*

<p align="center"><a href="../images/es/diagrams/node-explode-arc-effect.png"><img src="../images/es/diagrams/node-explode-arc-effect.png" width="440" alt="Un arco con su Centro, Inicio y Fin extraídos como puntos acentuados y un radio discontinuo a modo de radio de rueda."></a></p>

<p align="center"><a href="../images/es/diagrams/node-explode-arc.png"><img src="../images/es/diagrams/node-explode-arc.png" width="334" alt="Diagrama del nodo Descomponer arco"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Descomponer arco

> [!NOTE]
> El conector de entrada es de tipo `cualquiera` (comodín gris), no específico de arco — ver [Descomponer segmento](node-explode-segment) para saber por qué toda la familia Descomponer funciona así.


## Entradas

- **Arco** (cualquiera) — el arco a descomponer en sus partes.

## Salidas

- **Centro** (punto) — el punto central del arco.
- **Inicio** (punto) — el punto donde comienza el arco.
- **Fin** (punto) — el punto donde termina el arco.
- **Radio** (número) — el radio del arco, en **mm**.
