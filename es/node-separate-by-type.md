<!-- breadcrumb -->
[Home](Home) › [Datos](nodes-data) › Separar por tipo

‹ Anterior: [Control Points](node-control-points) | Siguiente: [Filter by Area](node-filter-by-area) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1>Separar por tipo (nodo)</h1>
<!-- icon pending: ../images/icons/node-separate-by-type.png — Blossom to design + upload -->

*Divide la geometría en sus puntos sueltos, curvas abiertas y regiones cerradas.*

<p align="center"><a href="../images/es/diagrams/node-separate-by-type-effect.png"><img src="../images/es/diagrams/node-separate-by-type-effect.png" width="560" alt="Un paquete mixto (un punto, una curva abierta, una región cerrada) dividido en tres flujos de acento etiquetados Puntos, Curvas, Regiones."></a></p>

<p align="center"><a href="../images/es/diagrams/node-separate-by-type.png"><img src="../images/es/diagrams/node-separate-by-type.png" width="334" alt="Diagrama del nodo Separar por tipo"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Separar por tipo


Clasifica un paquete mixto de geometría en tres flujos limpios por tipo — para que puedas dirigir cada uno a un nodo distinto aguas abajo (rellenar solo las regiones, por ejemplo, o quitar duplicados solo de los puntos).

## Entradas

- **Geometría** (cualquiera) — la geometría mixta a dividir.

## Salidas

- **Puntos** (punto) — los puntos sueltos.
- **Curvas** (curva) — los contornos abiertos (sin cerrar)
- **Regiones** (región) — los contornos cerrados
