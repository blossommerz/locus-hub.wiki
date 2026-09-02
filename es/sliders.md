<!-- breadcrumb -->
[Inicio](Home) › Deslizadores y entradas numéricas

‹ Anterior: [Añadir y conectar nodos](adding-nodes) | Siguiente: [Mantener ordenado el grafo de nodos](organizing) ›

# La ventana de Nodos

<!-- /breadcrumb -->

# Deslizadores y entradas numéricas

*Alimenta números al grafo de nodos con deslizadores, constantes y el atajo de rango.*

La mayoría de los patrones se gobiernan con números — cantidades, ángulos, desfases. Locus te da dos formas de proporcionarlos, además de atajos para fijar rápido el rango de un deslizador.

## El nodo Deslizador

Un **Deslizador** es un valor arrastrable con un rango configurable. Arrastra su tirador para recorrer un número, y todo lo que va después se actualiza en vivo — perfecto para ajustar a ojo una cantidad o un desfase. Su única salida puede repartirse a tantas entradas como quieras, así que un solo deslizador puede gobernar varios nodos a la vez.

Haz doble clic en el valor del deslizador para abrir un pequeño panel donde fijas el **Valor** exacto (el campo se enfoca primero — escribe un número y pulsa Enter), junto con su Mín, Máx y Paso.

## El nodo Número

Un **Número** es la fuente más simple: una constante numérica fija con una salida y sin rango ni escalonado. Haz doble clic en su campo y escribe el valor. Úsalo cuando quieras una cifra fija que no se vaya a mover, en vez de algo para arrastrar.

> [!NOTE]
> Muchas entradas de nodo aceptan un número escrito directamente en el conector, sin necesidad de un nodo aparte. Recurre a un nodo Deslizador o Número cuando quieras *reutilizar* un valor en todo el grafo de nodos o arrastrarlo en vivo.

## Una fuente se nombra a sí misma

Conecta un Deslizador, Número o Color a una entrada y se renombra según lo que gobierna — un "Deslizador" desnudo que alimenta el **Cantidad X** de una Cuadrícula se reetiqueta como **Cuadrícula Cantidad X**, así que un grafo de nodos lleno de fuentes se lee como lo que *hacen* en vez de una fila de cajas idénticas de "Deslizador". Gobierna varias entradas de un nodo y toma su nombre compartido: Cantidad X y Cantidad Y juntas se leen **Cuadrícula Cantidad**. Renómbralo tú mismo y Locus deja tu nombre en paz; desconectarlo nunca lo renombra. (Las fuentes cuya salida es geometría se dejan tal cual.)

## Atajo de rango: mínimo, valor por defecto, máximo

En vez de colocar un deslizador y abrir su configuración, escribe tres números separados por comas en la búsqueda de nodos — por ejemplo `0,0.05,1`. Locus los lee como **mínimo, valor por defecto, máximo** y crea un deslizador ya ajustado a ese rango. Es la forma más rápida de crear un deslizador listo para usar.

El número de decimales que escribas en el **valor por defecto** fija el paso:

- `0.05` tiene dos decimales, así que el paso es `0.01`
- `5` no tiene ninguno, así que el paso es `1`
- `0.050` tiene tres, así que el paso es `0.001`

Si escribes el rango al revés (mínimo mayor que máximo) Locus los intercambia, y ajusta el valor por defecto dentro del rango.

## Ajustarse al paso

Un deslizador solo cae en valores de su propia serie — empezando en el mínimo y avanzando por el tamaño del paso (mín, mín + paso, mín + 2·paso, y así sucesivamente). Ya sea que arrastres, escribas un valor, o lo fijes en el diálogo de configuración, el resultado se ajusta a un miembro real de la serie.

De esto se derivan dos cosas:

- Un deslizador con **mín 1, paso 2** produce 1, 3, 5, 7, 9 — medido desde *su* mínimo, no desde cero.
- Si el máximo en sí no está en la serie, el deslizador se detiene en el paso más grande por debajo de él. Con mín 1, paso 2, máx 10, llega hasta **9**, no hasta 10.

> [!TIP]
> Como un valor por defecto escrito con N decimales siempre coincide con un paso de ese tamaño, el atajo `mínimo,por-defecto,máximo` siempre produce un valor por defecto que ya está en la serie.
