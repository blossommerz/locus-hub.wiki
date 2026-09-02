<!-- breadcrumb -->
[Home](Home) › Exportar SVG

‹ Anterior: [Guardar y abrir](save-open) | Siguiente: [Exportar DXF](export-dxf) ›

# Guardar, exportar y archivos

<!-- /breadcrumb -->

# Exportar SVG

*Exporta trazados vectoriales exactos a partir de una selección.*

Locus exporta tu geometría como SVG limpio y exacto — el tipo de archivo vectorial limpio que otras herramientas quieren. Las curvas siguen siendo curvas; nada se trocea en pequeños segmentos rectos a tus espaldas.

## Cómo exportar

Selecciona los objetos que quieras, luego elige **Archivo ▸ Exportar ▸ SVG** (dentro del grupo Exportar del menú Archivo). Se te pedirá un nombre de archivo, y el archivo se escribe directamente en el disco — en la app de escritorio mediante un panel nativo de Guardar (Finder en macOS, el Explorador de archivos en Windows), en el navegador como una descarga directa.

Solo se exporta lo que has **seleccionado**. Los grupos se expanden a sus miembros automáticamente, así que seleccionar un grupo exporta todo lo que hay dentro.

## Trazados exactos, no facetas

Cada forma se escribe en su forma vectorial verdadera:

- Los **segmentos** se exportan como líneas.
- Los **círculos** se exportan como círculos reales.
- Los **arcos** se exportan como arcos reales.
- Las **regiones y booleanos** se exportan como trazados de contorno exactos (el contorno de un círculo completo se reduce de nuevo a un simple círculo).

El resultado se mide en **milímetros**, así que encaja en cualquier flujo de trabajo a tamaño real. Como los trazados son exactos en lugar de facetados, las aristas salen suaves — esto es lo que mantiene alta la calidad de salida.

> [!NOTE]
> Un par de tipos de objeto no se pueden exportar y simplemente se omiten: **puntos**, **líneas infinitas** y **rayos**. Un recuento de lo omitido vuelve junto con la exportación, así que sabrás si se quedó algo fuera. Los arcos elípticos son la única excepción a "exacto" — llegan como una curva fina de múltiples puntos.

## Los rellenos también se exportan

Las formas cerradas llevan su **relleno** al SVG. Un círculo, elipse o región rellenos se exportan con su color de relleno, y su opacidad viene incluida como un atributo `fill-opacity` (escrito solo cuando está por debajo de completa). Las formas abiertas no tienen nada que rellenar y se exportan solo como trazos.

> [!NOTE]
> Cada contorno de región se exporta como su propio trazado, así que un **hueco de diferencia booleana** se rellenaría sólido en lugar de perforar. Para un solo círculo relleno o una región simple — el caso habitual — el relleno sale exactamente como lo ves.

## Grupos y capas en el archivo

Tu estructura se traslada a la exportación: un grupo se convierte en un `<g>` anidado en el SVG, alojado dentro de su capa, así que el archivo se abre con la misma jerarquía que construiste en lugar de una pila plana de trazados. Y no son solo las formas cerradas — los **puntos** llegan como pequeñas marcas circulares, y las **cotas también se exportan** (ver abajo).

## Las cotas se exportan como anotaciones

Las cotas se exportan como geometría real y consolidada — líneas de extensión, la línea de cota, el texto de valor y las puntas de flecha, todo junto — anidado bajo un único grupo de nivel superior **`Annotations`**. Dos cosas las hacen portables:

- **Las puntas de flecha se consolidan como formas rellenas reales**, no como elementos `<marker>` de SVG. Los marcadores son una comodidad exclusiva de la web que se importa con pérdidas en Illustrator y no sobrevive a los importadores de DXF ni de láser; un triángulo relleno consolidado (o una flecha abierta / marca) va y vuelve sin cambios. El estilo de la punta, el activado/desactivado por extremo y el tamaño provienen del ajuste **Puntas** de la cota — consulta [Cotas](dimensions).
- **Se sitúan en su propia capa `Annotations`**, para que una cadena de herramientas de corte o trazado pueda simplemente ignorarlas mientras tu geometría se corta.

Una línea de cota discontinua se respeta en SVG; [DXF](export-dxf) la convierte en sólida.

## Las imágenes de referencia no se exportan

Cualquier imagen de referencia que hayas colocado como fondo es solo una ayuda de calco — nunca aparece en el SVG exportado. Obtienes solo la geometría vectorial, lista para usar. Consulta [imágenes de referencia](reference-images).

## Exportar la salida de un solo nodo

No tienes que realizar un nodo sobre el dibujo primero para exportarlo. Haz clic derecho en un nodo y elige **Exportar como… ▸ SVG** para exportar la geometría de ese nodo directamente desde el grafo de nodos — útil para sacar una sola pieza generada.

> [!TIP]
> Elige SVG para la mayoría de los usos y para entregar arte a otras apps. Si estás alimentando software de CAD o CAM, [DXF](export-dxf) suele ser la opción más adecuada.

## Exportación en negro de línea fina

Para cortar y trazar, activa **Exportación en negro de línea fina** en Ajustes — cubre tanto **SVG como DXF**. Con ella activada, cada trazado exportado pierde su relleno, color de trazo y grosor de trazo y sale como una sola **línea negra fina** — la forma que espera una cortadora láser o un plóter de pluma, en lugar de tus tintas en pantalla. Se aplica tanto a la exportación de todo el modelo como a la [exportación de un solo nodo](#exporting-a-single-nodes-output) por igual.

## Relacionado

- [Exportar DXF](export-dxf)
- [El archivo .locus](locus-format)
