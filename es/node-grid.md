<!-- breadcrumb -->
[Inicio](Home) › [Primitivas](nodes-primitives) › Cuadrícula

‹ Anterior: [Polígono](node-polygon) | Siguiente: [Cuadrícula triangular](node-triangular-grid) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-grid.png" width="60" alt="Icono del nodo Cuadrícula">&nbsp;&nbsp;&nbsp;Cuadrícula (nodo)</h1>

*Una retícula rectangular paramétrica de puntos.*

<p align="center"><a href="../images/es/diagrams/node-grid-effect.png"><img src="../images/es/diagrams/node-grid-effect.png" width="500" alt="El nodo Cuadrícula rectangular produce una retícula de puntos de Cantidad X por Cantidad Y, espaciados por Espaciado X horizontalmente y Espaciado Y verticalmente. La salida Segmentos dibuja las líneas de fila y columna que atraviesan la retícula."></a></p>

<p align="center"><a href="../images/es/diagrams/node-grid.png"><img src="../images/es/diagrams/node-grid.png" width="360" alt="Diagrama del nodo Cuadrícula"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Cuadrícula

Cuatro números — dos cantidades y dos espaciados — definen una retícula rectangular. Cada uno es un conector de **entrada**: muestra un valor editable cuando no hay nada conectado, o puede ser controlado por un [Deslizador](node-slider) para que la cuadrícula cambie de tamaño en vivo. Tiene **dos salidas**: **Puntos**, la retícula desnuda (introdúcela en un [Círculo: centro y radio](node-circle-center-radius) como centros, en las esquinas de un rectángulo, o directo a Realizar), y **Segmentos**, la misma retícula dibujada con sus líneas de fila y columna.

## Entradas

- **Cantidad X** (número) — cuántas columnas.
- **Cantidad Y** (número) — cuántas filas.
- **Espaciado X** (número) — separación horizontal entre puntos, en **mm**.
- **Espaciado Y** (número) — separación vertical entre puntos, en **mm**.

## Salidas

- **Puntos** (punto) — la retícula desnuda de puntos.
- **Segmentos** (curva) — las líneas de fila y columna que atraviesan la retícula.
