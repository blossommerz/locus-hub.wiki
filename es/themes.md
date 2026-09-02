<!-- breadcrumb -->
[Inicio](Home) › Temas

‹ Anterior: [Ajustes](preferences) | Siguiente: [Idioma e internacionalización](internationalization) ›

# Ajustes e idioma

<!-- /breadcrumb -->

# Temas

*Recolorea el acento de la app — encabezados de nodo, conectores y cables, puntos, contornos de región y los resaltes de la interfaz — desde una paleta preajustada o muestra a muestra.*

Locus dibuja un único **color de acento** a través de toda la interfaz: el relleno de los encabezados de nodo, los conectores y cables del grafo de nodos, el marcador de punto por defecto y los contornos de región en el modelo, el cursor de la regla, y los anillos de foco y los botones principales en el marco de la app. El diálogo de **Temas** te deja cambiar ese acento — ya sea cambiando a una paleta ya preparada o editando piezas individuales a mano.

El tema por defecto es **Blueprint**, un azul cianotipo. La paleta que Locus usaba antes se conserva como **Harbor**.

> [!NOTE]
> **Los temas son cosméticos.** Cambiar un tema solo afecta a los colores en pantalla — nunca cambia tu geometría, tu archivo, ni nada que se exporte. El brillante **resalte de selección dorado** deliberadamente *no* forma parte del tema: los objetos seleccionados se mantienen dorados bajo cualquier paleta para que la selección siempre se lea con claridad.

## Abrir el diálogo de Temas

Elige **Temas…** en el **menú de la app** (el menú "Locus Studio" en el extremo izquierdo de la barra de menús) — está justo debajo de **Ajustes…**.

> [!TIP]
> En la versión de navegador, que no tiene barra de menús nativa, pulsa **⌘⇧,** (Cmd-Mayús-coma; Ctrl-Mayús-coma en Windows) para abrir Temas.

## Elegir un preajuste

En la parte superior del diálogo hay un desplegable de **Preajuste**. Elegir uno recolorea **todas** las partes del acento a la vez — el cambio se aplica en el momento en que lo seleccionas. Cada franja de abajo muestra los cuatro colores que definen esa paleta, en orden: **Encabezado de nodo · Encabezado seleccionado · Conectores y cables · Línea de curva de valor**.

| Preajuste | Colores |
| --- | --- |
| **Blueprint** | <a href="../images/themes/blueprint.png"><img src="../images/themes/blueprint.png" width="380" alt="Muestras del tema Blueprint"></a> |
| **Harbor** | <a href="../images/themes/harbor.png"><img src="../images/themes/harbor.png" width="380" alt="Muestras del tema Harbor"></a> |
| **Graphite** | <a href="../images/themes/graphite.png"><img src="../images/themes/graphite.png" width="380" alt="Muestras del tema Graphite"></a> |
| **Sage** | <a href="../images/themes/sage.png"><img src="../images/themes/sage.png" width="380" alt="Muestras del tema Sage"></a> |
| **Lavender** | <a href="../images/themes/lavender.png"><img src="../images/themes/lavender.png" width="380" alt="Muestras del tema Lavender"></a> |
| **Terracotta** | <a href="../images/themes/terracotta.png"><img src="../images/themes/terracotta.png" width="380" alt="Muestras del tema Terracotta"></a> |
| **Sandstone** | <a href="../images/themes/sandstone.png"><img src="../images/themes/sandstone.png" width="380" alt="Muestras del tema Sandstone"></a> |
| **Merlot** | <a href="../images/themes/merlot.png"><img src="../images/themes/merlot.png" width="380" alt="Muestras del tema Merlot"></a> |
| **Royal** | <a href="../images/themes/royal.png"><img src="../images/themes/royal.png" width="380" alt="Muestras del tema Royal"></a> |
| **Magenta** | <a href="../images/themes/magenta.png"><img src="../images/themes/magenta.png" width="380" alt="Muestras del tema Magenta"></a> |
| **Synthwave** | <a href="../images/themes/synthwave.png"><img src="../images/themes/synthwave.png" width="380" alt="Muestras del tema Synthwave"></a> |
| **Toxic** | <a href="../images/themes/toxic.png"><img src="../images/themes/toxic.png" width="380" alt="Muestras del tema Toxic"></a> |
| **Fire&Ice** | <a href="../images/themes/fireice.png"><img src="../images/themes/fireice.png" width="380" alt="Muestras del tema Fire&Ice"></a> |
| **Ultraviolet** | <a href="../images/themes/ultraviolet.png"><img src="../images/themes/ultraviolet.png" width="380" alt="Muestras del tema Ultraviolet"></a> |
| **Circuit** | <a href="../images/themes/circuit.png"><img src="../images/themes/circuit.png" width="380" alt="Muestras del tema Circuit"></a> |

## Editar colores individuales

Debajo del desplegable de preajustes, el acento se divide en muestras con nombre agrupadas por el área de la app a la que afectan. Haz clic en cualquier muestra para abrir el selector de color y fijar esa pieza por su cuenta:

- **Nodos** — *Encabezado de nodo*, *Encabezado seleccionado*, *Conectores y cables*, *Línea de curva de valor*
- **Modelado** — *Puntos*, *Contorno de región*, *Cursor de regla*
- **Interfaz** — *Acento / foco*, *Acento profundo*, *Botones*

Editar cualquier muestra individual cambia el desplegable de Preajuste a **Personalizado** — has salido del preajuste y has hecho tuya la paleta. Para volver a una paleta con nombre, simplemente elígela de nuevo en el desplegable; eso restablece todas las muestras a sus valores.

> [!TIP]
> No hay botón de **Guardar**, y no necesitas uno. Cada cambio — un cambio de preajuste o una sola muestra — se aplica **en vivo**: los lienzos se repintan y la interfaz se actualiza mientras trabajas. Pulsa **Esc**, haz clic en **Cerrar**, o haz clic fuera del panel cuando termines.

## Qué se queda fijo, y dónde

Tu tema se recuerda **por máquina** (se guarda en los ajustes locales de la app en este ordenador), así que vuelve tal como lo dejaste la próxima vez que inicies Locus. Como vive con la app y no con el documento, un archivo `.locus` no lleva nada de tu tema — abre el mismo archivo en otra máquina y muestra el tema de esa máquina, y enviarle un archivo a otra persona nunca cambia sus colores.

> [!CAUTION]
> **Confirma contra la versión.** El sistema de Temas es nuevo (añadido en v0.1.238). Se espera que el conjunto de preajustes y muestras crezca, así que comprueba las opciones exactas contra la versión que estés ejecutando.
