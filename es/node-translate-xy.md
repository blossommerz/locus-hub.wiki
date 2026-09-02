<!-- breadcrumb -->
[Home](Home) › [Transformar](nodes-transform) › Trasladar XY

‹ Anterior: [Move](node-move) | Siguiente: [Rotate](node-rotate) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-translate-xy.png" width="60" alt="Icono del nodo Trasladar XY">&nbsp;&nbsp;&nbsp;Trasladar XY (nodo)</h1>

*Copia la geometría escalonada por un desplazamiento X/Y escrito (n copias), cada una un grupo distinto; el gemelo numérico de Move.*

<p align="center"><a href="../images/es/diagrams/node-translate-xy-effect.png"><img src="../images/es/diagrams/node-translate-xy-effect.png" width="520" alt="Efecto de Trasladar XY: una forma en L escalonada por un desplazamiento numérico en X y luego en Y en copias repetidas, con el desplazamiento mostrado como una cota en ángulo recto desde la esquina inferior derecha."></a></p>

<p align="center"><a href="../images/es/diagrams/node-translate-xy.png"><img src="../images/es/diagrams/node-translate-xy.png" width="334" alt="Diagrama del nodo Trasladar XY"></a></p>

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ Trasladar XY


## Entradas

- **Geometría** (cualquiera) — la(s) forma(s) a escalonar en copias.
- **X** (número) — el desplazamiento horizontal entre copias sucesivas, en **mm**.
- **Y** (número) — el desplazamiento vertical entre copias sucesivas, en **mm**.
- **Cantidad** (número) — cuántas copias hacer; la copia k cae en k × (X, Y).
- **Añadir original** (activado/desactivado) — conserva también el original en su sitio junto a las copias.

## Salidas

- **Geometría** (cualquiera) — las copias como una lista, cada una un grupo distinto.
