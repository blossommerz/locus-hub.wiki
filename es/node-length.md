<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Longitud

‹ Anterior: [Distancia](node-distance) | Siguiente: [Ángulo](node-angle) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-length.png" width="60" alt="Icono del nodo Longitud">&nbsp;&nbsp;&nbsp;Longitud (nodo)</h1>

*La longitud total de las curvas de entrada: un segmento, un arco o el perímetro completo de un contorno (piezas de línea + arco sumadas).*

<p align="center"><a href="../images/es/diagrams/node-length-effect.png"><img src="../images/es/diagrams/node-length-effect.png" width="440" alt="Un contorno ondulado con su longitud total mostrada como un valor de acento, 41.2 mm."></a></p>

<p align="center"><a href="../images/es/diagrams/node-length.png"><img src="../images/es/diagrams/node-length.png" width="334" alt="Diagrama del nodo Longitud"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Longitud


## Entradas

- **Geometría** (cualquiera) — la geometría de curvas a medir.

## Salidas

- **Longitud** (número) — la longitud total de las curvas de entrada (segmentos + arcos sumados), en **mm**.

## Qué mide Longitud

**Longitud** suma la longitud de cada pieza de curva en la geometría, así que se adapta a lo que le conectes:

- **Un segmento** — la distancia recta entre sus extremos.
- **Un arco** — su longitud de arco real (radio × ángulo barrido).
- **Un contorno completo** — el perímetro sumado de todas sus piezas de línea y arco (incluida la arista de cierre en un contorno cerrado).

Los puntos sueltos no aportan nada.
