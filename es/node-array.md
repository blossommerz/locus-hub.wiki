<!-- breadcrumb -->
[Home](Home) › [Transformar](nodes-transform) › Matriz

‹ Anterior: [Chaflán](node-chamfer) | Siguiente: [Matriz: dirigida](node-array-directed) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-array.png" width="60" alt="Icono del nodo Matriz">&nbsp;&nbsp;&nbsp;Matriz (nodo)</h1>

*Copia la geometría en una cuadrícula countX × countY con Espaciado X / Y.*

<p align="center"><a href="../images/es/diagrams/node-array-effect.png"><img src="../images/es/diagrams/node-array-effect.png" width="560" alt="Efecto de Matriz: una forma en L repetida en una cuadrícula de 3 por 2, con las dimensiones de Espaciado X y Espaciado Y emanando de la esquina inferior izquierda del original."></a></p>

<p align="center"><a href="../images/es/diagrams/node-array.png"><img src="../images/es/diagrams/node-array.png" width="334" alt="Diagrama del nodo Matriz"></a></p>

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ Matriz


## Entradas

- **Geometría** (cualquiera) — la forma a teselar por la cuadrícula.
- **Cantidad X** (número) — número de columnas.
- **Cantidad Y** (número) — número de filas.
- **Espaciado X** (número) — distancia horizontal entre celdas, en **mm**.
- **Espaciado Y** (número) — distancia vertical entre celdas, en **mm**.
- **Centrar** (activado/desactivado) — desactivado (por defecto) hace crecer la cuadrícula en una dirección desde el ancla; activado la centra en el ancla.
- **Soldar** (activado/desactivado) — fusiona las copias que se tocan en regiones combinadas.
- **Tolerancia de soldadura** (número) — la tolerancia de distancia para soldar.

## Salidas

- **Geometría** (cualquiera) — la cuadrícula de copias como una lista, cada celda su propio grupo.
