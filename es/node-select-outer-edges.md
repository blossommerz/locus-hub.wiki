<!-- breadcrumb -->
[Home](Home) › [Datos](nodes-data) › Seleccionar aristas exteriores

‹ Anterior: [Cleanup](node-cleanup) | Siguiente: [Mark as Seam](node-mark-as-seam) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-select-outer-edges.png" width="60" alt="Icono del nodo Seleccionar aristas exteriores">&nbsp;&nbsp;&nbsp;Seleccionar aristas exteriores (nodo)</h1>

*El perímetro de la entrada: cada arista con un solo vecino (las aristas interiores/compartidas tienen dos).*

<p align="center"><a href="../images/es/diagrams/node-select-outer-edges-effect.png"><img src="../images/es/diagrams/node-select-outer-edges-effect.png" width="420" alt="Un rectángulo dividido en cuatro celdas; las aristas del perímetro exterior están en color de acento, las aristas interiores compartidas en gris."></a></p>

<p align="center"><a href="../images/es/diagrams/node-select-outer-edges.png"><img src="../images/es/diagrams/node-select-outer-edges.png" width="334" alt="Diagrama del nodo Seleccionar aristas exteriores"></a></p>

Devuelve las aristas del contorno; conéctalo a Marcar como costura.

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Seleccionar aristas exteriores


## Entradas

- **Geometría** (cualquiera) — la entrada teselada de la que encontrar el perímetro.

## Salidas

- **Aristas** (curva) — las aristas del contorno, cada una con un solo vecino.
