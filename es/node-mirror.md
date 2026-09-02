<!-- breadcrumb -->
[Inicio](Home) › [Transformar](nodes-transform) › Reflejar

‹ Anterior: [Escalar](node-scale) | Siguiente: [Desfase](node-offset) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-mirror.png" width="60" alt="Icono del nodo Reflejar">&nbsp;&nbsp;&nbsp;Reflejar (nodo)</h1>

*Refleja la geometría a través de una línea de eje desde Inicio de eje → Fin de eje; Añadir original conserva el original junto al reflejo.*

<p align="center"><a href="../images/es/diagrams/node-mirror-effect.png"><img src="../images/es/diagrams/node-mirror-effect.png" width="520" alt="Efecto de Reflejar: una forma de entrada reflejada a través del eje en su gemela invertida — el original en tinta neutra, el reflejo en acento, y el eje corriendo desde Inicio de eje hasta Fin de eje."></a></p>

<p align="center"><a href="../images/es/diagrams/node-mirror.png"><img src="../images/es/diagrams/node-mirror.png" width="334" alt="Diagrama del nodo Reflejar"></a></p>

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ Reflejar


## Entradas

- **Geometría** (cualquiera) — la forma a reflejar.
- **Segmento de eje** (cualquiera) — un segmento a través del cual reflejar; conecta este *o* los dos puntos de eje de abajo. Un segmento conectado tiene prioridad sobre los puntos.
- **Inicio de eje** (punto) — primer punto que define el eje de reflexión, usado cuando no hay un Segmento de eje conectado; por defecto el origen.
- **Fin de eje** (punto) — segundo punto que define el eje de reflexión; por defecto el eje Y.
- **Añadir original** (activado/desactivado) — también conserva el original junto al reflejo.

## Salidas

- **Geometría** (cualquiera) — la copia reflejada (más el original con Añadir original), cada una su propio grupo.

## Relacionado

- [MirrorVariant](node-mirrorvariant) — refleja un miembro distinto de una Colección por copia en lugar de una forma fija.
- [Nodos de transformación](nodes-transform)
