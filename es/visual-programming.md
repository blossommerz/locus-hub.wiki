<!-- breadcrumb -->
[Inicio](Home) › Fundamentos de la programación visual

‹ Anterior: [Ventana](menu-window) | Siguiente: [Cómo funciona el grafo de nodos](overview) ›

# La ventana de Nodos

<!-- /breadcrumb -->

# Fundamentos de la programación visual

*¿Nuevo en los grafos de nodos? Empieza aquí — qué es la programación visual, y por qué Locus la usa para el diseño de patrones.*

La mitad de Locus es un **grafo de nodos**: un espacio de trabajo donde construyes un diseño conectando cajas pequeñas con cables en vez de escribir código. Si nunca has usado uno antes, esta página es la introducción suave. Nada aquí asume que sepas programar.

## La idea en una frase

**Haces un resultado conectando pasos pequeños entre sí** — cada caja hace un trabajo, y un cable lleva el resultado de una caja a la siguiente.

Eso es todo. No hay código que escribir ni sintaxis que recordar. Colocas las piezas que quieres y trazas conexiones entre ellas, y la cadena terminada *es* tu programa.

## Nodos, cables y flujo

<p align="center"><a href="../images/es/diagrams/visual-programming-graph.png"><img src="../images/es/diagrams/visual-programming-graph.png" width="100%" alt="Un pequeño grafo de nodos leído de izquierda a derecha: un deslizador Repeat fijado en 5 alimenta las entradas Cantidad X y Cantidad Y de un nodo Matriz; un Cuadrado alimenta la entrada Geometría de la Matriz; la Matriz emite hacia una vista previa de Patrón"></a></p>

Tres palabras cubren casi todo:

- Un **nodo** es una caja que hace un trabajo — hacer un número, dibujar un círculo, rotar una forma, reunir cosas en una lista. Tiene **entradas** a su izquierda y **salidas** a su derecha.
- Un **cable** lleva un valor desde la salida de un nodo hasta la entrada de otro. Los datos fluyen de **izquierda a derecha**, desde las fuentes que preparaste hacia el resultado terminado.
- Toda la disposición es un **grafo de nodos** — tu receta. Se lee como una pequeña línea de montaje: los valores brutos entran por la izquierda, y cada nodo en el camino los transforma hasta que la geometría terminada sale por la derecha.

Como el flujo solo avanza — nada vuelve atrás sobre sí mismo — siempre puedes seguir un diseño leyéndolo desde sus fuentes hacia su resultado.

*Un diseño completo en cuatro cajas, leído de izquierda a derecha: el deslizador **Repeat** fija cuántas copias, el **Cuadrado** es el motivo, **Matriz** lo repite en una cuadrícula, y **Patrón** muestra el resultado. Cambia el deslizador y la cuadrícula se vuelve a dibujar.*

## Se actualiza en vivo

El grafo de nodos está **siempre en marcha**. No hay botón de "ejecutar" ni espera: cambia un valor en cualquier lugar y todo lo que depende de él se recalcula al instante. Arrastra un deslizador y el patrón que gobierna se vuelve a dibujar mientras lo ves.

> [!TIP]
> Si has usado una **hoja de cálculo**, ya conoces la idea central. Una celda que suma otras celdas se actualiza en el momento en que cambias una de ellas — editas las *entradas*, y los resultados siguen. Un grafo de nodos es el mismo principio, dibujado como cajas y cables en vez de una cuadrícula.

## Por qué los patrones se construyen así

El diseño de patrones es repetición con variación, y eso es exactamente en lo que un grafo de nodos es bueno. Conecta un motivo a un nodo de simetría y obtienes todo el campo repetido; pon un deslizador en la cantidad y puedes ir de cuatro copias a cuatrocientas, viéndolo actualizarse todo el tiempo. Describes la *regla*, y el grafo de nodos produce cada instancia de ella — así que explorar un diseño se convierte en cuestión de ajustar unos pocos valores en vez de volver a dibujar nada.

Por eso Locus empareja el grafo de nodos con el lado del dibujo a mano. Normalmente **dibujas un motivo por construcción** y luego **lo repites y lo varías en el grafo de nodos** — el dibujo es la forma pura, el grafo de nodos es la máquina que la multiplica. Consulta [Conceptos fundamentales](core-concepts) para ver cómo encajan las dos mitades.

## A dónde ir después

- **[Cómo funciona el grafo de nodos](overview)** — nodos, conectores, cables y evaluación en vivo con más detalle
- **[Conectores y cables](sockets-and-wires)** — cómo el color y el grosor te dicen qué lleva un cable
- **[Añadir y conectar nodos](adding-nodes)** — colocar nodos y conectarlos rápido
- **[Tu primer patrón](first-pattern)** — un recorrido corto de principio a fin
