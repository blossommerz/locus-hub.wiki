<!-- breadcrumb -->
[Home](Home) › [Combinar](nodes-combine) › Separar (Bake)

‹ Anterior: [Difference](node-difference) | Siguiente: [Split (Manual)](node-split-manual) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-split.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-split.png" width="60" alt="Icono del nodo Separar">&nbsp;&nbsp;&nbsp;Separar (Bake)</h1>

*Fragmenta regiones superpuestas en un grupo de regiones separadas, cada una editable de forma independiente.*

<p align="center"><a href="../images/es/diagrams/node-split-effect.png"><img src="../images/es/diagrams/node-split-effect.png" width="620" alt="Dos círculos superpuestos a la izquierda; una flecha de Separar apunta a la derecha, hacia el mismo par ahora tallado en tres caras teñidas — la luneta izquierda (1), la lente donde se superponen (2), y la luneta derecha (3), cada una delimitada como su propia región."></a></p>

<p align="center"><a href="../images/es/diagrams/node-split.png"><img src="../images/es/diagrams/node-split.png" width="334" alt="Diagrama del nodo Separar"></a></p>

**Categoría:** [Combinar](nodes-combine) · **Menú Añadir:** Combinar ▸ Separar (Bake)

## Entradas

- **Regiones** (región) — una o más regiones a fragmentar. Dondequiera que se superpongan, el área compartida se recorta como una cara propia.

## Salidas

- **Región** (región) — cada cara disjunta en la que se tallan las entradas, devuelta como un grupo de **regiones separadas, editables de forma independiente** que puedes estilizar, conservar o transformar pieza por pieza.

## Qué hace Separar (Bake)

Separar es el booleano que conserva *todo*. Donde Unión, Intersecar y Diferencia descartan cada uno parte de la superposición, Separar corta las entradas en cada cruce y devuelve **cada pieza sin superposición**. Dos círculos superpuestos se convierten en tres caras — las dos lunetas exteriores y la lente entre ellas.

Devuelve un grupo de **regiones independientes** — cada cara como su propio objeto en vez de un único resultado booleano en vivo — para que puedas estilizar, conservar, transformar o editar las piezas a mano de forma individual. La fragmentación se ejecuta en el núcleo booleano de Rust, así que los arcos siguen siendo arcos — sin muestreo.

Cada cara es su propia región, así que la salida es una lista sobre la que puedes actuar pieza por pieza: conéctala a un nodo de la familia "conservar" para descartar algunas caras, o a [Style](node-style) para colorearlas por separado. La misma operación está en el lienzo de dibujo como **Combinar ▸ Separar** (ver [Regions & booleans](regions-booleans)).

> [!TIP]
> Una fragmentación grande — cientos de regiones superpuestas — es costosa de resolver. Recurre a [Split (Manual)](node-split-manual) cuando quieras que se ejecute solo con un disparador, aparcando el resultado entre pulsos.

## Relacionados

- [Split (Manual)](node-split-manual) — la misma fragmentación, ejecutada solo cuando se activa un disparador
- [Union](node-union) · [Intersect](node-intersect) · [Difference](node-difference) — los booleanos que conservan una parte de la superposición
- [Regions & booleans](regions-booleans) — la visión general, y la herramienta Separar de la ventana de modelo
- [Keep by Area](node-filter-by-area) — descarta las astillas diminutas que puede dejar una fragmentación
