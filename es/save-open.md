<!-- breadcrumb -->
[Inicio](Home) › Guardar y abrir

‹ Anterior: [El archivo .locus](locus-format) | Siguiente: [Exportar SVG](export-svg) ›

# Guardar, exportar y archivos

<!-- /breadcrumb -->

# Guardar y abrir

*Crea, abre, guarda y combina diseños de Locus desde el menú Archivo.*

Todos los comandos de archivo viven en el **menú Archivo**, en el lado de Modelado de la ventana. Desde ahí empiezas diseños nuevos, reabres los antiguos, guardas tu trabajo, y traes otro diseño al que estás editando.

## Lo básico

- **Nuevo** (**⌘N**) — empieza un diseño nuevo y vacío.
- **Abrir** (**⌘O**) — carga un diseño `.locus` existente.
- **Guardar** (**⌘S**) — escribe tu diseño actual de vuelta a su archivo, en el mismo sitio.
- **Guardar como** (**⇧⌘S**) — escribe una copia con un nombre nuevo, dejando el original intacto.

En la app de escritorio estos abren los paneles de archivo nativos habituales — Finder en macOS, el Explorador de archivos en Windows — así que guardar y abrir se sienten como en cualquier otro programa: eliges tú la carpeta y el nombre, en cualquier lugar de tu disco.

## Protección de cambios sin guardar

Locus nunca deja que **Nuevo**, **Abrir**, cerrar una ventana, o salir (**⌘Q**) descarten trabajo sin guardar en silencio — cada uno se detiene y pregunta primero si el diseño actual tiene cambios sin guardar:

- **Nuevo** ofrece la elección completa **Guardar / Descartar / Cancelar**: **Guardar** escribe tu trabajo primero, **Descartar** vacía el diseño sin guardar, y **Cancelar** da marcha atrás y deja todo como estaba.
- **Abrir** pregunta un sí/no más simple — seguir adelante y descartar los cambios sin guardar, o cancelar y quedarte en el diseño actual — ya que estás a punto de cargar otro archivo encima de ellos.
- Cerrar una ventana o salir de la app también ejecuta el aviso completo de **Guardar / Descartar / Cancelar** descrito arriba.

En la ventana de Nodos separada (que no tiene su propio archivo que guardar), **Nuevo** recurre a una simple confirmación de descarte — la opción completa de Guardar vive en la ventana de Modelado/principal, que es la dueña del documento.

## Las operaciones de archivo no saturan la pila de deshacer

Empezar un diseño nuevo o abrir uno reinicia el historial de deshacer en vez de añadirse a él — así que **Deshacer** después de un Abrir o Nuevo nunca revierte parcialmente al diseño *anterior*. Cada archivo que abres empieza con una pizarra limpia tanto en el historial de deshacer de Modelado como en el de Nodos.

## Autoguardado y recuperación

Locus mantiene una red de seguridad en segundo plano para cuando algo sale mal. Cada cierto tiempo escribe una **instantánea de recuperación** de tu trabajo actual, aparte. Esta instantánea **no** toca tu archivo `.locus` real — es una copia de seguridad separada, tomada en silencio mientras trabajas, así que tu archivo guardado solo cambia cuando *tú* lo guardas.

Con qué frecuencia se toma la instantánea lo fija el ajuste de **intervalo de autoguardado** en Ajustes, **120 segundos por defecto**. Consulta [Ajustes](preferences). El autoguardado es una **función con licencia** — funciona cuando tu copia de Locus tiene licencia.

Si la app se cierra alguna vez inesperadamente o falla, el **siguiente inicio te ofrece restaurar** el trabajo recuperado, así que un corte de luz o una sesión colgada no te cuesta los últimos minutos.

> [!IMPORTANT]
> La recuperación es una red de seguridad, no un sustituto de guardar. La instantánea solo ayuda después de un fallo, y solo cuando la función tiene licencia y está en funcionamiento — sigue guardando tu trabajo con **⌘S** mientras avanzas.

## Abrir reciente

El menú Archivo mantiene una lista de **Abrir reciente** con los diseños que has abierto últimamente, el más reciente primero. Es la forma más rápida de volver a lo que estabas trabajando, y encuentra esos archivos dondequiera que se guardaran.

## Añadir — combinar otro diseño

**Archivo ▸ Añadir…** trae el contenido de otro diseño `.locus` guardado *hacia dentro* del documento que ya tienes abierto, en vez de reemplazarlo. El diseño entrante llega envuelto en su propio grupo, nombrado según el archivo, así que se mantiene ordenado y es fácil de mover o borrar como una unidad.

Algunas cosas que vale la pena saber:

- La geometría dibujada a mano, basada en puntos, llega **en vivo y editable** — puedes seguir ajustándola.
- La geometría generada por nodos llega **congelada en su forma actual** — el grafo de nodos del otro diseño no se importa, solo la geometría resultante (de la misma forma que importar un SVG trae contornos, no una receta).
- Si algún nombre entrante choca con objetos que ya tienes, todo el diseño añadido recibe un único sufijo numérico para que nada colisione — tu trabajo existente nunca se renombra ni se altera.

Añadir es un solo paso de deshacer, y el grupo nuevo queda seleccionado al llegar, así que puedes reposicionarlo de inmediato.

> [!TIP]
> Añadir es la forma de construir un compuesto a partir de partes — trae un motivo que guardaste antes y colócalo junto a tu construcción actual. Es el homólogo en `.locus` de [importar obra SVG](import).

## En la versión de desarrollo para navegador

Si estás ejecutando Locus en un navegador en vez de en la app de escritorio, no hay paneles de archivo nativos. En su lugar la app guarda en una carpeta de proyecto local y enumera tus diseños guardados por nombre en el menú Archivo, donde Guardar, Nuevo y Abrir funcionan a partir de esa lista. Añadir funciona igual, con su propia lista junto a Abrir.

## Relacionado

- [El archivo .locus](locus-format)
- [Importar obra](import)
