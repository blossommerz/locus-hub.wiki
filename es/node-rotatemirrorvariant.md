<!-- breadcrumb -->
[Home](Home) › [Transformar](nodes-transform) › RotateMirrorVariant

‹ Anterior: [MirrorVariant](node-mirrorvariant) | Siguiente: [Deformación polar](node-polar-warp) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotatemirrorvariant.png" width="60" alt="Icono del nodo RotateMirrorVariant">&nbsp;&nbsp;&nbsp;RotateMirrorVariant (nodo)</h1>

*El gemelo diédrico: en cada sitio una roseta rotacional reflejada (caleidoscopio) cuya cada copia es un miembro independiente de una Colección — cada ranura de rotación recibe la tesela Y su reflexión.*

<p align="center"><a href="../images/es/diagrams/node-rotatemirrorvariant.png"><img src="../images/es/diagrams/node-rotatemirrorvariant.png" width="334" alt="Diagrama del nodo RotateMirrorVariant"></a></p>

Conecta un campo Aleatorio Por punto a Índice para una tirada nueva por copia. Repetir 1/2/3/5 da los grupos D2/D3/D4/D6 (pmm…cmm / p3m / p4m / p6m)

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ RotateMirrorVariant


## Entradas

- **Colección** (cualquiera) — el conjunto de miembros entre los que elegir.
- **Puntos** (punto) — los sitios; en cada uno se estampa una roseta reflejada.
- **Punto base** (punto) — el lugar donde cada miembro se refleja, gira y cae; por defecto, su centroide.
- **Ángulo°** (cualquiera) — grados por ranura de rotación; la copia k cae en k × Ángulo° (positivo gira en sentido horario).
- **Repetir** (número) — ranuras de rotación por roseta; 1/2/3/5 da D2/D3/D4/D6.
- **Añadir original** (activado/desactivado) — incluye también la ranura sin rotar en 0.
- **Eje A** (punto) — primer punto que define el eje de reflexión; mantenlo en la base.
- **Eje B** (punto) — segundo punto que define el eje de reflexión.
- **Índice** (cualquiera) — qué miembro extrae cada copia (base 0, con envolvente); un número, un campo por copia, o una **lista** (un índice por copia).

## Salidas

- **Geometría** (cualquiera) — las copias de la roseta reflejada como una lista, cada una su propio grupo.

## La entrada Índice — un miembro o una extracción por copia

**Índice** (de tipo *cualquiera*) elige qué miembro de la **Colección** se usa en cada copia de la roseta caleidoscópica:

- **Un número** — todas las copias usan ese mismo miembro (base 0, con envolvente).
- **Un campo Aleatorio "Por punto"** — cada copia extrae su propio miembro de forma independiente.

## Relacionados

- [PlaceVariant](node-placevariant) · [RotateVariant](node-rotatevariant) · [MirrorVariant](node-mirrorvariant) — las variantes más simples; esta combina rotación y reflexión en una roseta diédrica.
- [Collect](node-collect) — construye la Colección · [Random](node-random) — un miembro distinto por copia mediante **Índice** · [Lists & collections](lists-collections)
