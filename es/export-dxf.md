<!-- breadcrumb -->
[Home](Home) › Exportar DXF

‹ Anterior: [Exportar SVG](export-svg) | Siguiente: [Importar obras](import) ›

# Guardar, exportar y archivos

<!-- /breadcrumb -->

# Exportar DXF

*Exporta tu diseño como DXF para CAD, CAM e intercambio con máquinas.*

DXF es el formato de intercambio habitual para herramientas de CAD y CAM y muchos controladores de máquina. Locus puede exportar tu selección como DXF en dos variantes, para que puedas ajustarte al software o la máquina que haya al otro lado.

## Cómo exportar

Selecciona lo que quieras, luego elige **Archivo ▸ Exportar ▸ DXF** y elige una variante. Igual que con SVG, solo se exportan los objetos seleccionados, y el archivo se escribe directamente en el disco — un panel nativo de Guardar en la app de escritorio (Finder en macOS, el Explorador de archivos en Windows), o una descarga directa en el navegador. La exportación está en milímetros.

## Las dos variantes

- **R12** — la variante más antigua y de mayor compatibilidad. Elige esta para la máxima compatibilidad con software CAD/CAM antiguo y controladores de máquina. Los trazados curvos (elipses y curvas Bézier) llegan como contornos finos de múltiples puntos en lugar de curvas verdaderas.
- **R2000** — una variante más nueva que mantiene las curvas **exactas**: las elipses siguen siendo elipses y las curvas Bézier siguen siendo splines verdaderas. Elige esta cuando tu herramienta de destino entienda DXF moderno y quieras la geometría más suave posible.

> [!TIP]
> Si no estás segura de qué acepta la máquina receptora, empieza con **R12** — es la opción segura y universal. Sube a **R2000** cuando necesites que las curvas se mantengan matemáticamente exactas y sepas que el otro lado lo admite.

## Las capas se conservan

El nombre del grupo de nivel superior de cada objeto se convierte en su **capa** en el archivo DXF. Organizar tu trabajo en grupos con nombre antes de exportar te da un archivo ordenado y organizado en capas del lado de CAD/CAM — sin ningún paso adicional.

## Grupos, color y cobertura

Los grupos se exportan como **bloques** DXF dentro de su capa, así que el archivo conserva la jerarquía que construiste. Cada entidad lleva su propio **color**, y los valores angulares usan un glifo de grado apropiado. Igual que con SVG, los **puntos** y las **cotas** también se conservan — no solo las formas cerradas.

**Las cotas** se exportan como geometría consolidada — líneas de extensión, línea de cota, texto de valor y puntas de flecha rellenas — todo colocado en una capa dedicada **`Annotations`**, para que la máquina pueda ignorar esa capa mientras corta. Las puntas de flecha son formas rellenas reales (no marcadores), igual que la exportación SVG; una línea de cota discontinua se convierte en sólida en DXF (la forma que leen LightBurn e Illustrator), así que conserva los discontinuos para SVG si los necesitas.

## Cuándo elegir DXF en vez de SVG

- Tu software de CAD o CAM espera DXF (muchos lo hacen).
- Tu máquina o herramienta de CAD lee DXF pero no SVG.
- Quieres la geometría organizada en capas con nombre para una cadena de herramientas posterior.

Para la mayoría de los usos y para entregar arte a herramientas de ilustración, [SVG](export-svg) suele ser más sencillo. Ambos salen exactos y en milímetros — la elección depende de lo que prefiera el otro programa.

> [!NOTE]
> También puedes exportar la geometría de un solo nodo directamente: haz clic derecho en un nodo y elige **Exportar como… ▸ DXF (polilínea)** o **DXF (spline)**, sin realizarlo primero sobre el dibujo.

## Exportación en negro de línea fina

La opción de Ajustes **Exportación en negro de línea fina** se aplica tanto a DXF como a SVG: con ella activada, cada entidad exportada sale como una sola línea negra fina sin relleno ni grosor — la forma que espera una cortadora o un plóter. Consulta [Exportación en negro de línea fina](export-svg#hairline-black-export).

## Relacionado

- [Exportar SVG](export-svg)
- [Importar obras](import)
