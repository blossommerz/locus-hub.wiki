<!-- breadcrumb -->
[Home](Home) › [Construir](nodes-construct) › Tangente

‹ Anterior: [Angle Bisector](node-angle-bisector) | Siguiente: [Midpoint](node-midpoint) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-tangent.png" width="60" alt="Icono del nodo Tangente">&nbsp;&nbsp;&nbsp;Tangente (nodo)</h1>

*La línea tangente desde un punto a un círculo; el interruptor Lado elige cuál de las dos.*

<p align="center"><a href="../images/es/diagrams/node-tangent-effect.png"><img src="../images/es/diagrams/node-tangent-effect.png" width="480" alt="Un círculo y un punto Desde externo; el nodo dibuja la línea tangente que toca el círculo, con una marca de ángulo recto donde el radio la encuentra. La tangente del otro Lado se muestra como fantasma."></a></p>

<p align="center"><a href="../images/es/diagrams/node-tangent.png"><img src="../images/es/diagrams/node-tangent.png" width="334" alt="Diagrama del nodo Tangente"></a></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Tangente


## Entradas

- **Desde** (punto) — el punto externo desde el que parte la tangente.
- **Círculo** (región) — el círculo o arco que la línea toca.
- **Lado** (activado/desactivado) — elige cuál de las dos tangentes; ver más abajo.

## Salidas

- **Tangente** (curva) — la línea tangente desde el punto hasta el círculo.

## La entrada Círculo

**Círculo** lee el primer **círculo o arco** que encuentra en la geometría que conectas — un círculo completo o cualquier arco aporta su centro y radio. Un punto **Desde** que está dentro o sobre ese círculo no tiene tangente y se omite.

## El interruptor Lado

Desde cualquier punto externo hay **dos** líneas tangentes a un círculo — una tocando cada lado. El nodo dibuja solo una de ellas, y **Lado** elige cuál:

- **desactivado** (por defecto) — la tangente del lado antihorario (el punto de contacto +φ).
- **activado** — la otra (el lado −φ).

Cambia el interruptor para pasar a la otra tangente; conecta un nodo [Toggle](node-toggle) a **Lado** para controlar la elección desde otro punto del grafo, o para barrer ambas. (En la herramienta de Modelado [Tangent](construct-tangent) eliges el lado arrastrando el punto de tangencia en su lugar — este interruptor es el sustituto de eso en el nodo.)

## Relacionados

- **En la ventana de Modelado:** [Tangent](construct-tangent) — construye la misma tangente directamente en el lienzo.
