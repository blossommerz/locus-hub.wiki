<!-- breadcrumb -->
[Home](Home) › Restringir con Mayús

‹ Anterior: [Rectángulos y cuadrados](rectangles) | Siguiente: [Seleccionar objetos](selection) ›

# Modelado — Dibujar

<!-- /breadcrumb -->

# Restringir la creación con Mayús

*Mantener pulsada Mayús mientras colocas un punto lo fija a un eje o fuerza un cuadrado verdadero, con una guía punteada que muestra el bloqueo.*

Cuando colocas puntos para construir una forma, a menudo quieres que el siguiente punto caiga en escuadra — recto a través, recto hacia arriba, o en un ángulo recto limpio desde el último. Mantener pulsada **Mayús** mientras colocas ese punto hace exactamente esto: ajusta el punto a una posición restringida en vez de dejarlo caer donde sea que esté el cursor.

## Qué bloquea Mayús

La restricción siempre es **relativa al punto pendiente anterior** — el último punto que fijaste en la forma que estás dibujando actualmente. Mayús mide desde ahí, no desde el origen ni desde la cuadrícula en general.

Para la mayoría de las herramientas, mantener Mayús bloquea el nuevo punto a un **eje** relativo a ese punto anterior. Locus observa cuánto te has movido horizontal frente a verticalmente y conserva solo la dirección mayor, poniendo a cero la menor — así que el punto cae en una línea horizontal o vertical limpia desde donde empezaste. Esta es la versión al colocar de el bloqueo de eje que obtienes al arrastrar un punto existente con Mayús pulsada.

El **rectángulo alineado a ejes** es el caso especial. Mantener pulsada Mayús mientras colocas su segunda esquina fuerza un **cuadrado verdadero** — hace que el ancho y el alto sean iguales (conservando la dirección en que arrastraste), así que obtienes un cuadrado perfecto desde la primera esquina sin cambiar de herramienta. Este es el mismo cuadrado que de otro modo construirías con la herramienta de cuadrado dedicada.

## La guía punteada

Mientras la restricción está activa, Locus dibuja una suave **línea guía punteada** desde el punto de anclaje hasta tu posición de cursor bloqueada. Está ahí para que puedas ver el bloqueo mientras sucede — y ver *qué* eje capturó — antes de confirmar el clic. La vista previa elástica de la forma sigue la misma restricción, así que lo que ves mientras pasas el cursor es lo que obtendrás al soltar.

## A qué herramientas afecta

La colocación restringida por Mayús se aplica a las herramientas de varios clics que sueltan un **punto libre en un clic posterior** — aquellas donde el siguiente punto podría ir a cualquier parte y un bloqueo tiene sentido. Eso incluye segmentos, líneas por puntos, rayos, círculos, círculos de tres puntos, arcos, elipses y arcos elípticos, el rectángulo alineado (como cuadrado), cuadrados, puntos medios, dividir, mediatrices, y la bisectriz de ángulo en su modo de puntos.

La herramienta **Punto** simple también respeta Mayús, pero relativa al **punto actualmente seleccionado** en vez de a uno pendiente: con un punto seleccionado, mantén Mayús mientras sueltas el siguiente punto y se bloquea por eje a esa selección — la misma guía punteada, dibujada sobre la cruz.

El **rectángulo dirigido** es un caso parcial: Mayús bloquea solo su **segunda esquina**. Su tercer clic fija el ancho del rectángulo — una distancia perpendicular — que se deja deliberadamente libre para que puedas dimensionarlo como quieras.

> [!NOTE]
> Las herramientas que no colocan un punto libre relativo a otro — seleccionar, deslizador, el círculo de valor de radio, perpendicular, paralela, tangente e intersección — no responden a Mayús. No hay nada que la restricción pueda bloquear, así que mantener Mayús simplemente no hace nada con ellas.

Para el atajo de cuadrado relacionado y las herramientas con las que se enlaza, ver [Rectángulos y cuadrados](rectangles).
