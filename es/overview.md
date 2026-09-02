<!-- breadcrumb -->
[Home](Home) › Cómo funciona el grafo de nodos

‹ Anterior: [Basics of visual programming](visual-programming) | Siguiente: [Sockets & wires](sockets-and-wires) ›

# La ventana de Nodos

<!-- /breadcrumb -->

# Cómo funciona el grafo de nodos

*Entiende los nodos, conectores, cables y la evaluación en vivo en Locus Studio.*

En Locus Studio construyes un patrón conectando pequeños bloques llamados **nodos**. Cada nodo hace un trabajo — genera un número, rota una forma, reúne elementos en una lista — y los conectas para que el resultado de uno alimente al siguiente. Todo el conjunto es tu receta, y se mantiene en vivo: cambia un valor y todo lo que depende de él se actualiza.

## Nodos y conectores

Cada nodo tiene **conectores de entrada** a su izquierda y **conectores de salida** a su derecha. Los cables llevan un valor desde la salida de un nodo hasta la entrada de otro. Una entrada admite un solo cable — conectar uno nuevo reemplaza lo que hubiera antes. Cuando una entrada no tiene cable, recurre al valor que escribes directamente en ella, así que muchos nodos se pueden usar sin conectar nada.

Las conexiones no pueden formar bucles sobre sí mismas. El grafo de nodos siempre fluye hacia adelante, desde las fuentes hacia los resultados.

## Conectores y cables tipados

Los conectores están **tipados** para que solo se conecten cosas compatibles, y Locus codifica el tipo en cómo *se ven* el conector y el cable: cada tipo tiene su propio color y forma, un **cable se dibuja del color del tipo que transporta**, y el **grosor** de un cable indica cuántas cosas lleva — fino para un solo valor, grueso (una envoltura translúcida alrededor de un núcleo sólido) para una lista completa. Un conector de tipo **cualquiera** adopta el tipo *en vivo* de lo que fluya por él, así que puedes rastrear qué transporta cualquier cable con solo mirarlo.

La leyenda completa — cada color y forma de conector, y el cable fino frente al grueso — está en la página **[Sockets & wires](sockets-and-wires)**.

## Cómo entra y sale la geometría

Los nodos trabajan con valores abstractos, así que tu geometría dibujada tiene que cruzar hacia el grafo de nodos y de vuelta. Un nodo **Reference** extrae una forma de tu modelo hacia el grafo de nodos como algo con lo que los nodos pueden operar, y un paso **Realize** envía el resultado del grafo de nodos de vuelta a tu modelo como geometría terminada. Consulta [Realize and Reference](realize) para ver cómo funciona ese traspaso.
