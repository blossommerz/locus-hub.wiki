<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Radio

‹ Anterior: [Ángulo](node-angle) | Siguiente: [Área](node-area) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-radius.png" width="60" alt="Icono del nodo Radio">&nbsp;&nbsp;&nbsp;Radio (nodo)</h1>

*El radio de un círculo o arco (exacto), o la longitud de un segmento, extraído como número.*

<p align="center"><a href="../images/es/diagrams/node-radius-effect.png"><img src="../images/es/diagrams/node-radius-effect.png" width="340" alt="Un círculo con un radio de acento y su radio mostrado como 14.0 mm."></a></p>

<p align="center"><a href="../images/es/diagrams/node-radius.png"><img src="../images/es/diagrams/node-radius.png" width="334" alt="Diagrama del nodo Radio"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Radio


## Entradas

- **Geometría** (cualquiera) — el círculo, arco, segmento o puntos a medir.

## Salidas

- **Radio** (número) — el radio (o longitud del segmento) como número, en **mm**.

## Qué lee Radio

**Radio** extrae una longitud de cualquier geometría que le conectes, con la misma regla que la entrada Radio de un Círculo:

- **Un círculo o arco** — su radio exacto.
- **Un segmento, o dos puntos** — la distancia entre los extremos.
- **Tres o más puntos** — su distancia media al centroide.
