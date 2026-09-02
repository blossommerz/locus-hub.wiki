<!-- breadcrumb -->
[Home](Home) › Importar obras

‹ Anterior: [Exportar DXF](export-dxf) | Siguiente: [Control de versiones](versioning) ›

# Guardado, exportación y archivos

<!-- /breadcrumb -->

# Importar obras

*Trae arte vectorial SVG a un diseño como geometría de Locus sobre la que puedes construir.*

Puedes traer arte vectorial existente a un diseño y tratarlo como geometría de Locus real — algo sobre lo que construir, ajustar y trabajar junto a tu propia construcción.

## Importar SVG

Elige **Archivo ▸ Importar ▸ SVG** (también disponible en la paleta de comandos como *Importar: archivo SVG…*). Los trazados de la obra entran como geometría de Locus: las líneas se quedan como líneas, los círculos y arcos circulares llegan exactos, y las curvas Bézier entran como curvas verdaderas.

La importación se encuadra en la vista en cuanto llega, y un mensaje breve informa de cuántas formas entraron y si algo necesitó aproximarse.

### Importación de precisión total

Las coordenadas de la obra se traen con **precisión total** — los puntos a lo largo de cada curva nunca se redondean. Esto importa para patrones ajustados y entrelazados: las esquinas que debían encontrarse siguen encontrándose exactamente después de la importación, así que nada se separa en las costuras.

> [!NOTE]
> Un arco genuinamente elíptico o rotado es el único caso que no puede pasar como curva exacta — llega como un contorno fino de muchos puntos en su lugar, y el mensaje de importación te avisa cuando eso ocurre.

### Las capas se convierten en grupos

Las capas SVG se conservan. Cada capa (y cada subcapa anidada) entra como un **grupo con nombre**, con el anidamiento intacto, y toda la importación queda envuelta en un grupo con el nombre del archivo. Eso mantiene una pieza de varias capas organizada exactamente como se creó, y puedes desagruparla si prefieres trabajar de forma plana.

### Construir sobre arte importado

Los trazados importados no son solo un fondo estático — participan en tu construcción:

- Cada vértice definitorio de la obra recibe un **punto de referencia** al que puedes ajustar y desde el que puedes construir (segmentos, círculos, puntos medios, intersecciones, etc.). Estos puntos están ocultos por defecto para evitar desorden, pero son reales — activa la visibilidad de un trazado para revelarlos.
- Puedes tomar **intersecciones explícitas** entre un trazado importado y tu propia geometría de construcción, de la misma forma en que intersecas dos objetos cualesquiera. Elige el trazado y el otro objeto y coloca la intersección donde se crucen.

> [!TIP]
> Importar arte no lo remodela — los trazados entran ya fijados. Usa los puntos de referencia y las intersecciones para construir *alrededor* y *a partir* de la obra, en lugar de editar las propias curvas de la obra.

## Importar DXF

> [!CAUTION]
> **Confirma contra la versión actual**
> La **importación** de DXF está planeada pero no confirmada como implementada. La *exportación* de DXF funciona hoy (consulta [Exportar DXF](export-dxf)), y la importación de DXF está en la hoja de ruta, pero en el momento de escribir esto puede no estar disponible en tu versión. Comprueba la ventana Acerca de para ver tu versión y confirma contra la versión actual antes de confiar en ello. Para traer arte externo ahora mismo, usa la **importación SVG** de arriba.

## Imágenes ráster

Para colocar una foto o un escaneado como fondo de calco en lugar de como geometría, usa una [imagen de referencia](reference-images) en su lugar — esas son para calcar por encima y nunca se convierten en trazados cortables.

## Relacionado

- [Exportar SVG](export-svg)
- [Guardar y abrir](save-open)
