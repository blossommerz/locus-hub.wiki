<!-- breadcrumb -->
[Home](Home) › Compás y regla

‹ Anterior: [Elipses](ellipses) | Siguiente: [Rectángulos y cuadrados](rectangles) ›

# Modelado — Dibujar

<!-- /breadcrumb -->

# Construcción con compás y regla

*El movimiento de la geometría en papel: dibuja una línea o círculo completo, marca solo los cruces que te importan, y deja que el resto desaparezca.*

<p align="center"><a href="../images/es/diagrams/cs-construction.png"><img src="../images/es/diagrams/cs-construction.png" width="52%" alt="Una construcción terminada: las líneas y círculos anfitriones se han retirado, dejando solo las marcas y los arcos trazados — los cruces y curvas que se conservaron — sobre la línea base."></a></p>

Las construcciones clásicas de compás y regla se llenan de líneas rápido — cada paso deja una línea o círculo entero en la página cuando lo único que necesitabas era un cruce. Las herramientas de regla y compás de Locus conservan los **cruces** y ordenan a los **anfitriones**.

La idea: dibuja una línea o círculo de construcción, haz clic en las intersecciones que valga la pena conservar para soltar **marcas** en ellas, luego termina — el anfitrión completo se retira a un grupo auxiliar oculto, dejando solo tus marcas.

## Las tres herramientas

Las tres viven en el **[menú Dibujar](menu-draw)** (y en la paleta de comandos):

- **Regla** — una **línea** de construcción por dos puntos.
- **Compás** — un **círculo** de construcción desde un centro y un punto sobre él.
- **Compás: Radio** — un círculo de construcción desde un centro y una **fuente de tamaño** (un círculo, arco o segmento existente fija el radio). Selecciona el círculo terminado y la barra de estado nombra su fuente, con ese objeto resaltado tenuemente — ver [Compás: radio](draw-compass-radius).

## El flujo

<p align="center"><a href="../images/es/diagrams/straightedge-steps.png"><img src="../images/es/diagrams/straightedge-steps.png" width="100%" alt="El flujo de tres pasos sobre un círculo de construcción que cruza una línea: 1) dibuja el anfitrión (círculo de construcción discontinuo); 2) marca los cruces y arrastra los arcos — los puntos de cruce, las marcas y un arco trazado aparecen todos sobre el anfitrión en vivo; 3) termina — el anfitrión se retira, dejando solo las marcas y el arco trazado."></a></p>

1. **Dibuja el anfitrión.** Elige una herramienta y coloca sus puntos — el anfitrión se previsualiza discontinuo, con el mismo aspecto que una forma a mitad de dibujo.
2. **Marca los cruces.** Haz clic donde el anfitrión cruza otra geometría. Cada clic suelta una pequeña marca centrada en ese cruce.
3. **Termina** con **Esc** o **Intro.** El anfitrión — su línea/círculo, sus puntos que lo definen, y cada cruce que marcaste — se retira a un grupo auxiliar oculto permanente ("Líneas ocultas" / "Círculos ocultos"). Solo las marcas permanecen visibles. Los puntos que ya estaban en tu dibujo antes de empezar se dejan donde están — solo se guarda el andamiaje que la propia construcción creó.

## Trazar arcos y segmentos

<p align="center">
<a href="../images/es/diagrams/cs-construct-compass.png"><img src="../images/es/diagrams/cs-construct-compass.png" width="41%" alt="Marcar y trazar sobre un círculo de compás en vivo (anfitrión punteado): las marcas negras se sitúan en los puntos de cruce — una en una intersección (anillo negro hueco), una en un punto ajustado (anillo verde de ajuste) — y un arco trazado negro recorre el círculo inferior. Se muestran los puntos de construcción; el arco trazado del otro círculo se sitúa en el fondo."></a>
&nbsp;&nbsp;&nbsp;
<a href="../images/es/diagrams/cs-construct-straightedge.png"><img src="../images/es/diagrams/cs-construct-straightedge.png" width="24%" alt="Marcar y trazar sobre una línea de regla en vivo (punteada, infinita): con las marcas del compás ya en su lugar, un segmento trazado negro se extiende a lo largo de la línea y unas marcas negras la cruzan, una en la intersección con un arco de compás. Se muestran los puntos de construcción."></a>
</p>

Marcar señala un cruce; **trazar** dibuja el arco o segmento real que estás construyendo. En modo marca un **clic** suelta una marca — pero un **arrastre** traza un objeto real anclado al anfitrión: un **arco trazado** a lo largo de un círculo de compás, un **segmento trazado** a lo largo de una línea de regla. Es la mitad productiva del movimiento clásico de compás y regla.

En papel, una vez que la punta del compás está plantada no te detienes a cambiar de herramienta — sueltas las marcas que quieres y trazas los arcos completos que quieres en el mismo pase, todo desde ese único ajuste del compás. Locus los mantiene unificados exactamente por esa razón: marcar y trazar no son modos separados ni pasos separados, solo un **clic** frente a un **arrastre** sobre el mismo anfitrión en vivo.

1. **Arrastra a lo largo del anfitrión** en vez de hacer clic. La vista previa cabalga sobre el anfitrión — un arco curvándose a lo largo del círculo de compás, un segmento tendido sobre la regla — con un punto en cada extremo marcando dónde se anclará.
2. **Los extremos se ajustan a lo que ya está ahí.** Cada extremo prefiere, en orden: un punto ya sobre el anfitrión, luego un cruce del anfitrión con otra geometría, luego un punto nuevo que se desliza a lo largo de él — y ambos extremos reciben el mismo trato. El **primer** extremo (donde presionas) se ajusta exactamente igual que el segundo (donde sueltas), así que un trazo que empieza justo sobre un punto o cruce existente lo refleja desde el primer píxel, no solo una vez terminado.
3. **El compás conserva su radio.** Un arco trazado toma el propio centro del círculo anfitrión, así que su radio *es* el radio del compás — nada que fijar, nada que mantener sincronizado. Gira como arrastres, no siempre por el camino corto.

Un extremo que **creas** arrastrando es un deslizador sobre el anfitrión — un punto real y editable, no andamiaje desechable. Se oculta en su lugar cuando trazas, ordenándose junto con el resto de la construcción, pero puedes revelarlo desde el panel de Capas y arrastrarlo a lo largo de su anfitrión para reubicar el trazo después. Un extremo que **reutilizas** — un punto o cruce existente — permanece visible. Un objeto trazado es geometría ordinaria: se estiliza, se organiza en capas (leyéndose como **arco trazado** / **recta trazada**) y exporta como cualquier arco o segmento, se puede marcar él mismo, y seleccionarlo ilumina todo su sistema anfitrión igual que hace una marca.

Un clic y un arrastre se distinguen al soltar, así que un pequeño temblor todavía cuenta como clic — y un clic simple sigue marcando sin más.

## Las marcas son geometría real

Una marca no es una anotación especial — es un **segmento** (regla) o **arco** (compás) ordinario corto cuyos extremos cabalgan sobre el anfitrión. Así que una marca **se estiliza, se organiza en capas, exporta y se elimina** como cualquier otro segmento o arco, y se mantiene viva sobre su anfitrión: mueve aquello a partir de lo cual se construyó el anfitrión y la marca lo sigue.

En el panel de Capas una marca se lee como **marca (segmento)** o **marca (arco)** para que puedas distinguirla de la geometría ordinaria.

## Seleccionar una construcción

<p align="center">
<a href="../images/es/diagrams/cs-select-compass.png"><img src="../images/es/diagrams/cs-select-compass.png" width="41%" alt="Una construcción de compás seleccionada: el círculo anfitrión retirado se revela en azul, sus marcas en negro, y el arco trazado seleccionado en rojo."></a>
&nbsp;&nbsp;&nbsp;
<a href="../images/es/diagrams/cs-select-ruler.png"><img src="../images/es/diagrams/cs-select-ruler.png" width="24%" alt="Una construcción de regla seleccionada: la línea anfitriona se revela en azul y corre de borde a borde, con el segmento trazado seleccionado en rojo y una marca en negro."></a>
</p>

Haz clic en cualquier pieza de una construcción — una marca, un arco trazado, incluso el anfitrión retirado — y Locus ilumina todo el sistema al que pertenece. El círculo anfitrión (o línea) se revela y se dibuja en **azul**, junto con las marcas y trazos construidos sobre él, mientras que la pieza exacta que hiciste clic se dibuja en **rojo** encima. Responde dos preguntas de un vistazo: qué se mueve todo junto como una construcción, y qué marca tienes agarrada exactamente.

Esto sigue funcionando cuando los extremos de un objeto trazado no son andamiaje propio — un trazo que **reutilizó** un punto existente, o que cayó en un cruce que también es el anclaje de otra marca o trazo, ilumina la misma cadena completa de cualquier forma. No pierdes la vista del sistema solo porque dos construcciones compartan un punto.

## Añadir a un sistema de compás o regla

Mientras una construcción está seleccionada, invoca su herramienta de nuevo — **Compás** para un sistema de círculo, **Regla** para un sistema de línea — y Locus reabre ese sistema en vez de empezar uno nuevo: el anfitrión retirado reaparece y vuelves al modo de marcar-y-trazar, libre de añadir más marcas y arcos trazados a él. Termina de nuevo para volver a guardarlo.

## Ajustar a un anfitrión oculto

Incluso después de que el anfitrión se oculta, sigue siendo un **objetivo de ajuste vivo** — todavía puedes ajustar nuevos puntos sobre él y sobre sus cruces. Eso es lo que te permite seguir construyendo a partir de una construcción que has guardado. (Los objetos ocultos ordinarios no se ajustan; solo estos anfitriones de construcción lo hacen, de la misma forma que las guías permanecen ajustables.)

## Ajustar marcas después

- **Redimensionar:** selecciona una o más marcas y pulsa **Arriba / Abajo** para agrandarlas o encogerlas. **Mayús** mueve diez veces más lejos, **Option** una décima parte. Es un solo paso de deshacer.
- **Añadir más marcas:** con cualquier parte de un sistema de marcas seleccionada, invoca la herramienta correspondiente de nuevo (Regla para un sistema de línea, Compás para un círculo) — Locus revela el anfitrión retirado y te devuelve al modo de marcar en vez de empezar desde cero.
- **Seleccionar una marca aísla su sistema:** haz clic en una marca y todo lo relacionado — su anclaje, sus marcas hermanas, el anfitrión y los puntos del anfitrión — se atenúa para que veas solo esa construcción, con la marca seleccionada dibujada opaca encima.

La longitud de marca predeterminada se fija en [Preferencias](preferences) — longitudes separadas para las marcas de compás y de regla.

> [!CAUTION]
> **Confirmar contra la build**
> Esta es una función joven. Los nombres de herramientas, el menú bajo el que están, y las teclas de ajuste de marcas son actuales al momento de escribir — confirma contra tu versión si algo no coincide.

## Relacionado

- [Círculos y arcos](circles-arcs) · [Líneas, rayos y segmentos](lines)
- [Preferencias](preferences) — longitud de marca
