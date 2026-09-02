<!-- breadcrumb -->
[Home](Home) › Tu primer patrón

‹ Anterior: [Recorrido por la interfaz](interface-tour) | Siguiente: [Fundamentos del lienzo](canvas) ›

# Primeros pasos

<!-- /breadcrumb -->

# Tu primer patrón

*Un recorrido corto y práctico — construye una pequeña construcción, luego pilótala desde el grafo de nodos.*

Este recorrido en dos partes construye una pequeña construcción a mano y luego la envía al grafo de nodos. Parte de un documento en blanco recién creado, y la precisión todavía no importa — el objetivo es sentir cómo se conectan las piezas.

## Parte 1: tu primera construcción

La Parte 1 muestra las dos ideas que hacen funcionar a Locus: la geometría se mantiene **asociativa** — se actualiza en el momento en que se mueven sus entradas — y un punto puede quedar **anclado a una curva** para deslizarse a lo largo de ella.

### Dibuja dos puntos

<p align="center"><a href="../images/first-pattern/two-points.png"><img src="../images/first-pattern/two-points.png" width="100%" alt="Dos puntos libres, A y B, en el lienzo"></a></p>

Elige **Dibujar ▸ Punto** y haz clic dos veces en el lienzo para soltar dos puntos. Luego pulsa **Esc**.

> [!IMPORTANT]
> **Pulsa Escape entre comandos.** Escape hace dos cosas: termina la herramienta en la que estás, *y* borra tu selección actual. Esa segunda parte importa — la mayoría de los comandos de Locus recogen cualquier geometría que ya tengas seleccionada y la usan como su entrada si pueden, así que una selección sobrante puede alimentar en silencio tu siguiente comando y cambiar lo que hace. Pulsar **Esc** primero le da a cada comando un lienzo limpio. Adquiere el hábito ahora: **comando → Escape → siguiente comando.**

### Dibuja el círculo

<p align="center"><a href="../images/first-pattern/circle.png"><img src="../images/first-pattern/circle.png" width="100%" alt="Un círculo construido a partir de los dos puntos — A en el centro, B en el borde"></a></p>

Elige **Dibujar ▸ Círculo: centro y punto**. Haz clic en el primer punto para fijar el centro, luego en el segundo punto para fijar el radio — aparece un círculo, pasando por ese segundo punto. Luego pulsa **Esc**.

### Observa que se mantiene conectado

Agarra cualquiera de los dos puntos y muévelo. El círculo lo sigue — arrastra el centro y todo el círculo se desplaza; arrastra el punto exterior y el círculo crece o se encoge. Eso es la **asociatividad**: el círculo recuerda que está definido por esos dos puntos, así que se actualiza cada vez que ellos cambian.

### Ancla un punto al círculo

<p align="center"><a href="../images/first-pattern/glider.png"><img src="../images/first-pattern/glider.png" width="100%" alt="Un segmento desde el deslizador C sobre el círculo hasta el punto B"></a></p>

1. Pulsa **Esc** para borrar cualquier selección, luego elige **Dibujar ▸ Segmento**.
2. Haz clic en el punto que está **sobre** el círculo, luego haz clic **en cualquier lugar a lo largo del círculo mismo** para el extremo lejano del segmento. Como ese segundo clic cae sobre el círculo, Locus ancla el nuevo punto a él — un **deslizador** — y dibuja un segmento entre los dos puntos. Luego pulsa **Esc**.

### Observa que el deslizador permanece bloqueado

Agarra el nuevo punto y muévelo. En lugar de moverse libremente, **se desliza a lo largo del círculo** — está bloqueado a esa curva, no a un lugar fijo en el espacio.

Ahora arrastra de nuevo el punto exterior original para redimensionar el círculo. El deslizador permanece sobre el círculo mientras cambia de tamaño — está anclado a la curva, así que viaja a dondequiera que vaya la curva.

Esa es toda la idea en un pequeño boceto: cada objeto recuerda lo que lo define, y un punto puede montar una curva a donde sea que lleve esa curva.

## Parte 2: usar tu geometría en los nodos

La Parte 1 se quedó en la ventana de Modelado. La Parte 2 envía esa geometría a la ventana de Nodos, donde puedes repetirla y transformarla — y todo se mantiene conectado a la construcción que dibujaste.

### Envía la geometría al grafo de nodos

<a href="../images/first-pattern/reference.png"><img src="../images/first-pattern/reference.png" width="100%" alt="El segmento s1 y el punto A referenciados en la ventana de Nodos como dos nodos Referencia (con muesca a la izquierda)"></a>

1. Pulsa **Esc** para borrar tu selección. Luego haz **Mayús-clic** en el **punto central** del círculo y en el **segmento** que dibujaste, para que ambos queden seleccionados.
2. Elige **Editar ▸ Referenciar en nodos**. Aparecen dos nodos en la ventana de Nodos, uno para cada objeto. Cada uno lleva una pequeña **muesca en su borde izquierdo** — la marca de que proviene de la ventana de Modelado. (Estos son nodos **[Referencia](reference)**: punteros en vivo de vuelta a tu construcción.)

> [!TIP]
> Haz clic en un nodo Referencia en la ventana de Nodos y su objeto se ilumina en la ventana de Modelado — una forma rápida de saber a qué objeto de construcción apunta un nodo de entrada.

### Rótalo en el grafo de nodos

<a href="../images/first-pattern/rotate.png"><img src="../images/first-pattern/rotate.png" width="100%" alt="El nodo Rotar conectado al segmento s1 (Geometría) y al punto A (Centro), Ángulo 45 — el modelo muestra el segmento original y una copia rotada"></a>

1. Haz clic dentro de la ventana de Nodos, luego elige **Transformar ▸ Rotar** para soltar un nodo Rotar.
2. Arrastra desde el conector de **geometría** del nodo de tu segmento hasta el conector de **geometría** del nodo Rotar. Luego arrastra el nodo del **punto central** hasta el conector de **centro** del nodo Rotar.
3. Rotar hace girar el segmento alrededor de ese punto central — en un **ángulo** fijo, repetido un número determinado de veces — su valor **Repetir**.

> [!NOTE]
> **¿En qué sentido es positivo?** Un **ángulo positivo gira en el sentido horario**, y un **ángulo negativo gira en el sentido antihorario** — lo opuesto al sentido antihorario al que puede que estés acostumbrada por las clases de matemáticas.

### Observa qué hace un nodo

Haz clic en el nodo **Rotar**. Su resultado se ilumina en la ventana de Modelado, así puedes ver las copias rotadas. Haz doble clic en el nodo para cambiar su valor de **ángulo** y de **Repetir**, y observa cómo se actualiza el resaltado mientras lo haces.

Haz clic fuera del nodo y el resaltado desaparece. Esa es la regla general: **selecciona cualquier nodo en cualquier momento para previsualizar su salida**, resaltada en el modelo — así es como compruebas qué está produciendo cada paso.

### Mantén la vista previa en pantalla

<a href="../images/first-pattern/preview.png"><img src="../images/first-pattern/preview.png" width="100%" alt="La salida de Geometría del nodo Rotar conectada a un nodo Vista previa, manteniendo el resultado en pantalla"></a>

1. Para mantener un resultado visible incluso cuando no hay nada seleccionado, elige **Visualización ▸ Vista previa** para añadir un nodo Vista previa.
2. Conecta la geometría que sale de **Rotar** al nodo **Vista previa**. Las copias rotadas ahora permanecen mostradas por sí solas en la ventana de Modelado.

### Todo sigue en vivo

Vuelve a la ventana de Modelado y arrastra uno de tus puntos. El círculo se redimensiona, el segmento y su deslizador lo siguen, y las copias rotadas se actualizan junto con ellos — toda la cadena se mantiene conectada, desde el primer punto que colocaste hasta el final del grafo de nodos.

## Parte 3: haz los cambios interactivos con deslizadores

<a href="../images/first-pattern/slider.png"><img src="../images/first-pattern/slider.png" width="100%" alt="El Deslizador fijado en Valor 3, Mín 1, Máx 10, Paso 1, conectado al conector Repetir del nodo Rotar — el modelo muestra tres líneas en abanico desde C"></a>

Ahora mismo, el valor **Repetir** del nodo Rotar es un número fijo que editas a mano. Un **Deslizador** lo convierte en un control que puedes arrastrar — y como toda la cadena está en vivo, el patrón responde a medida que lo mueves.

1. De vuelta en la ventana de Nodos, elige **Entrada ▸ Deslizador** para soltar un nodo Deslizador.
2. Haz doble clic en el número del deslizador para abrir su configuración, y fija **Valor 3, Mín 1, Máx 10, Paso 1** — un deslizador de números enteros del 1 al 10, fijado en 3.
3. Haz doble clic en el nodo Rotar y fija su **ángulo** en **10°**.
4. Arrastra desde la salida del deslizador hasta el conector **Repetir** del nodo Rotar.
5. Ahora arrastra el deslizador. El número de copias rotadas cambia en tiempo real — observa cómo las copias aparecen y desaparecen en la Vista previa mientras lo mueves.

Todo lo que está aguas arriba sigue aplicándose: mueve un punto en la ventana de Modelado y las copias vuelven a rotar a su alrededor; desliza el valor y la cantidad cambia con él — la construcción, el grafo de nodos y el deslizador forman todos un único sistema conectado.

## Parte 4: programación real en el sistema de nodos

<a href="../images/first-pattern/program.png"><img src="../images/first-pattern/program.png" width="100%" alt="El Deslizador (8) alimentando un nodo Matemática que calcula 360 ÷ 8 = 45° en el ángulo de Rotar, con ocho líneas formando una estrella uniforme en el modelo"></a>

El deslizador fija cuántas copias obtienes — pero en la mayoría de los valores esas copias no llenan el círculo de manera uniforme. Arreglemos eso con un poco de aritmética, y convirtamos todo el asunto en un pequeño programa.

La idea: un círculo tiene **360°**. Divide 360 entre el número de líneas que tienes y obtienes el ángulo exacto que cada línea debe rotar para caer de manera uniforme por todo alrededor. Ocho líneas → 45° cada una; doce líneas → 30° cada una. El grafo de nodos puede hacer esa cuenta por ti, en vivo.

1. En la ventana de Nodos, elige **Datos ▸ Matemática** para soltar un nodo Matemática.
2. Fija su **número superior en 360**, y fija su operación en **Dividir**.
3. Arrastra tu **Deslizador** hasta el **segundo número** del nodo Matemática — el grafo de nodos ahora está calculando 360 ÷ (deslizador).
4. Fija el deslizador en **8**, luego pasa el cursor sobre la salida del nodo Matemática para comprobarlo: dividir el círculo en 8 partes da **45°** cada una.
5. Arrastra la salida del nodo Matemática hasta el conector **ángulo** del nodo Rotar.

Ahora el ángulo ya no es un número fijo — se *calcula* a partir del mismo deslizador que fija la cantidad. Arrastra el deslizador y el círculo se mantiene lleno de manera uniforme de líneas en cada valor: más líneas significa un ángulo más pequeño, menos líneas uno más ancho, llenando siempre los 360° completos.

> [!TIP]
> Si los números de elemento en el lienzo estorban, desactiva el interruptor **Números** en el nodo Vista previa.

Para divertirte un poco más, vuelve a la ventana de Modelado y mueve cualquiera de tus puntos originales. Todo el abanico de líneas sigue el cambio — la construcción, la aritmética y el deslizador forman todos un único sistema conectado.

**Felicidades — acabas de escribir un programa.** Describiste una relación — *las copias siempre deben llenar el círculo, sea cual sea la cantidad* — la conectaste una vez, y ahora se sostiene sin importar qué cambies. Eso es construir en el grafo de nodos: no dibujar un resultado, sino describir cómo debe comportarse el resultado.

## Parte 5: completar el circuito

Tu abanico de líneas parece terminado — pero intenta hacer clic en una de las copias rotadas en la ventana de Modelado. No puedes. Se deslizan justo por delante de tu cursor. Esas copias son **fantasmas**: una vista previa en vivo de lo que está produciendo el nodo Rotar, no geometría real que puedas agarrar, medir o sobre la que construir. Para llevarlas al modelo de forma definitiva, las **Realizas**.

<a href="../images/first-pattern/realize.png"><img src="../images/first-pattern/realize.png" width="100%" alt="La salida del nodo Rotar conectada a un nodo Realizar, con un nuevo grupo de ocho segmentos sólidos apareciendo en la vista del modelo"></a>

1. En la ventana de Nodos, **borra el nodo Vista previa** — estás a punto de reemplazarlo con algo que crea geometría real.
2. Elige **Visualización ▸ Realizar** para soltar un nodo **Realizar**.
3. Arrastra la salida del nodo Rotar hasta el nodo Realizar, y observa la ventana de Modelado: aparece un **nuevo grupo de geometría** — sólido esta vez, no fantasma.

Ahora vuelve a la ventana de Modelado y haz clic en una de esas líneas. Se selecciona, y el **rastro de resaltado** se ilumina para mostrarte de dónde viene: el grupo se resalta, y de vuelta en la ventana de Nodos el nodo Realizar que lo creó también se resalta. Selecciona el **nodo Realizar** y *toda* la geometría realizada se resalta a la vez — el nodo y la geometría son dos extremos de la misma cosa.

### Construir sobre geometría realizada

Como las líneas realizadas son objetos reales, puedes construir sobre ellas — dibujar un círculo centrado en una, anclar un punto en otra — y esos nuevos objetos permanecen anclados, siguiendo la geometría realizada a medida que tu construcción cambia aguas arriba.

<a href="../images/first-pattern/realize-build.png"><img src="../images/first-pattern/realize-build.png" width="100%" alt="Un nuevo círculo construido sobre la geometría realizada, permaneciendo anclado a ella"></a>

> [!CAUTION]
> No te apoyes en esto todavía. La geometría realizada se **rehace cada vez que cambia la cantidad** — así que cualquier cosa que hayas construido encima puede reconstruirse debajo de ti, dando resultados inesperados al arrastrar el deslizador. Piensa en esto como un adelanto de lo que es posible con más experiencia, no como una base sobre la que construir hoy un patrón terminado.

Ahora has completado todo el circuito: una construcción en la ventana de Modelado, enviada al grafo de nodos, rotada, pilotada por un deslizador, moldeada por un poco de aritmética, y traída de vuelta al modelo como geometría real. Eso es Locus Studio de principio a fin.

## Relacionado

- [Comunidad y soporte](community) — haz preguntas, comparte tu trabajo y consigue una licencia.
