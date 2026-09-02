<!-- breadcrumb -->
[Home](Home) › [Transformar](nodes-transform) › Escalar

‹ Anterior: [Rotate](node-rotate) | Siguiente: [Mirror](node-mirror) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-scale.png" width="60" alt="Icono del nodo Escalar">&nbsp;&nbsp;&nbsp;Escalar (nodo)</h1>

*Redimensiona la geometría por un factor uniforme alrededor de un centro (su propio centroide si no se conecta Centro); conecta un campo de Valor a Escala para semitonos por elemento guiados por imagen.*

<p align="center"><a href="../images/es/diagrams/node-scale-effect.png"><img src="../images/es/diagrams/node-scale-effect.png" width="500" alt="Efecto de Escalar: una forma en L ampliada desde un punto central, con rayos de proyección que van desde el centro a través de sus esquinas hasta la copia escalada."></a></p>

<p align="center"><a href="../images/es/diagrams/node-scale.png"><img src="../images/es/diagrams/node-scale.png" width="334" alt="Diagrama del nodo Escalar"></a></p>

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ Escalar


## Entradas

- **Geometría** (cualquiera) — la forma a redimensionar.
- **Centro** (punto) — el pivote alrededor del cual escalar; por defecto, el propio centroide de la geometría.
- **Escala** (cualquiera) — el factor; un número para toda la geometría, un campo de valores para dimensionar cada elemento en su sitio, o una **lista** (un factor por elemento).

## Salidas

- **Geometría** (cualquiera) — la geometría redimensionada.

## La entrada Escala — número frente a campo

- **Un número** — toda la geometría se escala por ese factor alrededor del punto **Centro**, o alrededor de su propio centroide cuando Centro no está conectado.
- **Un campo de valores** — cada elemento se escala **en su sitio** alrededor de su propio centroide según el valor del campo en ese punto (Centro se ignora). Este es el semitono canónico guiado por imagen: las formas crecen y encogen según el tono.

## Relacionados

- **En la ventana de Modelado:** [Escalar](transform-scale) — aplica el mismo escalado directamente en el lienzo.
