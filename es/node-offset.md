<!-- breadcrumb -->
[Inicio](Home) › [Transformar](nodes-transform) › Desfase

‹ Anterior: [Reflejar](node-mirror) | Siguiente: [Redondeo](node-fillet) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-offset.png" width="60" alt="Icono del nodo Desfase">&nbsp;&nbsp;&nbsp;Desfase (nodo)</h1>

*Desfasa la geometría por una distancia con signo; esquina 0 Aguda/1 Redonda/2 Chaflán/3 Ninguna.*

<p align="center"><a href="../images/es/diagrams/node-offset-effect.png"><img src="../images/es/diagrams/node-offset-effect.png" width="470" alt="Efecto de Desfase: un pentágono y su contorno de desfase hacia fuera, con la Distancia entre ellos marcada en el centro de la arista inferior."></a></p>

<p align="center"><a href="../images/es/diagrams/node-offset.png"><img src="../images/es/diagrams/node-offset.png" width="334" alt="Diagrama del nodo Desfase"></a></p>

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ Desfase


## Entradas

- **Geometría** (cualquiera) — la(s) forma(s) a agrandar o encoger.
- **Distancia** (cualquiera) — la distancia de desfase con signo en **mm** (un número, un campo de valores, o una **lista** — uno por elemento).
- **Esquina** (desplegable) — cómo se rellenan las esquinas exteriores: **Aguda** (inglete), **Redonda**, **Chaflán**, o **Ninguna**. Elígela del desplegable cuando no está conectado, o conecta un entero 0–3.

## Salidas

- **Geometría** (cualquiera) — la geometría desfasada.

## La entrada Distancia — número frente a campo

- **Un número** — una distancia de desfase para toda la geometría.
- **Un campo de valores** — cada elemento se desfasa según el valor del campo en su propio centroide, así que distintos lugares del espacio reciben distintos desfases (guiado por imagen).

## Relacionado

- [Muestrear imagen](node-image-sample) · [Mapeador de curva](node-graph-mapper) — fuentes de campo de valores para la entrada **Distancia**.
- [Nodos compatibles con campos](field-nodes) — qué entradas pueden leer un campo · [El pipeline de semitono](pipeline)
