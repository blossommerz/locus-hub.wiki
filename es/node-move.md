<!-- breadcrumb -->
[Inicio](Home) › [Transformar](nodes-transform) › Mover

‹ Anterior: [Transformar](nodes-transform) | Siguiente: [Trasladar XY](node-translate-xy) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-move.png" width="60" alt="Icono del nodo Mover">&nbsp;&nbsp;&nbsp;Mover (nodo)</h1>

*Copia la geometría escalonada a lo largo de un vector de→hasta (n copias); el gemelo geometría-vector de Trasladar XY.*

<p align="center"><a href="../images/es/diagrams/node-move-effect.png"><img src="../images/es/diagrams/node-move-effect.png" width="520" alt="Efecto de Mover: una forma en L escalonada a lo largo de un vector De-a-Hasta en copias repetidas, el original en tinta neutra y las copias movidas en acento."></a></p>

<p align="center"><a href="../images/es/diagrams/node-move.png"><img src="../images/es/diagrams/node-move.png" width="334" alt="Diagrama del nodo Mover"></a></p>

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ Mover


## Entradas

- **Geometría** (cualquiera) — la forma a escalonar en copias.
- **Desde** (punto) — el inicio del vector de paso.
- **Hasta** (punto) — el final del vector de paso; el paso es Hasta − Desde.
- **Cantidad** (número) — cuántas copias hacer; la copia k queda desfasada por k × el paso.
- **Añadir original** (activado/desactivado) — también conserva el original junto a las copias.

## Salidas

- **Geometría** (cualquiera) — las copias como una lista, cada una su propio grupo.

## Relacionado

- **En la vista de modelado:** [Mover](transform-move) — aplica el mismo movimiento directamente en el lienzo.
