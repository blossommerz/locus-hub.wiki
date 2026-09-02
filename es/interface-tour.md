<!-- breadcrumb -->
[Home](Home) › Recorrido por la interfaz

‹ Anterior: [Conceptos básicos](core-concepts) | Siguiente: [Tu primer patrón](first-pattern) ›

# Primeros pasos

<!-- /breadcrumb -->

# Un recorrido por la interfaz

*La barra de menú, la ventana de Modelado, el panel de Capas, la ventana de Nodos y la paleta de comandos.*

Cuando Locus se abre obtienes un **documento en blanco** — sin escena de demostración — repartido entre
los dos espacios de trabajo. Esto es lo que hay en pantalla.

## La barra de menú

En la app de escritorio, Locus usa una **barra de menú nativa real** — en la parte superior de la
pantalla en macOS, o en la parte superior de la ventana en Windows. Con la ventana de modelo
enfocada, los menús son **Archivo · Editar · Ver · Dibujar · Construir · Combinar · Transformar ·
Seleccionar · Ventana · Ayuda** (más el menú de la App en macOS). La barra es
**sensible al contexto**: muestra los menús de Modelado cuando la ventana de modelo está enfocada
y los menús de Nodos cuando lo está la ventana de nodos.

<p align="center"><a href="../images/interface-tour/menubar-mac.png"><img src="../images/interface-tour/menubar-mac.png" width="100%" alt="La barra de menú de macOS: el menú Apple, luego Locus Studio, Archivo, Editar, Ver, Dibujar, Construir, Combinar, Transformar, Seleccionar, Ventana, Ayuda"></a></p>

<p align="center"><a href="../images/interface-tour/menubar-win.png"><img src="../images/interface-tour/menubar-win.png" width="100%" alt="La barra de menú de Windows dentro de la barra de título de la ventana: Archivo, Editar, Ver, Dibujar, Construir, Combinar, Transformar, Seleccionar, Ventana, Ayuda, cada uno con su letra de acceso subrayada"></a></p>

Dentro de la ventana de modelo también hay una **barra de menú de iconos** — los mismos menús dibujados como
iconos independientes del idioma, para que las herramientas se lean igual sea cual sea el idioma en el que trabajes.
Pasa el cursor sobre un icono y una descripción emergente da su nombre y una breve descripción de una línea.

<p align="center"><a href="../images/interface-tour/icon-menubar.png"><img src="../images/interface-tour/icon-menubar.png" width="100%" alt="La barra de menú de iconos de la ventana de modelo — Archivo, Editar, Ver, Dibujar, Construir, Combinar, Transformar, Seleccionar, Ventana, y un disco de Ayuda, todos como iconos — con el menú Dibujar abierto mostrando su lista completa de herramientas (Seleccionar, Punto, Segmento, Línea, Rayo, Círculo: centro y punto, Círculo: centro y radio, Círculo: por 3 puntos, Regla, Compás, Compás: radio, Arco, Elipse, Arco elíptico, Rectángulo: alineado a ejes, Rectángulo: dirigido, Cuadrado, Dimensión) y una descripción emergente al pasar el cursor nombrando Círculo: centro y punto"></a></p>

> [!NOTE]
> **Archivo vive en el lado de Modelado**
> El menú **Archivo** (nuevo / abrir / guardar / exportar) pertenece a la ventana de Modelado — es
> la que posee el documento. Si usas dos ventanas, la ventana de nodos no tiene menú Archivo.

## La ventana de Modelado

<a href="../images/interface-tour/modeling-and-layers.png"><img src="../images/interface-tour/modeling-and-layers.png" width="100%" alt="La ventana de Modelado a la izquierda — un círculo que pasa por los puntos A y B sobre los ejes de origen — junto al panel de Capas a la derecha, que enumera la jerarquía de la construcción: una línea perpendicular L2, el círculo c1 (seleccionado) con su CENTER A y RADIUS B, la línea L1, y los puntos B y A"></a>

El lienzo de construcción, normalmente a la izquierda. Aquí dibujas con herramientas: elige una herramienta
(desde una barra de herramientas, un menú o la paleta de comandos), luego haz clic en el lienzo para colocar
puntos y construir objetos. El lienzo tiene una **cuadrícula** y unos **ejes de origen** opcionales
(se activan desde el menú Ver). Desplázate para hacer zoom, arrastra el fondo vacío para desplazar la vista.

## El panel de Capas

<a href="../images/interface-tour/layers-panel.png"><img src="../images/interface-tour/layers-panel.png" width="360" alt="El panel de Capas mostrando una construcción: una línea perpendicular y sus orígenes, un círculo con sus puntos CENTER y RADIUS, y los puntos libres A y B, con la franja de estilo en la parte inferior"></a>

Junto al lienzo, el panel de Capas enumera todo lo que hay en tu construcción, con
jerarquía. Desde aquí puedes seleccionar objetos, **agruparlos**, **renombrarlos**, cambiarles el estilo
(trazo, relleno, opacidad), **ocultarlos/mostrarlos** y — para objetos definidos por otros
objetos — **redefinir sus orígenes**. La selección es bidireccional: seleccionar en el panel
resalta en el lienzo, y viceversa.

Cada icono, chip y opción de estilo se explica en detalle en la página completa del **[panel de Capas](layers-panel)**.

> [!TIP]
> El lienzo y el panel de Capas son dos vistas de la misma construcción. El círculo **c1** en el lienzo es la fila resaltada **c1** en el panel, y **CENTER** y **RADIUS** debajo son los puntos **A** y **B** con los que se construyó — selecciona en un sitio y se ilumina en el otro.

## La ventana de Nodos

<a href="../images/interface-tour/nodes-window.png"><img src="../images/interface-tour/nodes-window.png" width="100%" alt="La ventana de Nodos: un nodo Tesela y un deslizador Distancia de desfase alimentan un nodo Desfase, cuya salida entra en un clúster p1 (un nodo de clúster apilado), luego en un nodo Estilo, y finalmente en un nodo Vista previa (Geometría, Visible, Números). Dos nodos Color se conectan a las entradas Relleno y Trazo del nodo Estilo. Los cables tienen código de color naranja para geometría (regiones), morado uva para números y amarillo para color."></a>

El grafo de nodos de flujo de datos, normalmente a la derecha. Los nodos son cajas con **conectores de entrada** a
un lado y **conectores de salida** al otro; arrastras un **cable** desde una salida a
una entrada para enviar datos por él. El grafo de nodos se evalúa en vivo — cambia un valor aguas arriba
y todo lo que está aguas abajo se recalcula.

Los conectores y sus cables tienen **código de color por tipo de dato** — geometría, números, color — así puedes leer de un vistazo qué lleva cada conexión.

## La paleta de comandos

<a href="../images/interface-tour/command-palette.png"><img src="../images/interface-tour/command-palette.png" width="480" alt="La paleta de comandos con 'ci' escrito, coincidiendo aproximadamente con los comandos: Círculo: centro y punto (resaltado), Círculo: centro y radio, Círculo: por 3 puntos, Línea: tangente a círculo, Limpiar: fusionar puntos coincidentes, Centrar en la vista, y más"></a>

Una lista buscable de todos los comandos y nodos, cada uno con una breve descripción. También **aprende tu flujo de trabajo**, haciendo flotar hacia arriba los comandos que más usas. Una vez que hayas aprendido algunos comandos y la paleta haya aprendido cómo trabajas, puedes emitirlos casi al instante — solo escribe unas letras y pulsa Intro. Y cuando no recuerdes en qué menú vive algo, la paleta es la forma más rápida de encontrarlo.

## La barra de estado

Fijada a lo largo de la parte inferior del visor de Modelado hay una **barra de estado** con tres zonas:

<p align="center"><a href="../images/interface-tour/statusbar.png"><img src="../images/interface-tour/statusbar.png" width="100%" alt="La barra de estado: una zona izquierda rellena con el color de acento del tema que dice 'Círculo: centro y punto — haz clic en un centro', una zona central que dice 'Guardado', y una zona derecha que muestra 'Locus Studio v0.1.335'"></a></p>

- **Izquierda — el comando activo.** Cuando una herramienta o comando está activo, esta zona se rellena con el color de acento de tu tema y muestra el comando y su indicación de siguiente entrada ("haz clic en un centro", "haz clic en el segundo punto"). En reposo, muestra un discreto **Listo**. Es la respuesta de un vistazo a "¿hay un comando en marcha, y qué necesita a continuación?"
- **Centro — mensajes.** Avisos transitorios — guardado, exportado, advertencias — aparecen aquí y se desvanecen.
- **Derecha — la versión.** La versión de Locus Studio que estás usando.

## Siguiente

¿Listo para construir algo? Ve a **[Tu primer patrón](first-pattern)**.

## Relacionado

- [Comunidad y soporte](community) — haz preguntas, comparte tu trabajo y obtén una licencia.
