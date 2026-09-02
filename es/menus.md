<!-- breadcrumb -->
[Home](Home) › Referencia de menús

‹ Anterior: [Atajos de teclado](shortcuts) | Siguiente: [Referencia de tipos de datos](data-types) ›

# Referencia

<!-- /breadcrumb -->

# Referencia de menús

*Una guía de la barra de menú nativa, que cambia según si la ventana de Modelado o la de Nodos está enfocada.*

Locus usa una **barra de menú nativa** estándar — en la parte superior de la pantalla en macOS, o a lo largo de la parte superior de la ventana en Windows — y es **sensible al contexto**: los menús siguen a la ventana que tengas enfocada. Haz clic en la ventana de Modelado y obtienes los menús de modelado; haz clic en la ventana de Nodos y la barra cambia a los menús de nodos.

## Menús de modelado

Cuando la ventana de Modelado está enfocada, la barra de menú muestra:

**App · Archivo · Editar · Ver · Dibujar · Construir · Combinar · Transformar · Seleccionar · Ventana**

Algunas cosas que conviene saber:

- **Archivo vive solo en el lado de Modelado.** Guardar, abrir y exportar ocurren todos desde aquí — la ventana de Nodos no tiene menú Archivo.
- **El menú App** (el menú "Locus Studio") contiene **Ajustes…** y, justo debajo, **Temas…** — el selector de color de acento. Consulta [Preferencias](preferences) y [Temas](themes).
- **Abrir reciente** dentro de Archivo te permite volver a diseños en los que has trabajado últimamente.
- **Dibujar, Construir y Combinar** contienen las herramientas de dibujo y geometría (puntos, líneas, círculos, arcos, rectángulos; perpendiculares, puntos medios, intersecciones; regiones, rellenos y booleanos). Dibujar también contiene las herramientas de construcción de [compás y regla](compass-straightedge).
- **Seleccionar** reúne los comandos de selección — Seleccionar todo, Deseleccionar, Invertir, y el submenú "Mismo" para elegir todo lo que comparte un tipo, color, origen o radio.

## Menús de Nodos

Cuando la ventana de Nodos está enfocada, la barra es más corta. Empieza con el menú **Ver**, seguido de ocho menús **Añadir** que agrupan los nodos disponibles por categoría — la paleta de bloques de construcción que sueltas en el grafo de nodos. Cada menú Añadir reúne una familia relacionada de nodos, así puedes explorar por lo que hace un nodo en lugar de buscar en una sola lista larga.

Como no hay menú Archivo en este lado, guardar y exportar se quedan con la ventana de Modelado incluso mientras construyes un grafo de nodos — solo haz clic de vuelta en Modelado cuando los necesites.

## Deshacer y Rehacer

El **menú Editar** en ambas ventanas muestra Deshacer y Rehacer, y cada elemento nombra el paso exacto que afectará — por ejemplo **Deshacer Agrupar**, **Deshacer Mover**, o **Rehacer Añadir nodo**. El nombre se actualiza mientras trabajas, así que siempre sabes qué está a punto de deshacerse antes de confirmarlo.

Como las dos ventanas mantienen historiales separados, el menú Editar refleja la ventana que esté enfocada. Deshaz algo en el lienzo y deshace trabajo del lienzo; deshaz en el grafo de nodos y deshace trabajo del grafo de nodos — los dos nunca se cruzan.

Un elemento de menú se atenúa cuando no queda nada que deshacer o rehacer en ese lado, así que un comando no disponible es una señal, no un error.

> [!NOTE]
> Como la barra de menú sigue a la ventana enfocada, el mismo atajo de teclado puede hacer cosas distintas según dónde estés trabajando. Si tienes dudas, mira la barra de menú para confirmar qué ventana está activa.

> [!TIP]
> Los atajos de teclado que se muestran junto a cada comando de menú son los actuales y autorizados para tu versión — una forma práctica de aprender o comprobar un atajo.

## Menú Ayuda

Cada ventana lleva un menú **Ayuda**, siempre el más a la derecha. **Ayuda ▸ Abrir** (o **F1**, o **⌘?** — ⌘⇧/ — la tecla de Ayuda estándar de macOS) abre el **visor de documentación sin conexión** integrado — una copia buscable de este wiki, dentro de la propia app, para que puedas buscar algo sin un navegador ni una conexión. Los enlaces que apuntan fuera de la documentación se abren en tu navegador o cliente de correo del sistema. También puedes **hacer clic derecho en cualquier botón de herramienta** para saltar directamente a la página de ayuda de esa herramienta.

## Referencia por menú

Cada menú de Modelado tiene su propia página que enumera cada comando con su icono y un enlace a la guía que lo cubre:

[Archivo](menu-file) · [Editar](menu-edit) · [Ver](menu-view) · [Dibujar](menu-draw) · [Construir](menu-construct) · [Combinar](menu-combine) · [Transformar](menu-transform) · [Seleccionar](menu-select) · [Ventana](menu-window)
