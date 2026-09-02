<!-- breadcrumb -->
[Home](Home) › Líneas, rayos y segmentos

‹ Anterior: [Escribir coordenadas](coordinate-entry) | Siguiente: [Círculos y arcos](circles-arcs) ›

# Modelado — Dibujo

<!-- /breadcrumb -->

# Líneas, rayos y segmentos

*Segmentos finitos, líneas infinitas y rayos de media línea, más las construcciones que se hacen sobre ellos — paralelas, perpendiculares, bisectrices y tangentes.*

Locus mantiene tres objetos de borde recto estrictamente separados, porque se comportan de forma distinta en el momento en que intersecas algo con ellos.

## Segmento, línea y rayo

<p align="center"><a href="../images/es/diagrams/line-kinds.png"><img src="../images/es/diagrams/line-kinds.png" width="100%" alt="Los mismos dos puntos definitorios A y B y las mismas tres paredes de cruce en cada fila. Segmento: solo la pared entre A y B registra un cruce (punto azul); las paredes más allá de cada extremo no lo hacen (✕ gris), y la extensión completa del objeto se muestra discontinua. Línea: infinita en ambos sentidos, así que las tres paredes registran, con puntas de flecha en ambos extremos. Rayo: hacia adelante desde A solamente, así que la pared detrás del inicio no registra pero las que están delante sí."></a></p>

Un **segmento** es finito — la arista entre dos puntos, y nada más allá. Una **línea** es completamente infinita, y corre para siempre en ambas direcciones. Un **rayo** es una media línea: empieza *en* un punto y se dispara infinitamente a través de un segundo.

La distinción no es cosmética. Decide dónde cuentan los cruces:

- Un **segmento** cruza otro objeto solo **entre sus dos extremos** — donde realmente está dibujado.
- Una **línea** cruza a lo largo de toda su extensión infinita.
- Un **rayo** cruza solo en la mitad **hacia adelante**, por delante de su punto de inicio, nunca por detrás.

Así que si quieres que dos aristas cortas registren un cruce más allá de sus extremos, construye una **línea** por esos puntos en lugar de un segmento. Los tres llevan puntos definitorios editables, así que puedes redirigir sus extremos más tarde y todo lo construido sobre ellos se actualiza en vivo.

## Líneas paralelas y perpendiculares

<p align="center"><a href="../images/es/diagrams/line-constructions.png"><img src="../images/es/diagrams/line-constructions.png" width="100%" alt="Cinco construcciones de línea. Paralela: una línea construida por un punto externo P, corriendo paralela a una línea base. Perpendicular: una línea trazada desde P hasta la base en ángulo recto. Mediatriz: una línea por el punto medio del segmento A–B en ángulo recto, con marcas de igual longitud en ambas mitades. Bisectriz de ángulo: una línea que divide el ángulo en el vértice V, con dos arcos de subángulo iguales. Tangentes desde un punto: las dos líneas tangentes desde P que tocan un círculo. En cada una, la geometría de entrada es oscura y la línea construida es azul."></a></p>

Dale a la herramienta de paralela una línea base (o segmento) y un punto, y dibuja la línea infinita por ese punto corriendo paralela a la base. La herramienta de perpendicular hace lo mismo en ángulo recto respecto a la base. Ambas se mantienen en vivo — mueve la base o el punto y el resultado se reorienta.

## Mediatriz

La mediatriz es la línea en ángulo recto a un segmento que pasa por su punto medio — el conjunto de puntos equidistantes de ambos extremos. Constrúyela a partir de dos puntos, o de un solo segmento.

Como el punto medio, es una construcción de **doble forma**: se puede definir tanto por dos puntos sueltos como por un segmento, y puedes redefinirla entre las dos más tarde haciendo doble clic en su fila de referencia y eligiendo el otro tipo. Construida a partir de un segmento, recuerda ese segmento y sigue sus extremos a medida que se mueven.

## Bisectriz de ángulo

La bisectriz de ángulo divide el ángulo entre dos brazos. Cada brazo puede ser un **punto** o un **objeto** (un segmento, rayo o línea), y puedes combinarlos:

- Dos brazos de punto bisecan el ángulo en un vértice elegido.
- Dos brazos de objeto bisecan el ángulo en el punto donde esos dos objetos se cruzan — el vértice se encuentra por ti.
- Uno de cada tipo biseca entre la dirección del punto y la dirección del objeto en el vértice.

Por defecto el resultado es una línea infinita. Activa **Solo rayo** y obtendrás una media línea en su lugar, que empieza en el vértice y sale a lo largo de la dirección de la bisectriz — útil cuando solo quieres la bisectriz yendo en un sentido.

## Tangente a un círculo

La herramienta de tangente dibuja una línea desde un punto externo que apenas toca un círculo (o arco). Siempre hay dos tangentes así, una a cada lado. Al dibujarla, haz clic en el punto externo y luego en el círculo, y Locus suelta un **punto de tangencia arrastrable** sobre el círculo — arrástralo para cambiar cuál de las dos tangentes obtienes, siguiendo tu cursor y ajustándose al punto de contacto exacto cuando lo sueltas. Un punto dentro del círculo no tiene tangente, así que esos se omiten.

## Cambiar una línea a un rayo

Cualquier objeto de tipo línea lleva un pequeño interruptor **LINE / RAY** en su fila del panel de Capas. Haz clic en él para cambiar ese objeto entre dibujarse como una línea infinita completa y dibujarse como una media línea desde su ancla. Este es el equivalente en el panel de la opción Solo rayo de la bisectriz de ángulo — la misma elección por objeto, expuesta como un control que puedes cambiar cuando quieras.

> [!TIP]
> Para saber dónde registran estos objetos los cruces con círculos y elipses, consulta [Círculos y arcos](circles-arcs) y [Elipses](ellipses).

## Relacionado

- **En el grafo de nodos:** [Línea](node-line) · [Segmento](node-segment) · [Rayo](node-ray) — construye las mismas líneas como nodos.
