<!-- breadcrumb -->
[Inicio](Home) › Puntos

‹ Anterior: [Fundamentos del lienzo](canvas) | Siguiente: [Escribir coordenadas](coordinate-entry) ›

# Modelado — Dibujo

<!-- /breadcrumb -->

# Puntos

*Puntos libres, deslizadores sobre objetos, intersecciones, puntos medios, dividir tramos, y ajuste fino con las teclas de flecha.*

<p align="center"><a href="../images/es/diagrams/points-kinds.png"><img src="../images/es/diagrams/points-kinds.png" width="100%" alt="Cinco tipos de punto lado a lado: un punto libre con cuatro flechas de arrastre; un deslizador sobre un círculo con un arco de recorrido verde que lo sigue a lo largo de la curva; un punto de intersección donde se cruzan dos líneas, marcado con una cruz; un punto medio entre los puntos A y B; y un tramo de A a B dividido en cuatro partes iguales por tres puntos interiores. Los puntos definitorios se dibujan oscuros; los puntos calculados (intersección, punto medio, dividir) se dibujan en azul."></a></p>

Los puntos son los anclajes sobre los que se construye todo lo demás. Locus mantiene varios tipos de punto, y la diferencia entre ellos está en *cómo se posiciona cada uno*: unos los arrastras libremente, otros están fijados a una curva, otros se calculan a partir de otros objetos y se actualizan solos.

## Puntos libres

Un punto libre es uno que colocas donde quieras y arrastras a voluntad. Es el elemento constructivo más básico y se comporta como un parámetro de tu diseño: muévelo, y todo lo construido sobre él lo sigue.

Expande la fila de un punto libre en el panel de Capas y encontrarás campos editables **X** e **Y**. Escribe un número para fijar una coordenada exacta. Estos campos también aceptan expresiones simples con `+` y `−`, así que puedes escribir algo como `12 + 5` para sumar, o empezar con un signo menos para restar — útil para desplazar una coordenada una cantidad conocida sin hacer tú la aritmética. Las ediciones se confirman con Enter y son un solo paso de deshacer.

> [!TIP]
> Para **colocar** un punto en coordenadas exactas de una sola vez — en vez de soltarlo y luego editarlo — escribe las coordenadas directamente en la paleta de comandos. Consulta [Escribir coordenadas](coordinate-entry).

> [!NOTE]
> Solo los puntos libres hechos a mano son editables de esta forma. Los puntos que crea un nodo, o que son derivados (deslizadores, intersecciones, puntos medios), muestran sus coordenadas de solo lectura — están gobernados por sus padres, así que los cambias cambiando lo que los define.

### Elegir entre puntos apilados

Cuando dos o más puntos reales y seleccionables caen en el mismo sitio — un punto colocado a mano que se sitúa exactamente sobre un punto de nodo realizado, por ejemplo — hacer clic ahí con la herramienta Punto no agarra en silencio el que esté encima por casualidad. Aparece un pequeño selector que lista cada candidato para que elijas exactamente el que quieres, el mismo selector de desambiguación que se usa en otros sitios para una selección superpuesta (consulta [Moverse por el lienzo](canvas#selecting-objects)). Un punto único, un cruce simple, o un espacio vacío no se ven afectados — el selector solo aparece cuando hay una pila real entre la que elegir.

## Puntos sobre un objeto (deslizadores)

Suelta un punto sobre un segmento, rayo, línea, círculo, arco o elipse y se une a esa curva, libre de deslizarse **a lo largo de ella** pero nunca de salirse. A menudo se llaman deslizadores. Cuando arrastras uno, se mantiene proyectado sobre su anfitrión; en un arco o arco elíptico se limita al barrido, y en un círculo o elipse completos da la vuelta.

Puedes crear uno deliberadamente con la herramienta de punto sobre objeto, o simplemente soltar un punto sobre una curva mientras dibujas — el aviso de imán del anillo verde (consulta [la guía del lienzo](canvas)) te indica que la unión se producirá.

## Puntos de intersección

Haz clic donde se cruzan dos objetos y Locus crea un punto de intersección unido a **ambos**. Se recalcula en cada fotograma, así que sigue el cruce mientras cualquiera de los dos objetos se mueve — arrastra el radio de un círculo y la intersección lo sigue. Esto funciona con cualquier combinación de segmentos, líneas, rayos, círculos y arcos.

Un punto de intersección recuerda sus dos objetos de origen, y puedes sustituir cualquiera de ellos desde el panel de Capas: el punto se reubica en el cruce más cercano del nuevo par.

## Puntos medios

La herramienta de punto medio coloca un punto exactamente a mitad de camino entre dos puntos, siguiendo a ambos mientras se mueven. También hay una **forma de un solo segmento**: haz clic en un segmento y obtienes su punto medio directamente, sin elegir los dos extremos por separado.

El punto medio es una construcción de **doble forma** — puede definirse por dos puntos sueltos *o* por un segmento, y puedes redefinirlo entre las dos más adelante. Haz doble clic en su fila de referencia y elige un segmento para pasarlo a definido por segmento, o elige puntos para volver a la otra forma. (La mediatriz funciona igual — consulta [Líneas, rayos y segmentos](lines).)

## Dividir: n partes iguales

Dividir es el hermano mayor del punto medio. Elige dos puntos — o un solo segmento — luego introduce un número de partes, y Locus coloca los puntos interiores que dividen el tramo en esa cantidad de piezas iguales. Pide cuatro partes y obtienes los tres puntos entre los extremos. Con un número de dos, Dividir te da exactamente el único punto medio, así que es una generalización limpia de la misma idea.

## Ajuste fino con las teclas de flecha

<p align="center"><a href="../images/es/diagrams/points-nudge.png"><img src="../images/es/diagrams/points-nudge.png" width="100%" alt="Ajuste fino con las flechas. Un punto libre se mueve en X e Y libres — las cuatro teclas de flecha lo desplazan arriba, abajo, izquierda o derecha. Un deslizador se mueve a lo largo de su curva anfitriona en su lugar: la pulsación lo hace avanzar por la curva, siguiendo la tangente, en vez de en X/Y libres."></a></p>

Con el panel de modelado enfocado (y sin estar escribiendo en un campo), las teclas de flecha desplazan el punto seleccionado un pequeño paso. Arriba lo mueve hacia arriba, y las cuatro teclas se corresponden con las direcciones obvias. Mantén Mayús para moverlo diez veces más lejos, para un salto grueso, u Opción para una décima parte del paso, para un ajuste fino. Ajustar varios puntos seleccionados a la vez es un solo paso de deshacer.

El tamaño del paso se fija en Ajustes y se expresa en tu unidad de trabajo actual, así que el valor por defecto es una décima de milímetro y se ajusta con sentido si cambias de unidad.

Los deslizadores también responden al ajuste fino, pero se mueven **a lo largo de su anfitrión** en vez de en X/Y libres. La flecha que pulsas hace avanzar el punto en la dirección que sigue la curva — así que en una curva poco pronunciada las teclas izquierda/derecha lo mueven y en una pronunciada lo hacen arriba/abajo. Una tecla pulsada en dirección perpendicular a la curva sigue moviendo el punto en vez de no hacer nada. Cuando un deslizador se empuja hasta el extremo limitado de su anfitrión, la pulsación simplemente no hace nada (sin gastar un paso de deshacer).

> [!NOTE]
> El ajuste fino con flechas se aplica a puntos libres y deslizadores. Los puntos calculados — intersecciones, puntos medios, puntos de dividir — y los puntos bloqueados no responden al ajuste fino, porque su posición proviene de sus padres.

## Ocultar automáticamente

Activa **Ocultar puntos automáticamente** en [Preferencias](preferences#auto-hide-points) y los puntos de andamiaje que deja una construcción se ordenan solos en cuanto termina — ocultos en su sitio, no eliminados, y siempre accesibles de nuevo desde su propio interruptor de ojo en el panel de Capas.

Eso incluye un **punto medio o de intersección creado por sí solo**, sin nada más construido junto a él — son ayudas de construcción al servicio del dibujo, no el dibujo en sí, así que la preferencia los oculta igual que oculta un punto sobrante de dibujar una curva. El único tipo de punto que Ocultar automáticamente deja siempre en paz es un **punto libre** simple soltado con la herramienta Punto — ya que colocar un punto libre *es* la acción completa, no hay nada que ordenar. Los puntos de dividir y los puntos que ya tenías antes de la operación tampoco se tocan nunca.

## Relacionado

- **En el grafo de nodos:** [Punto](node-point) — construye el mismo punto como un nodo.
