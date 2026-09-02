<!-- breadcrumb -->
[Home](Home) › [Datos](nodes-data) › Área

‹ Anterior: [Radio](node-radius) | Siguiente: [Serie](node-series) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- diagrams DONE 2026-08-20: node-area-effect.png (build_node_effects.mjs 'area') + node-area.png card (build_batch.py; spec added to diagram_specs.json). Still pending: ../images/icons/node-area.png (icon — Blossom to draw). -->
<h1><img src="../images/icons/node-area.png" width="60" alt="Icono del nodo Área">&nbsp;&nbsp;&nbsp;Área (nodo)</h1>

*El área total encerrada de las regiones de entrada — huecos restados, arcos exactos. El gemelo de área de [Longitud](node-length).*

<p align="center"><a href="../images/es/diagrams/node-area-effect.png"><img src="../images/es/diagrams/node-area-effect.png" width="440" alt="Una región con un recorte, su área encerrada leída como un valor en color de acento en milímetros cuadrados."></a></p>

<p align="center"><a href="../images/es/diagrams/node-area.png"><img src="../images/es/diagrams/node-area.png" width="334" alt="Diagrama del nodo Área"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Área


## Entradas

- **Geometría** (cualquiera) — la geometría de región a medir.

## Salidas

- **Área** (número) — el área total encerrada de las regiones de entrada, en **milímetros cuadrados (mm²)**. (La geometría de los nodos siempre está en milímetros, así que un área sale en mm².)

## Qué mide Área

**Área** suma el área encerrada de cada contorno **cerrado** de la geometría, con manejo exacto para curvas:

- **Los huecos restan.** Una región con recortes informa de su área real de material — los bucles interiores giran en sentido opuesto y se eliminan del total.
- **Los arcos son exactos.** Las regiones con bordes de arco usan el área de arco real, no una aproximación poligonal.
- **Los contornos abiertos y los puntos sueltos no aportan nada** — solo las regiones cerradas tienen área.
