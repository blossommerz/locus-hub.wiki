<!-- breadcrumb -->
[Inicio](Home) › Seleccionar objetos

‹ Anterior: [Restringir con Mayús](constrain) | Siguiente: [Herramientas de transformación](transform-tools) ›

# Modelado — Edición

<!-- /breadcrumb -->

# Seleccionar objetos

*Clic, mayús-clic y arrastre de marco para seleccionar geometría, además de comandos inteligentes que eligen puntos libres, raíces y bordes exteriores por ti.*

## Selección básica

Haz clic en cualquier punto, borde o forma para seleccionarlo. Lo que eliges se
resalta para que veas exactamente sobre qué actuará el siguiente comando.

- **Clic** — selecciona un solo objeto, sustituyendo lo que estuviera seleccionado antes.
- **Mayús-clic** — añade a (o quita de) la selección actual, así puedes
  ir construyendo un conjunto de objetos de uno en uno.
- **Arrastre de marco** — pulsa sobre espacio vacío y arrastra un cuadro para seleccionar varios
  objetos a la vez.

El marco se comporta de forma distinta según hacia dónde arrastres:

- **Arrastrar hacia la derecha** (selección de ventana, mostrada como un cuadro sólido) — selecciona solo
  los objetos que caen **completamente dentro** del cuadro.
- **Arrastrar hacia la izquierda** (selección de cruce, mostrada como un cuadro discontinuo) — selecciona cualquier
  objeto que el cuadro **toque**, aunque sea parcialmente.

<p align="center"><a href="../images/es/diagrams/node-draw-select-effect.png"><img src="../images/es/diagrams/node-draw-select-effect.png" width="100%" alt="Selección de marco: un cuadro de ventana sólido azul (arrastrado de izquierda a derecha) captura solo los objetos totalmente encerrados, frente a un cuadro de cruce discontinuo verde (arrastrado de derecha a izquierda) que captura todo lo que toca."></a></p>

> [!TIP]
> Usa un arrastre de ventana hacia la derecha cuando quieras solo lo que está completamente
> encerrado, y un arrastre de cruce hacia la izquierda cuando quieras recoger todo lo que
> roza un cuadro suelto.

### Los objetos bloqueados se omiten

Un objeto bloqueado no se puede seleccionar en el lienzo. Hacerle clic, arrastrar un marco
sobre él, y Seleccionar todo lo pasan por alto, así que un fondo bloqueado o una forma
de referencia nunca acaban arrastrados a una selección que no querías. Para recuperarlo,
desbloquéalo desde su fila en el [panel de Capas](layers-panel#locking-objects).

## Comandos de selección inteligente

Más allá de hacer clic, Locus puede calcular una selección con sentido por ti. Estos viven en
el menú Seleccionar y en la paleta de comandos.

### Seleccionar puntos libres

Selecciona todos los puntos libres de tu construcción — los puntos de control colocados
a mano que realmente puedes arrastrar. Omite deliberadamente los puntos que están fijados
por su papel: puntos gestionados por un nodo, puntos derivados (como una intersección o un
punto deslizándose sobre una curva), y puntos propiedad de otro objeto (vértices de SVG
importado, tiradores de imagen de referencia, y similares). Los puntos libres ocultos también se incluyen.

La razón habitual para ejecutarlo: agarrar todos tus puntos libres de una vez, luego escalar,
para redimensionar toda una construcción en un solo movimiento.

<p align="center"><a href="../images/es/diagrams/node-select-free-points-effect.png"><img src="../images/es/diagrams/node-select-free-points-effect.png" width="60%" alt="Un triángulo construido a partir de tres puntos libres, que Seleccionar puntos libres captura (azul); un punto derivado en su interior se queda gris y se omite, porque su posición está gobernada por otros objetos."></a></p>

### Seleccionar raíces

Empieza desde una selección, y esto retrocede a través del historial de cada objeto para encontrar
sus **raíces** — las piezas fundacionales sobre las que se construye todo lo demás. Dos tipos
cuentan como raíces: tus puntos libres colocados a mano, y cualquier objeto apoyado directamente
sobre geometría SVG importada (las piezas que apuntarías para separar una construcción de
su SVG). Los propios vértices del SVG se tratan como el suelo y nunca se
seleccionan.

Mientras Seleccionar puntos libres captura todos los puntos libres para escalar, Seleccionar raíces captura
solo las raíces alcanzables desde el subárbol con el que empezaste.

<p align="center"><a href="../images/es/diagrams/selection-roots.png"><img src="../images/es/diagrams/selection-roots.png" width="80%" alt="Una construcción que forma un cuadrado a partir de dos puntos libres A y B — un círculo grande y líneas perpendiculares producen los puntos calculados C, D y E (azul). Un círculo más pequeño c2 (dorado, la selección) se sitúa al final de esa cadena. Seleccionar raíces recorre todo el historial hacia atrás y selecciona los únicos puntos libres sobre los que se apoya, A y B (dorado); los puntos calculados se omiten."></a></p>

### Seleccionar aristas exteriores

Un operador del grafo de nodos que encuentra el **perímetro** de un campo teselado o dispuesto
en matriz — las aristas de contorno alrededor del exterior, ignorando cada arista interior
compartida. Funciona después de cualquier replicador, así que puedes previsualizar el contorno o
alimentarlo directamente a un comando de costura. Consulta [Marcar como costura](weld-seams) para ese
paso siguiente.

<p align="center"><a href="../images/es/diagrams/node-select-outer-edges-effect.png"><img src="../images/es/diagrams/node-select-outer-edges-effect.png" width="60%" alt="Un campo teselado de 2×2: solo las aristas del perímetro exterior se resaltan en verde, mientras que las aristas interiores compartidas entre teselas vecinas se dejan en gris y se ignoran."></a></p>

> [!NOTE]
> La selección se mantiene sincronizada en todas partes. Lo que elijas en el lienzo se refleja
> en el panel de Capas y en el grafo de nodos, así que siempre ves la misma selección
> en toda la app.
