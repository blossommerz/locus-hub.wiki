<!-- breadcrumb -->
[Home](Home) › Listas y colecciones

‹ Anterior: [Mantener ordenado el grafo de nodos](organizing) | Siguiente: [Constantes y conversiones de unidades](constants) ›

# La ventana de Nodos

<!-- /breadcrumb -->

# Listas y colecciones

*Cómo transporta listas el grafo de nodos, y los nodos que las reúnen, cuentan e indexan.*

Los cables no solo transportan cosas individuales — transportan **listas**. Una lista puede ser un conjunto de puntos, un lote de curvas, o un grupo de teselas. Entender cómo se mueven las listas por el grafo de nodos es lo que permite que una receta pequeña genere un patrón entero.

## Una operación, una lista entera

<p align="center"><a href="../images/es/diagrams/lists-collect-trio.png"><img src="../images/es/diagrams/lists-collect-trio.png" width="100%" alt="Tres formas conectadas a las entradas Item, Item 2 e Item 3 de un nodo Recopilar; la salida List de Recopilar alimenta un nodo Elemento en índice (Índice 1, devolviendo un elemento) y un nodo Longitud de lista (devolviendo un recuento)"></a></p>

Cuando una lista fluye hacia un nodo, el nodo se aplica a **cada elemento de ella**. Rota una lista de teselas y cada tesela rota; desfasa una lista de regiones y cada región se desfasa. No repites nada a mano en un bucle — colocar la operación una vez es suficiente, porque la lista fluye a través de ella.

La señal visual es el **cable grueso**: siempre que una conexión transporta más de un elemento se dibuja gruesa, así puedes ver de un vistazo dónde se mueve una lista. Consulta [Cómo funciona el grafo de nodos](overview) para los fundamentos de conectores y cables.

*Los tres nodos de lista juntos: **Recopilar** agrupa entradas separadas en una lista, luego **Elemento en índice** extrae un elemento de vuelta y **Longitud de lista** los cuenta.*

## Nodos que entienden listas

Una lista viaja por un **cable grueso**. Muchas entradas de nodo ahora **entienden listas**: en vez de tomar un solo valor, se aplican sobre una lista, ejecutándose una vez por cada elemento de ella.

<img src="../images/icons/node-series.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Serie](node-series)** es la fuente de una lista simple de números — una serie de números en un cable. **[Matemática](node-math)** aplica su operación sobre una lista: una lista contra un valor único hace **difusión** (broadcast) — el valor único se aplica a cada elemento — mientras que dos listas se **emparejan índice a índice**, haciendo coincidir el elemento 0 con el elemento 0, el elemento 1 con el elemento 1, y así hasta la longitud de la lista más corta.

Las entradas por elemento de las transformaciones y formas también entienden listas. La cantidad de Rotar, Escalar y Desfase; la Rotación, Escala e Índice de Colocar y PlaceVariant; el Radio de **[Círculo: centro y radio](node-circle-center-radius)**; el Ancho de **[Rectángulo: dirigido](node-rectangle-directed)** — cada uno ahora acepta una **lista** con la misma facilidad que un solo número o un campo. Alimenta una lista de radios a un círculo y obtienes un círculo por radio; alimenta una lista de ángulos a una rotación y cada copia gira por su propia cantidad.

Vale la pena contrastar una **lista** con un **campo**. Un campo — muestreado de una imagen — se lee por **posición** en el espacio: mueve un objeto y recoge lo que sea que el campo tenga ahí. Una lista se lee por **orden de elemento**: el tercer elemento recibe el tercer valor, esté donde esté. Ambos permiten que una entrada impulse muchas salidas — una está guiada por posición, la otra por índice.

Las lecturas del panel nombran lo que lleva un cable: una lista de números se lee `values · N`, una lista de puntos se lee `points · N` — el recuento `N` te dice de un vistazo cuántos elementos hay en el cable.

## Recopilar

**Recopilar** reúne varias entradas en una lista. Empieza con un único conector de elemento y añade uno nuevo cada vez que llenas el último, así puedes seguir añadiendo tantas entradas como necesites. Recopilar mantiene los elementos de cada entrada separados — no los fusiona ni suelda — solo los agrupa en una lista para llevarlos aguas abajo.

## Elemento en índice

**Elemento en índice** extrae un solo elemento de vuelta de una lista. Dale la lista y un número de índice y devuelve justo ese elemento. Los índices son **base 0** — el primer elemento es 0 — coincidiendo con las insignias numeradas que se muestran en pantalla. Un índice negativo cuenta desde el final, así que −1 es el último elemento, y un índice más allá del final no devuelve nada.

## Longitud de lista

**Longitud de lista** cuenta los elementos de una lista y da como salida el número. Cuenta de la misma manera que todo lo demás — cada región, curva, punto o rayo es un elemento. Alimenta el recuento a un nodo Aleatorio para elegir entre esa cantidad de variantes, o a una matriz para que coincida un recuento automáticamente.

Como el recuento es un número vivo, sigue a la lista: añade o quita un elemento aguas arriba y todo lo impulsado por Longitud de lista se ajusta por sí solo.

> [!TIP]
> Combina Longitud de lista con un aleatorizador para dispersar un conjunto de teselas: el recuento le dice al selector cuántas opciones existen, así que añadir una tesela al conjunto es todo lo que hace falta para incluirla.

## Seleccionar y reordenar una lista

Una vez que una lista está fluyendo, una pequeña familia de nodos te permite **elegir qué elementos conservar** y **en qué orden están** — sin desempaquetar nunca la lista a mano.

Conserva algunos, descarta el resto (cada uno tiene una salida en vivo **Rechazados**, así que no se pierde nada):

- **[Conservar cada N](node-filter-by-index)** — reduce la lista con un paso fijo (cada 2º, cada 3º…).
- **[Conservar rango](node-keep-range)** — toma un bloque contiguo, de Inicio a Inicio + Cantidad.
- **[Conservar por patrón](node-keep-by-pattern)** — selecciona con una máscara de texto (`110`, `FTF`) o una lista de índices (`0,2,5`), alimentada desde un nodo **[Texto](node-text)**.
- **[Conservar por área](node-filter-by-area)** — conserva las regiones cuya área cae en un rango.

Reordena toda la lista:

- **[Invertir](node-reverse)** — voltéala de extremo a extremo.
- **[Desplazar](node-shift)** — rota el orden, con envolvente, para desfasar un patrón.
- **[Ordenar](node-sort)** — ordena por una clave medida: Área, X, Y, Radio o Ángulo.

Estos se combinan: **Ordenar** por Área, luego **Conservar rango** `Inicio 0, Cantidad 3`, y has conservado los tres elementos más grandes — sin bucle, sin indexación manual.

## Un nivel de anidamiento: una lista de grupos

A veces un elemento está formado a su vez por varias partes — una tesela construida a partir de varias regiones. Locus admite **un nivel de anidamiento** para que una lista pueda contener teselas completas de varias regiones como sus miembros, en lugar de aplanarlo todo en regiones sueltas.

Esto importa cuando tus miembros son formas compuestas. Con el anidamiento, Longitud de lista cuenta las **teselas** (no sus regiones internas), Elemento en índice te entrega una tesela entera intacta, y una dispersión mantiene juntas las regiones de cada tesela al colocarlas. Una colección plana de una sola región se comporta exactamente igual que antes.

> [!CAUTION]
> **Confirma contra la versión actual**
> El anidamiento actualmente llega a un nivel de profundidad — una lista de grupos. Es posible que árboles más profundos, y trazados sobre puntos y rayos, no estén presentes en tu versión; confirma contra lo que informe tu grafo de nodos.
