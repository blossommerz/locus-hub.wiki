<!-- breadcrumb -->
[Home](Home) › Idioma e i18n

‹ Anterior: [Temas](themes) | Siguiente: [Atajos de teclado](shortcuts) ›

# Preferencias e idioma

<!-- /breadcrumb -->

# Idioma e internacionalización

*Cómo cambiar el idioma de la interfaz de Locus, y qué esperar de su cobertura de traducción.*

Locus puede mostrar su interfaz en más de un idioma. Los menús, la paleta de comandos, las descripciones emergentes, el panel de Capas y la propia ventana de Ayuda dentro de la app sacan todos su texto de catálogos traducidos en lugar de tenerlo fijado en el código, así que toda la app puede cambiar de idioma en conjunto.

Locus incluye **cinco idiomas**:

- English (inglés)
- Español
- Deutsch (alemán)
- Français (francés)
- Türkçe (turco)

También existe un "pseudo-idioma" de control de calidad que el equipo de Locus usa para pruebas — no se ofrece en el selector, ya que no está pensado para uso cotidiano.

## Elegir tu idioma

1. Abre **Ajustes…** desde el menú de la app (o pulsa **⌘,** — **Ctrl+,** en Windows).
2. Busca la fila **Idioma**, en la sección **General**, y abre el desplegable.
3. Elige uno de los cinco idiomas.

No hay una entrada separada de "Predeterminado del sistema" en la lista — el desplegable siempre muestra el idioma que está realmente en efecto, que es el idioma de tu sistema en el primer inicio (ver más abajo).

Cuando cambias el idioma, Locus recarga — **ambas ventanas**, si estás ejecutando Modelado y Nodos por separado — así que cada menú, etiqueta y descripción emergente se reconstruye en el nuevo idioma en conjunto. Esto es una actualización deliberada y puntual — no un error.

## Cómo se elige el idioma por defecto

Si no has elegido un idioma tú mismo, Locus sigue el idioma de tu sistema en el primer inicio. Si no tiene una traducción para ese idioma, recurre al inglés. Una vez que haces una elección explícita en Ajustes, esa elección se mantiene hasta que la cambies.

## Qué se traduce

Cuando cambias de idioma, el cambio llega a las superficies con las que más interactúas:

- La barra de menú y sus elementos
- La paleta de comandos
- Las descripciones emergentes de la barra de herramientas
- Las etiquetas de tipo de objeto en el panel de Capas
- Los diálogos y mensajes de estado
- La propia ventana de **Ayuda** dentro de la app (ver más abajo)

Como todos estos sacan su texto de los mismos catálogos traducidos, cambian juntos en lugar de uno a uno.

## La Ayuda también está localizada

La ventana de **Ayuda** (**F1**, o clic derecho en un nodo/herramienta ▸ Ayuda) sigue tu elección de idioma. Ábrela después de cambiar a Español, Deutsch, Français o Türkçe, y sus páginas, la navegación de la barra lateral y la búsqueda aparecen todas en ese idioma — incluido un pequeño selector de idioma dentro de la propia ventana de Ayuda.

Si una página de Ayuda concreta todavía no se ha traducido, esa página recurre al original en inglés en vez de mostrar un error o una página en blanco — los enlaces directos desde un clic derecho se mantienen agnósticos al idioma y resuelven a cualquier página que exista en tu idioma.

> [!NOTE]
> Añadir un idioma nuevo es una tarea de solo contenido para el equipo de Locus — no requiere recompilar la app — así que la lista de idiomas disponibles puede crecer con el tiempo.

> [!CAUTION]
> **Confirmar contra la build**
> La internacionalización es un sistema en evolución, y todavía no todas las cadenas de texto de la app están traducidas. Parte del texto más reciente o menos común puede seguir apareciendo en inglés sin importar el idioma que elijas. Confirma la cobertura contra la versión que estás usando.
