<!-- breadcrumb -->
[Home](Home) › [Construir](nodes-construct) › Bisectriz de ángulo

‹ Anterior: [Mediatriz](node-perpendicular-bisector) | Siguiente: [Tangente](node-tangent) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-angle-bisector.png" width="60" alt="Icono del nodo Bisectriz de ángulo">&nbsp;&nbsp;&nbsp;Bisectriz de ángulo (nodo)</h1>

*Biseca un ángulo: vértice + dos brazos (puntos, o segmentos/rayos/líneas).*

<p align="center"><a href="../images/es/diagrams/node-angle-bisector-effect.png"><img src="../images/es/diagrams/node-angle-bisector-effect.png" width="620" alt="Dos cuadros. Izquierda, Línea (por defecto): un vértice con dos brazos y la bisectriz en color de acento dibujada como una línea completa que corre en ambos sentidos por el vértice; marcas de ángulo igual muestran que las dos mitades son iguales. Derecha, Solo rayo: el mismo ángulo, pero la bisectriz es un rayo anclado en el vértice que corre solo hacia adelante."></a></p>

<p align="center"><a href="../images/es/diagrams/node-angle-bisector.png"><img src="../images/es/diagrams/node-angle-bisector.png" width="334" alt="Diagrama del nodo Bisectriz de ángulo"></a></p>

Dos líneas sin vértice bisecan su cruce. El interruptor "Solo rayo" genera un rayo desde el vértice en vez de una línea completa.

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Bisectriz de ángulo


## Entradas

- **Vértice** (punto) — el punto de esquina donde se sitúa la bisectriz (se ignora en la forma de dos líneas).
- **Brazo 1** (cualquiera) — el primer brazo, como punto o como línea/rayo/segmento.
- **Brazo 2** (cualquiera) — el segundo brazo, como punto o como línea/rayo/segmento.
- **Solo rayo** (activado/desactivado) — da como salida un rayo hacia adelante desde el vértice en vez de una línea completa.

## Salidas

- **Línea** (curva) — la línea bisectriz (o rayo, con Solo rayo activado).

## Dos formas de dar los brazos

**Brazo 1** y **Brazo 2** son de tipo *cualquiera*, y el nodo tiene dos formas según lo que sean:

- **Dos puntos + un Vértice** — la bisectriz se sitúa en el Vértice, dividiendo el ángulo entre las direcciones Vértice→Brazo 1 y Vértice→Brazo 2. (Las listas de puntos se emparejan índice a índice.)
- **Dos líneas / rayos / segmentos, sin Vértice** — la bisectriz corre por el cruce de las dos líneas; la entrada Vértice se ignora. (Las líneas paralelas bisecan a la línea a mitad de camino entre ellas.)
- **Mixto** — un brazo de línea y un brazo de punto, con un Vértice — cada brazo aporta una dirección hacia afuera desde el Vértice, y la bisectriz se sitúa en el Vértice.

Activa **Solo rayo** para emitir un rayo desde el ancla en vez de una línea completa.

## Relacionado

- **En la vista de modelado:** [Bisectriz de ángulo](construct-angle-bisector) — construye la misma bisectriz de ángulo directamente en el lienzo.
