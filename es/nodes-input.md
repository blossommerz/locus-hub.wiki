<!-- breadcrumb -->
[Home](Home) › Entrada

‹ Anterior: [Overview](node-library) | Siguiente: [Slider](node-slider) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-input.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Nodos de Entrada</h1>

*La categoría Entrada de la paleta de nodos.*

<p align="center"><a href="../images/es/diagrams/nodes-input-family.png"><img src="../images/es/diagrams/nodes-input-family.png" width="100%" alt="Un grafo de nodos. A la izquierda, tres nodos fuente apilados de arriba a abajo: un Slider llamado Radius (tirador en 60) con una salida numérica, un Toggle activado (verdadero) con una salida booleana, y un Button con un control de pulsación y una salida de disparo. El cable numérico del Slider alimenta la entrada Radius de un nodo Circle: Center Radius; la salida de región del Circle alimenta el Geometry de Rotate; el cable booleano del Toggle alimenta la entrada Add OG de Rotate; la salida de Rotate alimenta un Preview y un Crossing Census; el cable de disparo del Button alimenta la entrada Calculate de Crossing Census."></a></p>

*Los nodos de Entrada son donde los valores entran en un grafo de nodos. Cada uno produce un tipo de valor — un Slider o Number da un **número**, un Toggle da un **verdadero/falso**, un Button da un **disparador** — que conectas a una entrada compatible aguas abajo. Arriba: un Slider controla el radio de un círculo, un Toggle activa el Add OG de Rotate, y un Button dispara el Calculate de Crossing Census.*

Añade estos desde **Entrada** en el menú de nodos. Cada uno enlaza a su propia página.

<img src="../images/icons/node-slider.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Slider](node-slider)** — una fuente numérica que puedes conectar a muchas entradas.

<img src="../images/icons/node-number.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Number](node-number)** — una constante numérica; haz clic en su valor para escribir uno nuevo.

<img src="../images/icons/node-text.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Text](node-text)** — una fuente de cadena de texto; haz doble clic para escribir. Alimenta entradas de cadena como el Pattern de Keep by Pattern.

<img src="../images/icons/node-toggle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Toggle](node-toggle)** — una fuente verdadero/falso; conéctala a una entrada booleana como Add OG.

<img src="../images/icons/node-color.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Color](node-color)** — una fuente de color RGBA; genera el color como vector.

<img src="../images/icons/node-random.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Random](node-random)** — un número aleatorio con semilla, el primo aleatorio de Slider.

<img src="../images/icons/node-button.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Button](node-button)** — emite un pulso al presionarlo; conéctalo a una entrada de disparo para ejecutar ese nodo.
