<!-- breadcrumb -->
[Home](Home) › Fundamentos del lienzo

‹ Anterior: [Tu primer patrón](first-pattern) | Siguiente: [Puntos](points) ›

# Modelado — Dibujar

<!-- /breadcrumb -->

# Moverse por el lienzo

*Desplázate, haz zoom, alterna la cuadrícula y los ejes, ajusta mientras dibujas, y selecciona objetos en la ventana de modelado.*

La ventana de modelado es donde dibujas y editas geometría. Muestra una superficie de dibujo en vivo con una cuadrícula de fondo y un par de ejes por el origen. Todo lo que construyes se mantiene editable, así que aprender a moverse y seleccionar con limpieza es la base de todo lo demás.

## Desplazarse y hacer zoom

Para mover la vista, arrastra con el botón central del ratón. Esto desplaza el lienzo sin alterar tu dibujo ni tu selección, así que puedes recurrir a ello en cualquier momento — incluso a mitad de colocar un punto.

La rueda del ratón hace zoom, y hace zoom **hacia el cursor**: apunta al detalle que quieres inspeccionar y gira hacia dentro, y ese punto se queda bajo tu puntero mientras la vista escala hacia arriba. Gira en la otra dirección para alejarte. Como el zoom sigue al cursor, rara vez necesitas desplazarte y hacer zoom como pasos separados — apunta y luego haz zoom. El zoom llega muy lejos — hasta 800× — así que puedes trabajar con detalle fino sin que la geometría pierda precisión.

La ventana está dividida por la mitad, con la superficie de modelado a la izquierda y el editor de nodos a la derecha. El divisor entre ambas es arrastrable: agárralo y desliza para dar más espacio a cualquiera de los dos lados. Ambos lienzos reajustan su contenido en vivo mientras arrastras, lo cual es útil cuando quieres encuadrar un diseño para una captura de pantalla.

## La cuadrícula y los ejes

El fondo muestra una cuadrícula en el espacio del mundo con líneas menores claras y líneas mayores resaltadas, más los dos ejes por el origen — el eje X es un rojo apagado, el eje Y un verde apagado. La cuadrícula es **adaptativa y consciente de la unidad**: su espaciado sigue los mismos pasos ordenados de 1 / 2 / 5 que las reglas, en tu unidad de visualización actual (mm, in, ft o m), así que una línea de cuadrícula siempre cae en un número redondo. Al acercar el zoom se subdivide en un paso más fino y al alejarlo se vuelve más grueso, y las líneas de la cuadrícula coinciden exactamente con las marcas de la regla — así que la cuadrícula también funciona como una regla real a cualquier zoom.

> [!NOTE]
> La cuadrícula y los ejes son solo guías de referencia. Nunca aparecen en las exportaciones ni afectan a tu geometría.

## Modo esquemático

<p align="center"><a href="../images/es/diagrams/schematic-mode.png"><img src="../images/es/diagrams/schematic-mode.png" width="72%" alt="El mismo rosetón mostrado dos veces. A la izquierda, en modo normal: regiones rellenas, trazos de color con distinto grosor, y un círculo guía discontinuo. A la derecha, en modo esquemático: cada forma rellena lavada a un gris claro plano, cada arista reducida a una única línea fina negra de ancho constante, sin discontinuos — el dibujo se lee como marcadores grises simples con contornos limpios."></a></p>

**El modo esquemático** (Ver ▸ Esquemático, **⌘Y**) reduce el dibujo a un esquema simplificado — las formas rellenas se convierten en marcadores grises planos con contornos finos limpios, así que lees la *estructura* por encima del estilo. Mientras está activado:

- **Rellenos marcador en gris.** Cada forma rellena se lava a un gris neutro claro y plano — su propio relleno y color quedan de lado — así que los sólidos se leen como bloques rellenos simples, no como obra estilizada.
- **Un único trazo fino constante.** Cada arista se convierte en una única línea fina del mismo ancho, ignorando el grosor guardado de cada objeto *y* el nivel de zoom — así que una punta de 0,13 mm y una de 2 mm se leen idénticas, y nada se engrosa al hacer zoom.
- **Sin discontinuos.** Los estilos discontinuos se dibujan sólidos; el modo esquemático trata sobre la forma, no su decoración.
- **Se lee según el tema.** El trazo fino es negro sobre un lienzo claro y blanco sobre uno oscuro, y las vistas previas fantasma se vuelven gris plano — así que siempre resalta.

La selección sigue recoloreando una línea, así que puedes elegir y editar con normalidad con el esquemático activado. Es una *vista* — no cambia nada de tu geometría o estilos, y desactivarlo restaura cada relleno, grosor y discontinuo exactamente como estaban.

## Ajustar mientras dibujas

<p align="center"><a href="../images/es/diagrams/node-edit-snap-points-effect.png"><img src="../images/es/diagrams/node-edit-snap-points-effect.png" width="33%" alt="Ajustar a punto: un punto naranja marca dónde caerá el nuevo punto sobre un punto existente"></a><a href="../images/es/diagrams/node-edit-snap-intersections-effect.png"><img src="../images/es/diagrams/node-edit-snap-intersections-effect.png" width="33%" alt="Ajustar a intersección: una cruz azul donde se cruzan dos objetos"></a><a href="../images/es/diagrams/node-edit-snap-objects-effect.png"><img src="../images/es/diagrams/node-edit-snap-objects-effect.png" width="33%" alt="Ajustar a objeto: un anillo verde vinculando el punto al objeto bajo él como deslizador"></a></p>

Mientras una herramienta de colocación de puntos está activa, el lienzo observa dónde cae tu cursor y previsualiza el lugar más inteligente para soltar el punto. Verás una de tres señales, en el orden que el clic prefiere:

- Un **punto naranja** significa que el punto se ajustará sobre un punto existente.
- Una **cruz azul** significa que el punto caerá exactamente en un cruce de dos objetos, y se vincula a ambos — así que se queda en la intersección mientras cualquiera de los dos objetos se mueve.
- Un **anillo verde** significa que el punto se vinculará al objeto bajo él como deslizador, libre de moverse solo a lo largo de ese objeto.

Si nada de eso aplica, obtienes un punto libre normal. La intersección siempre se prefiere sobre un deslizador, así que un cruce te da de forma fiable un punto de intersección con dos padres en vez de un punto pegado a un solo objeto.

## Seleccionar objetos

Un clic simple selecciona un objeto. Haz clic en un espacio vacío para deseleccionar. La selección es **ordenada** y admite varios objetos, lo cual importa para herramientas donde el orden en que eliges las cosas cambia el resultado (los booleanos, por ejemplo).

Para ir ampliando una selección, mantén Mayús y haz clic para añadir más, o mantén Comando (Control en Windows) para alternar un único elemento dentro o fuera. Cuando varios objetos se superponen bajo el cursor, aparece un pequeño selector que lista cada candidato — primero los puntos, luego el resto de objetos de arriba a abajo — así que puedes elegir exactamente el que quieres en vez de adivinar.

### Selección con marco

<p align="center"><a href="../images/es/diagrams/node-draw-select-effect.png"><img src="../images/es/diagrams/node-draw-select-effect.png" width="100%" alt="Selección con marco: un recuadro azul sólido de ventana que captura solo los objetos totalmente encerrados, frente a un recuadro discontinuo verde de cruce que captura todo lo que toca"></a></p>

Arrastra por un espacio vacío para trazar un recuadro elástico, y la dirección en que arrastras fija la regla:

- **De izquierda a derecha** es una selección de *ventana* (dibujada como un recuadro azul sólido) — captura solo los objetos que caen completamente dentro.
- **De derecha a izquierda** es una selección de *cruce* (dibujada como un recuadro discontinuo verde) — captura todo lo que el recuadro toca, incluso parcialmente.

Mantén Mayús mientras arrastras para añadir la captura del marco a tu selección actual en vez de reemplazarla.

> [!TIP]
> Todo lo que seleccionas se mantiene resaltado, y un objeto oculto que hayas seleccionado igual se muestra para que veas lo que elegiste. Seleccionar los mismos objetos también es el punto de partida de la mayoría de las herramientas de construcción — ver [Puntos](points) y [Líneas, rayos y segmentos](lines).

## Repetir el último comando

**Clic derecho en el lienzo vacío** para relanzar la herramienta de dibujo que usaste más recientemente — la misma repetición al estilo AutoCAD que esperarías de un clic derecho sin nada seleccionado. Solo se activa sobre espacio vacío: haz clic derecho en un objeto y obtienes el menú contextual propio de ese objeto (una cota, por ejemplo, ofrece cambiar su tipo) en su lugar.

**Return / Enter** hace lo mismo desde el teclado, y sobrevive a pulsar **Esc** antes — Locus recuerda la última herramienta con la que dibujaste incluso después de que Escape te devuelva a Seleccionar, así que Return la trae de vuelta al instante. En cualquier caso, la repetición se bloquea mientras un comando está a mitad de gesto (una selección de varios clics, una sesión de marcas, una cota parcialmente colocada), así que nunca puede dejar geometría a medio construir. Ver [Atajos de teclado](shortcuts) para la lista completa.
