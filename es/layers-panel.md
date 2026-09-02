<!-- breadcrumb -->
[Home](Home) › El panel de Capas

‹ Anterior: [Imágenes de referencia](reference-images) | Siguiente: [Archivo](menu-file) ›

# Capas

<!-- /breadcrumb -->

# El panel de Capas

*La lista en vivo de todo lo que hay en tu construcción — explora, selecciona, agrupa, aplica estilo, renombra, reordena, bloquea, oculta y redefine.*

El panel de Capas es la lista en vivo de todo lo que has dibujado — puntos, segmentos, círculos, arcos, regiones y los grupos que los organizan. Refleja tu lienzo: haz clic en una fila para seleccionar ese objeto en el lienzo, y haz clic en un objeto en el lienzo para iluminar su fila. La selección fluye en ambos sentidos, así que el panel es la forma de llegar a cosas que son pequeñas, están apiladas o escondidas dentro de un grupo.

Cualquier fila que contenga otras cosas muestra una flecha desplegable — expande una región para ver sus aristas de contorno, un círculo para ver sus puntos definitorios, o un grupo para ver su contenido.

## Leer una fila

<a href="../images/layers-panel/anatomy.png"><img src="../images/layers-panel/anatomy.png" width="100%" alt="Anatomía del panel de Capas: una sección NODES que enumera las salidas del grafo de nodos en vista previa (solo interruptor de visibilidad — sin tipo, bloqueo o estilo), luego el árbol MODEL — Grupo 1 conteniendo el círculo c1 expandido a sus puntos definitorios enlazados CENTER→A y RADIUS→B (chips de rol dorados, flecha en codo, nombre enlazado en cursiva), los puntos libres A y B, y un Grupo 2 bloqueado con c2 y Segmento 1; una franja STYLE en la parte inferior. Indicadores numerados del 1 al 13 remiten a una leyenda que cubre el campo de búsqueda, los encabezados de sección NODES y MODEL, las flechas desplegables, el icono de tipo / nombre / etiqueta, el chip de rol reasignable, el bloqueo, la visibilidad, la franja de estilo, el rastro de selección y la coselección enlazada."></a>

Cada fila empaqueta mucho en una sola línea. De izquierda a derecha: una **flecha desplegable** (solo cuando el objeto se construye a partir de otros), un **icono de tipo**, el **nombre** del objeto, y — hacia la derecha — una **etiqueta de tipo** en palabras: *punto*, *línea*, *círculo*, *perpendicular*, etc. Entre la etiqueta y el borde derecho están los controles de **bloqueo** y de **ojo** del objeto. Un vistazo a la lista te dice qué es cada objeto y cómo se relaciona con el resto. Los puntos libres que colocaste tú mismo están en el nivel superior bajo un nombre simple como **A** o **B**.

Expande un objeto y sus filas revelan los **objetos de los que depende** — sus orígenes — cada uno etiquetado con un **chip de rol** dorado que nombra el papel que cumple. Un círculo enumera sus puntos **CENTER** y **RADIUS**; una línea sus dos puntos; una perpendicular su línea **BASE** y el punto por el que **pasa** (THROUGH). Aquí es también donde vuelves a conectar una definición (consulta [Redefinir el origen de un objeto](#redefining-an-objects-source), más abajo).

### Referencias enlazadas — la flecha y el nombre en cursiva

Cuando una de esas filas hijas es un **enlace a un objeto que vive en otro lugar** de la lista — un puntero, no una copia separada — se dibuja con una pequeña **flecha en codo** y su nombre en *cursiva*. En la imagen, el **RADIUS** del círculo es el propio punto **B** que también está por su cuenta cerca del final de la lista; la **B** en cursiva bajo RADIUS apunta a ese mismo objeto. Cambia el objeto compartido una vez y toda referencia en cursiva a él le sigue. En cambio, la **fila propia** de un objeto — donde realmente se define — muestra su nombre en formato normal.

### Cambiar la forma de una línea

Un objeto de tipo línea lleva un chip **LINE** junto a su etiqueta de tipo. Haz clic en él para cambiar la forma de la línea — por ejemplo de una **Línea** completa a un **Rayo** — y viceversa. El cambio es en vivo, así que todo lo construido sobre esa línea se actualiza para coincidir.

## Buscar objetos por nombre

Hay un campo de búsqueda en la parte superior del panel. Escribe en él y la lista se filtra en vivo a los objetos cuyo nombre contenga lo que escribiste — no importan mayúsculas ni minúsculas. Las coincidencias se resaltan y sus grupos padre permanecen visibles para dar contexto, así puedes ver dónde está cada resultado en el árbol. Las coincidencias enterradas salen a la superficie aunque su grupo estuviera colapsado, y el árbol se restaura cuando borras la búsqueda. Un contador muestra cuántos objetos coincidieron, y un botón × borra el campo.

> [!TIP]
> Pulsa Intro para seleccionar de una vez todas las coincidencias actuales en el lienzo. Mantén ⌘ (o Ctrl) y pulsa Intro para añadir las coincidencias a lo que ya tienes seleccionado.

### Revelar qué está seleccionado

También funciona al revés: selecciona un objeto **en el lienzo** y el panel de Capas se desplaza hasta su fila y la revela — expandiendo cualquier grupo colapsado en el que viva — así puedes saltar de una forma en pantalla directamente a su lugar en el árbol.

## Agrupar

Agrupar ordena el panel sin cambiar ninguna geometría — un grupo es solo una carpeta. Selecciona los objetos que quieras reunir y pulsa ⌘G. Para deshacer un grupo, selecciónalo y pulsa ⇧⌘G; sus miembros vuelven a su sitio y no se pierde nada. También puedes reorganizar la pertenencia arrastrando filas: suelta una fila sobre un grupo para archivarla dentro, o arrástrala hacia fuera al nivel superior para quitarla.

### Herencia de grupo

Los grupos también deciden dónde caen los objetos *nuevos*. Cuando seleccionas algo dentro de un grupo y luego activas una herramienta de dibujo, lo que crees se une a ese mismo grupo en vez de aparecer en el nivel superior. Lo que importa es la selección en el momento en que eliges la herramienta — selecciona una forma dentro de un grupo, elige la herramienta Círculo, luego coloca un círculo, y el círculo se une al grupo. Si los objetos que tenías seleccionados viven en grupos distintos, el objeto nuevo cae en el grupo más cercano que los contenga a todos; si no comparten ningún grupo, se queda en el nivel superior.

> [!TIP]
> Si quieres un objeto nuevo en el nivel superior, haz clic en un espacio vacío para limpiar tu selección antes de armar la herramienta.

## Ordenar y mover elementos

Arrastra una fila para moverla — y si has seleccionado varias filas, toda la selección viaja junta. Mientras arrastras, unas líneas de destino muestran exactamente dónde caerán los elementos: antes o después de una fila, o dentro de un grupo. Puedes soltar elementos en una posición específica dentro de un grupo abierto, o arrastrarlos hasta el nivel superior.

El orden en esta lista es también **el orden de dibujo**: un elemento más arriba en la pila se pinta sobre los que están debajo, tanto su relleno como su contorno. Reordenar es cómo controlas qué cubre a qué.

## Aplicar estilo

Selecciona uno o más objetos y usa la franja de estilo en la parte inferior del panel para fijar su aspecto:

- **Relleno** — el color interior de una forma cerrada. Haz clic en la muestra para abrir el selector de color (rueda de matiz y saturación, luminosidad, RGB, HSL, alfa y hexadecimal — todos enlazados).
- **Trazo** — el color del contorno. Las líneas, los rayos e incluso los puntos pueden llevar un color de trazo, no solo las formas cerradas.
- **Ancho de trazo** — el grosor del contorno. Ponlo a cero para que no haya contorno en absoluto.
- **Alfa** — transparencia, aplicada literalmente: totalmente opaco en la parte superior del rango, transparente conforme lo bajas.

Una carpeta de grupo puede llevar su propio estilo. Aplica estilo a un grupo y lo estampa en todos sus miembros actuales — y cualquier cosa que se una al grupo más tarde hereda ese aspecto automáticamente.

### Líneas discontinuas

Los trazos pueden ser discontinuos. El control **Guiones** ofrece preajustes — Sólido, Discontinuo, Punteado, Guion-punto — más una opción Personalizado donde fijas tus propias longitudes de guion y de espacio en milímetros. Dos cosas que conviene saber: las longitudes de guion son milímetros absolutos (no escalan con el ancho de trazo), y los guiones son puramente visuales. Se exportan limpiamente a SVG, pero nunca afectan a la geometría — las intersecciones, los rellenos y el ajuste siempre leen la curva sólida subyacente.

> [!NOTE]
> Los objetos generados por el grafo de nodos son de solo lectura aquí — la franja de estilo los muestra con el estilo de su nodo. Cambia su aspecto en el nodo que los creó.

## Renombrar

Haz doble clic en una fila para renombrarla. Si ese objeto se referencia en otro sitio — por ejemplo, por un nodo que apunta de vuelta a él — el nombre se actualiza también ahí.

## Ocultar y visibilidad

Cada fila tiene un control de ojo para ocultar o mostrar el objeto. También puedes ocultar la selección actual desde el menú Editar o con ⌘3; recupera los objetos ocultos desde el ojo del panel.

Ocultar un grupo oculta todo lo que hay dentro de él en el lienzo — pero sin cambiar el ajuste propio de mostrar/ocultar de cada miembro. Así que cuando vuelves a mostrar el grupo, vuelve exactamente lo que se mostraba antes, incluido cualquier elemento individual que hubieras ocultado por su cuenta de antemano. Si un miembro está configurado como visible pero su grupo está oculto, su ojo aparece atenuado — un recordatorio de que un padre oculto lo está suprimiendo actualmente.

## Bloquear objetos

Cada objeto tiene un candado, justo a la izquierda de su ojo. Haz clic en él para bloquear el objeto: un objeto bloqueado no se puede mover, desplazar con las flechas, editar ni eliminar. También queda fuera de alcance en el lienzo — hacer clic en él, arrastrar un marco de selección sobre él, y Seleccionar todo, todos pasan por alto un objeto bloqueado, así que nunca se ve envuelto en una edición por accidente. Un candado abierto significa desbloqueado; un candado cerrado significa bloqueado. Bloquear es útil para un marco de fondo o una forma de referencia sobre la que quieres construir sin moverla sin querer. Si has seleccionado varios objetos, hacer clic en un candado bloquea o desbloquea toda la selección.

Como un objeto bloqueado no se puede seleccionar haciendo clic en el lienzo, su candado aquí en el panel de Capas es la forma de volver — haz clic en el candado cerrado de su fila para desbloquearlo. Si has bloqueado algo y has perdido la capacidad de agarrarlo en pantalla, busca su fila y desactiva el bloqueo.

> [!NOTE]
> Los objetos propiedad del grafo de nodos no tienen candado — el grafo de nodos los controla.

## Expandir y colapsar grupos

Cualquier fila que contenga otras cosas — un grupo, una región, un resultado booleano — muestra una flecha desplegable. Apunta a la derecha cuando la fila está colapsada y gira para apuntar hacia abajo cuando está abierta. Haz clic en la flecha para abrir o cerrar ese nivel. Para abrir un grupo y todo lo anidado dentro de él en un solo movimiento, mantén pulsada Opción mientras haces clic.

## Redefinir el origen de un objeto

Algunos objetos pueden cambiar cómo están definidos. Expande un objeto y verás sus referencias definitorias — los puntos de inicio y fin de un segmento, el punto de centro y de radio de un círculo, los dos objetos de origen de una intersección. Haz doble clic en una de esas filas de referencia, luego haz clic en un punto u objeto distinto, y la definición cambia al nuevo origen. La geometría y todo lo construido sobre ella se actualizan de inmediato, en un solo paso de deshacer.

Algunos objetos son "de doble forma" — se pueden definir de más de una manera y cambiar entre ellas. Por eso una forma se mantiene viva: cambia a qué apunta, y ella lo sigue.

> [!CAUTION]
> **Confirma contra la versión actual**
> Qué filas de referencia son editables depende del objeto y de cómo se creó. Los objetos propiedad del grafo de nodos no exponen aquí referencias editables.
