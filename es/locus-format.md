<!-- breadcrumb -->
[Home](Home) › El archivo .locus

‹ Anterior: [Nodos que entienden campos](field-nodes) | Siguiente: [Guardar y abrir](save-open) ›

# Guardado, exportación y archivos

<!-- /breadcrumb -->

# El archivo .locus

*Qué guarda Locus Studio en un diseño guardado, y por qué se vuelve a abrir exactamente como lo dejaste.*

Un diseño de Locus se guarda en un único archivo autocontenido. Un archivo contiene todo sobre el diseño — nada vive en un archivo complementario o una biblioteca separada que tengas que mantener junto a él.

## Qué contiene

Un archivo `.locus` almacena tres cosas juntas:

- **Tu construcción** — cada punto, línea, círculo, arco, región y booleano que has dibujado, exactamente como se colocó.
- **Tu grafo de nodos** — el lado generador del diseño: los nodos y los cables entre ellos.
- **El puente entre ambos** — los enlaces que registran qué salida de nodo produjo qué pieza de geometría en el dibujo.

Como los tres viajan juntos, un diseño guardado es completo por sí mismo. Puedes moverlo, respaldarlo, o entregarlo a otra máquina, y se vuelve a abrir como un documento íntegro.

## Reevaluación al abrir

Todo lo que generan tus nodos se recalcula cuando abres el archivo. El resultado almacenado es lo que ves de inmediato, pero el grafo de nodos se reevalúa para que el diseño vuelva a estar vivo en el momento en que carga — listo para ajustar, no congelado.

Por eso un patrón generado vuelve correcto incluso después de ediciones en otra parte del grafo de nodos: el archivo recuerda la receta, no solo la imagen.

## La extensión de archivo

Los diseños nuevos se guardan con la extensión **`.locus`**.

Los diseños más antiguos guardados como **`.locus.json`** se siguen abriendo con normalidad — no necesitas convertirlos. Cuando guardes de nuevo un archivo así, conserva el nombre que prefieras; ambos se reconocen.

> [!TIP]
> Trata el archivo `.locus` como el maestro. Exportaciones como SVG o DXF son instantáneas unidireccionales y aplanadas para salida — no llevan de vuelta tu construcción ni tu grafo de nodos. Conserva el `.locus` si vas a querer editar el diseño más adelante. Consulta [Exportar SVG](export-svg) y [Exportar DXF](export-dxf).

## Relacionado

- [Guardar y abrir](save-open)
- [Control de versiones](versioning)
