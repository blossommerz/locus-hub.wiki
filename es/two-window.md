<!-- breadcrumb -->
[Inicio](Home) › Modo de dos ventanas

‹ Anterior: [Convertir a nodos](convert-to-nodes) | Siguiente: [Los 17 grupos de papel tapiz](wallpaper-groups) ›

# Puente entre modelado y nodos

<!-- /breadcrumb -->

# Modo de dos ventanas

*Abre las ventanas de Modelado y Nodos como ventanas separadas que se mantienen sincronizadas.*

<p align="center"><a href="../images/es/diagrams/two-window.png"><img src="../images/es/diagrams/two-window.png" width="100%" alt="Dos ventanas de la app lado a lado. La ventana de Modelado contiene la construcción dibujada a mano (un hexágono con sus puntos definitorios) y es dueña de la construcción; la ventana de Nodos contiene el grafo de nodos (Deslizador → Matriz → Vista previa) y es dueña del grafo de nodos. Un enlace discontinuo bidireccional etiquetado sincronizado corre entre ellas — solo las entradas viajan de un lado a otro, y cada ventana regenera su geometría localmente."></a></p>

Por defecto, los paneles de Modelado y Nodos comparten una ventana, separados por un divisor. También puedes
abrirlos como **dos ventanas separadas** — útil en una pantalla pequeña (una ventana de modelado
grande más una ventana de nodos pequeña para ajustar deslizadores) o en dos monitores.

## Abrir una segunda ventana

Desde el menú **Ventana**, elige **Abrir el editor de nodos en una ventana nueva**. El editor de nodos
se abre en su propia ventana y la ventana principal pasa a mostrar solo el modelo — ambas
se mantienen sincronizadas.

La disposición clásica de una sola ventana no cambia; el modo de dos ventanas es puramente aditivo.

## Combinar de vuelta en una ventana

Cuando termines, elige **Combinar ventanas** en el menú **Ventana** para acoplar el editor de nodos
de vuelta a la ventana principal y volver a la disposición de panel dividido de una sola ventana. Las dos
vistas se fusionan de vuelta en una ventana con el divisor entre ellas, justo donde lo dejaste
— nada del grafo ni de la construcción se pierde en el trayecto de ida y vuelta. (Si las ventanas
ya están combinadas, el comando simplemente te lo dice.)

## Cómo se mantienen sincronizadas las dos ventanas

Cada ventana ejecuta la app completa y calcula su propia geometría; solo las **entradas**
compactas viajan entre ellas — el grafo de nodos y la construcción dibujada a mano. La
geometría generada (como un campo de semitono) se regenera localmente en cada ventana, no
se envía por el cable.

La propiedad está dividida para que las ediciones nunca choquen entre sí: la **ventana de nodos es dueña
del grafo de nodos**, la **ventana de modelo es dueña de la construcción**, y cada una solo transmite su propio
lado. Añade un deslizador en la ventana de nodos y observa cómo reacciona el modelo; dibuja un punto en
la ventana de modelo y el grafo de nodos lo ve.

## Bueno saber

- El menú **Archivo** vive solo en la ventana de modelo — es la dueña del documento, así que hay
  un único propietario del guardado.
- **⌘S sigue funcionando desde la ventana de nodos.** Aunque solo la ventana de modelo lleva el
  menú Archivo, pulsar Guardar en la ventana de nodos se encamina hacia ese único propietario del guardado y
  escribe el documento — no tienes que hacer clic de vuelta en la ventana de modelo primero.
- La barra de menús nativa sigue a la ventana que tenga el foco.

> [!CAUTION]
> **Función de escritorio, todavía en maduración**
> El modo de dos ventanas es una función de la app de escritorio (una segunda pestaña del navegador es el
> equivalente en modo de desarrollo). Algunos refinamientos — deshacer entre ventanas, arrastrar y soltar entre
> ventanas — todavía están en curso. Confirma el comportamiento actual contra la versión.
