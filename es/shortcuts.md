<!-- breadcrumb -->
[Inicio](Home) › Atajos de teclado

‹ Anterior: [Idioma e internacionalización](internationalization) | Siguiente: [Referencia de menús](menus) ›

# Referencia

<!-- /breadcrumb -->

# Atajos de teclado

*Los atajos de teclado para las ventanas de Modelado y Nodos.*

Locus tiene dos ventanas — Modelado (el lienzo de dibujo) y Nodos (el editor del grafo de nodos) — y muchos atajos son específicos de una de ellas. Las letras de herramienta y borrar se dirigen al panel en el que hiciste clic por última vez.

> [!NOTE]
> **En Windows**, usa **Ctrl** donde las tablas de abajo muestran **⌘**, y **Alt** donde muestran **⌥**. Todo lo demás es igual.

> [!CAUTION]
> **Confirma contra la versión**
> Los atajos evolucionan entre versiones. Los menús de la app siempre muestran las combinaciones actuales junto a cada comando — trata los menús como la fuente de verdad si un atajo de aquí no coincide.

## Ventana de Modelado

| Atajo | Acción |
|---|---|
| `V` / `P` / `L` / `C` | Cambiar de herramienta (seleccionar, punto, línea, círculo) |
| `Esc` | Cancelar la acción actual, o deseleccionar |
| `Return` / `Enter` | Repite el último comando de dibujo — sobrevive a Esc. Clic derecho en el lienzo vacío hace lo mismo. Ver [Repetir el último comando](canvas#repeating-the-last-command) |
| `Supr` / `Retroceso` | Borrar la selección |
| `⌘A` | Seleccionar todo |
| `⌘I` | Invertir selección |
| `⌘G` | Agrupar los objetos seleccionados |
| `⌘⇧G` | Desagrupar el grupo seleccionado |
| `⌘Z` / `⌘⇧Z` | Deshacer / Rehacer |
| `⌘N` / `⌘O` | Nuevo / Abrir un documento |
| `⌘S` / `⌘⇧S` | Guardar (en el mismo sitio) / Guardar como… |
| `⌘Q` | Salir de Locus Studio — pregunta primero si tienes cambios sin guardar (funciona desde cualquiera de las dos ventanas) |
| `⌘D` | Duplicar la selección como una copia limpia y separada |
| `⌘Y` | Alternar el [modo Esquemático](canvas#schematic-mode) — rellenos de sustituto grises + contornos de línea fina |
| `⌘;` | Mostrar / ocultar todas las guías |
| `⌘⇧;` | Bloquear / desbloquear todas las guías |
| `⌘9` | Zoom para ajustar — encuadra toda la geometría en la vista |
| `⌘0` | Restablecer el zoom al 100% |
| `⌘8` | Zoom a la selección |
| `⌘=` / `⌘-` | Acercar / alejar el zoom |
| Teclas de flecha | Ajuste fino de los puntos libres seleccionados |
| Mayús + flecha | Ajuste fino diez veces más lejos |
| Mayús (mientras dibujas) | Restringir la forma que estás dibujando |

> [!NOTE]
> Seleccionar todo y Invertir selección se desactivan mientras escribes en un campo de valor, para que no se disparen a mitad de una edición.

> [!NOTE]
> **Nota de Windows:** el zoom para ajustar solía estar en Ctrl+Shift+0, pero Windows reserva esa combinación a nivel del sistema operativo. Ahora está en **Ctrl+9** en todas las plataformas, así que siempre funciona.

## Ventana de Nodos

| Atajo | Acción |
|---|---|
| `⌘G` / `⌘⇧G` | Crear / disolver un grupo de fondo |
| `⌘U` / `⌘⇧U` | Seleccionar aguas arriba / aguas abajo a lo largo de los cables |
| `⌘L` | Ordenar disposición (organiza automáticamente el grafo de nodos) |
| `⌘C` / `⌘V` | Copiar / pegar nodos |
| `⌘A` | Seleccionar todos los nodos |
| `⌘D` | Duplicar los nodos seleccionados |
| `⌘F` | Buscar un nodo (abre la paleta de búsqueda) |
| `⌘Z` / `⌘⇧Z` | Deshacer / Rehacer (un historial separado del de Modelado) |
| `⌘9` | Zoom para ajustar — encuadra todo el grafo de nodos |
| `⌘0` | Restablecer el zoom al 100% |
| `⌘=` / `⌘-` | Acercar / alejar el zoom |
| `Tab` / `⇧Tab` | Avanzar / retroceder por los campos de valor editables |
| Alt-clic en un cable | Añade un punto de paso para dar forma al cable |

> [!TIP]
> La ventana de Nodos mantiene su propio historial de deshacer, independiente de la ventana de Modelado. Deshacer en un panel nunca afecta al otro.
