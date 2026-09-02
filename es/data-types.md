<!-- breadcrumb -->
[Home](Home) › Referencia de tipos de datos

‹ Anterior: [Referencia de menús](menus) | Siguiente: [Glosario](glossary) ›

# Referencia

<!-- /breadcrumb -->

# Referencia de tipos de datos

*Los tipos de datos que fluyen entre nodos en el grafo de nodos, y qué transporta cada uno.*

Cada conexión en la ventana de Nodos transporta un **tipo** específico de dato. Los sockets están coloreados y con forma según el tipo, así que puedes ver de un vistazo qué espera un nodo y qué produce — y si dos sockets se pueden conectar entre sí.

## Los tipos

<p align="center"><a href="../images/es/diagrams/data-types-legend.png"><img src="../images/es/diagrams/data-types-legend.png" width="72%" alt="Los diez tipos de datos, cada uno con su glifo de socket y color: número (anillo abierto uva), punto (círculo relleno azul), curva (triángulo verde), región (cuadrado naranja), booleano (triángulo rectángulo rosa), color (hexágono amarillo), imagen (cuadrado con contorno cian), cadena de texto (pentágono gris pizarra), disparador (rombo hueco violeta), cualquiera (punto relleno neutro, del mismo tamaño que punto)"></a></p>

*Cada tipo tiene su propio color y forma de socket — el mismo emparejamiento en todas partes donde aparecen sockets, cables y leyendas.*

| Tipo | Se parece a | Qué transporta |
|---|---|---|
| **número** | anillo abierto uva | Un único número — un recuento, un espaciado, un radio, un ángulo |
| **punto** | círculo relleno azul | Uno o más puntos en el espacio |
| **curva** | triángulo verde | Líneas y arcos — trazados abiertos |
| **región** | cuadrado naranja | Un área rellena y encerrada |
| **booleano** | triángulo rectángulo rosa | Un valor de sí/no (verdadero o falso) |
| **color** | hexágono amarillo | Un color, usado para rellenos y trazos |
| **imagen** | cuadrado con contorno cian | Una imagen ráster, muestreada en un campo |
| **cadena de texto** | pentágono gris pizarra | Texto, como una máscara o una etiqueta |
| **disparador** | rombo hueco violeta | Un pulso de un solo disparo (ejecución) — pulsa un [Botón](node-button), o conecta uno, para ejecutar un nodo manual |
| **cualquiera** | adopta el tipo vivo | Un socket flexible que adopta lo que sea que fluya dentro |

## Sobre los sockets `any` (cualquiera)

Un socket **cualquiera** no se compromete con un único tipo. Cuando conectas algo en él, adopta el color y la forma del valor que realmente fluye a través — así que un socket cualquiera que transporta una región se muestra verde, y uno que transporta puntos se muestra azul.

Por eso los sockets de algunos nodos parecen "cambiar de color" mientras los conectas: reflejan el tipo vivo que pasa a través, no cambian lo que son. Un socket cualquiera sigue aceptando cualquier cosa, sin importar qué esté fluyendo en ese momento.

> [!TIP]
> Un **cable grueso** significa que la conexión transporta una *lista* de varios elementos en vez de uno solo — por ejemplo una matriz entera de regiones en vez de una sola. Es una señal visual rápida de que un nodo se está expandiendo en muchas piezas.

> [!NOTE]
> Los puntos, curvas y regiones son todos formas de geometría — los puntos son ubicaciones, las curvas son trazados abiertos y las regiones son áreas encerradas que puedes rellenar. Número, booleano, cadena de texto y color describen o estilizan esa geometría en vez de ser formas en sí mismos.

## Emparejar sockets al conectar

<p align="center"><a href="../images/es/diagrams/data-types-matrix.png"><img src="../images/es/diagrams/data-types-matrix.png" width="86%" alt="Una cuadrícula de compatibilidad de diez por diez: tipos de salida abajo a la izquierda, tipos de entrada a través de la parte superior. Una marca de verificación indica una conexión válida — la diagonal (mismo tipo a mismo tipo) más toda la fila y columna 'any', resaltadas como universalmente compatibles; el resto de las celdas están bloqueadas"></a></p>

Puedes conectar una salida a una entrada siempre que sus tipos sean compatibles. En la práctica eso significa:

- El mismo tipo con el mismo tipo siempre se conecta — una salida de región en una entrada de región, un número en un número.
- Un socket **cualquiera** acepta cualquier tipo, así que es el punto de conexión más flexible.
- Una salida concreta (digamos, una curva) no encaja en un socket que espera un tipo concreto diferente (digamos, un color).

Si un cable no se conecta, comprueba que las formas y colores de los dos sockets sean compatibles — la señal visual te está diciendo que los tipos no coinciden.

*Salidas (filas) contra entradas (columnas): una marca significa que se conectan. El mismo tipo siempre se conecta, y **cualquiera** — la última fila y columna — conecta todo.*

> [!TIP]
> Cuando no estés seguro de qué transporta un socket, pasa el cursor para leer su nombre y observar su color. Un socket cualquiera ya conectado te muestra el tipo vivo que fluye a través de él, lo cual suele ser la forma más rápida de entender un grafo de nodos que no construiste tú.
