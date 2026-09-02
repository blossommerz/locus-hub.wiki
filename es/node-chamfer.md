<!-- breadcrumb -->
[Home](Home) › [Transformar](nodes-transform) › Chaflán

‹ Anterior: [Redondeo](node-fillet) | Siguiente: [Matriz](node-array) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-chamfer.png" width="60" alt="Icono del nodo Chaflán">&nbsp;&nbsp;&nbsp;Chaflán (nodo)</h1>

*Bisela esquinas con aristas rectas (el primo recto de Redondeo); Aristas = segmentos de bisel por esquina (1 = un bisel plano, más = un redondeo facetado).*

<p align="center"><a href="../images/es/diagrams/node-chamfer-effect.png"><img src="../images/es/diagrams/node-chamfer-effect.png" width="500" alt="Efecto de Chaflán: un rectángulo de esquinas agudas (en fantasma) con sus esquinas cortadas planas, la Distancia marcada por una línea desde una esquina perpendicular al corte."></a></p>

<p align="center"><a href="../images/es/diagrams/node-chamfer.png"><img src="../images/es/diagrams/node-chamfer.png" width="334" alt="Diagrama del nodo Chaflán"></a></p>

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ Chaflán


## Entradas

- **Geometría** (cualquiera) — la(s) forma(s) cuyas esquinas biselar.
- **Distancia** (número) — cuánto se recorta cada esquina, en **mm**.
- **Aristas** (número) — segmentos de bisel por esquina (1 = un bisel plano, más = un redondeo facetado).

## Salidas

- **Geometría** (cualquiera) — la geometría con las esquinas biseladas.
