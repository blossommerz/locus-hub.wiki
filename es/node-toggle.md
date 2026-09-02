<!-- breadcrumb -->
[Home](Home) › [Entrada](nodes-input) › Interruptor

‹ Anterior: [Text](node-text) | Siguiente: [Color](node-color) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-toggle.png" width="60" alt="Icono del nodo Interruptor">&nbsp;&nbsp;&nbsp;Interruptor (nodo)</h1>

*Una fuente verdadero/falso para las entradas booleanas del grafo de nodos.*

<p align="center"><a href="../images/es/diagrams/node-toggle.png"><img src="../images/es/diagrams/node-toggle.png" width="282" alt="Diagrama del nodo Interruptor"></a></p>

El **Interruptor** emite un único valor activado/desactivado. Conéctalo a cualquier entrada booleana — por ejemplo una entrada **Añadir original** ("añadir original") de un nodo de transformación — para activar o desactivar ese comportamiento sin reconstruir el grafo de nodos.

**Categoría:** Entrada · **Menú Añadir:** Entrada ▸ Interruptor

## Salidas

- **Valor** (booleano) — `verdadero` o `falso`, según el estado del interruptor.

> [!NOTE]
> Interruptor alimenta específicamente entradas booleanas. Para un número que cambia entre valores discretos, usa un [Slider](node-slider) o [Number](node-number) en su lugar.
