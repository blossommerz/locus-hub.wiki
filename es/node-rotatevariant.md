<!-- breadcrumb -->
[Home](Home) › [Transformar](nodes-transform) › RotateVariant

‹ Anterior: [PlaceVariant](node-placevariant) | Siguiente: [MirrorVariant](node-mirrorvariant) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotatevariant.png" width="60" alt="Icono del nodo RotateVariant">&nbsp;&nbsp;&nbsp;RotateVariant (nodo)</h1>

*El gemelo rotacional de PlaceVariant: en cada sitio estampa una roseta rotacional cuya cada copia es un miembro independiente de una Colección, rotada alrededor de Base.*

<p align="center"><a href="../images/es/diagrams/node-rotatevariant.png"><img src="../images/es/diagrams/node-rotatevariant.png" width="334" alt="Diagrama del nodo RotateVariant"></a></p>

Conecta un campo Aleatorio Por punto a Índice y cada pétalo en cada sitio es una tirada nueva (p. ej. una hoja p6 donde cada tesela es aleatoria). Ángulo/Repetir/Añadir original dan forma a la roseta

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ RotateVariant


## Entradas

- **Colección** (cualquiera) — el conjunto de miembros entre los que elegir.
- **Puntos** (punto) — los sitios; en cada uno se estampa una roseta.
- **Punto base** (punto) — el lugar donde cada miembro gira y cae; por defecto, su centroide.
- **Ángulo°** (cualquiera) — grados por ranura de rotación; la copia k cae en k × Ángulo° (positivo gira en sentido horario).
- **Repetir** (número) — cuántas copias rotadas por roseta.
- **Añadir original** (activado/desactivado) — incluye también la elección sin rotar en la ranura 0.
- **Índice** (cualquiera) — qué miembro extrae cada ranura (base 0, con envolvente); un número, un campo por copia, o una **lista** (un índice por copia).

## Salidas

- **Geometría** (cualquiera) — las copias de la roseta como una lista, cada una su propio grupo.

## La entrada Índice — un miembro o una extracción por copia

**Índice** (de tipo *cualquiera*) elige qué miembro de la **Colección** se usa en cada copia de la roseta:

- **Un número** — todas las copias usan ese mismo miembro (base 0, con envolvente).
- **Un campo Aleatorio "Por punto"** — cada copia extrae su propio miembro de forma independiente, una variante nueva por sitio.

## Relacionados

- [Rotate](node-rotate) — la versión de una sola forma · [PlaceVariant](node-placevariant) · [MirrorVariant](node-mirrorvariant) · [RotateMirrorVariant](node-rotatemirrorvariant) — la misma idea colocada, reflejada, o ambas cosas.
- [Collect](node-collect) — construye la Colección · [Random](node-random) — un miembro distinto por copia mediante **Índice** · [Lists & collections](lists-collections)
