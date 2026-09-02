<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Limpiar

‹ Anterior: [Soldar vértices](node-weld-vertices) | Siguiente: [Seleccionar aristas exteriores](node-select-outer-edges) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-cleanup.png" width="60" alt="Icono del nodo Limpiar">&nbsp;&nbsp;&nbsp;Limpiar (nodo)</h1>

*Elimina artefactos de aguja/astilla: suelda vértices coincidentes, quita picos (los pelos que deja un recorte booleano casi tangente) y descarta contornos por debajo de un área mínima.*

<p align="center"><a href="../images/es/diagrams/node-cleanup-effect.png"><img src="../images/es/diagrams/node-cleanup-effect.png" width="520" alt="Un polígono desordenado con un pico fino en forma de pelo, limpiado hasta convertirse en un pulcro polígono acentuado."></a></p>

<p align="center"><a href="../images/es/diagrams/node-cleanup.png"><img src="../images/es/diagrams/node-cleanup.png" width="334" alt="Diagrama del nodo Limpiar"></a></p>

Cada pasada se activa/desactiva.

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Limpiar


## Entradas

- **Geometría** (cualquiera) — la geometría a limpiar.
- **Tolerancia** (número) — el tamaño de soldadura/pico; qué tan cerca cuenta como coincidente.
- **Soldar puntos** (activado/desactivado) — fusiona vértices coincidentes.
- **Quitar picos** (activado/desactivado) — retrae los pelos de aguja y los picos por exceso.
- **Pico** (número) — el pico por exceso más grande a retraer.
- **Área mín.** (activado/desactivado) — descarta contornos por debajo de un área mínima.
- **Área** (número) — el área de contorno más pequeña a conservar, en **mm²**.
- **Puntas romas** (activado/desactivado) — recorta plano las cúspides afiladas genuinas.
- **Roma** (número) — cuánto se recorta hacia atrás la punta de cada cúspide.

## Salidas

- **Geometría** (cualquiera) — la geometría limpiada.

## Relacionados

- **En la vista de modelado:** [Limpiar](edit-cleanup) — ejecuta la misma limpieza desde el menú Editar.
