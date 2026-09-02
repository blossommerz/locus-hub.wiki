<!-- breadcrumb -->
[Inicio](Home) › [Transformar](nodes-transform) › MirrorVariant

‹ Anterior: [RotateVariant](node-rotatevariant) | Siguiente: [RotateMirrorVariant](node-rotatemirrorvariant) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-mirrorvariant.png" width="60" alt="Icono del nodo MirrorVariant">&nbsp;&nbsp;&nbsp;MirrorVariant (nodo)</h1>

*El gemelo de reflexión de PlaceVariant: en cada sitio un par reflejado cuyo original y reflexión son cada uno un miembro independiente de una Colección, a través de un Eje (Eje A→Eje B).*

<p align="center"><a href="../images/es/diagrams/node-mirrorvariant.png"><img src="../images/es/diagrams/node-mirrorvariant.png" width="334" alt="Diagrama del nodo MirrorVariant"></a></p>

Conecta un campo Aleatorio Por punto a Índice para una tirada nueva por copia; Añadir original conserva el original sin reflejar. Cubre los grupos de reflexión pura (pm/pg/cm)

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ MirrorVariant


## Entradas

- **Colección** (cualquiera) — el conjunto de miembros entre los que elegir.
- **Puntos** (punto) — los sitios objetivo; en cada uno cae un par reflejado.
- **Punto base** (punto) — el lugar de cada miembro que cae sobre el sitio; por defecto su centroide.
- **Eje A** (punto) — primer punto que define el eje de reflexión; mantenlo a través de la base.
- **Eje B** (punto) — segundo punto que define el eje de reflexión.
- **Añadir original** (activado/desactivado) — también conserva el original sin reflejar junto al reflejo.
- **Índice** (cualquiera) — qué miembro toma cada copia (base 0, con envolvente); un número, un campo por copia, o una **lista** (un índice por copia).

## Salidas

- **Geometría** (cualquiera) — los pares reflejados como una lista, cada copia su propio grupo.

## La entrada Índice — un miembro o una tirada por copia

**Índice** (tipado *cualquiera*) elige qué miembro de la **Colección** se usa para cada elemento del par reflejado:

- **Un número** — ambos usan ese único miembro (base 0, con envolvente).
- **Un campo Aleatorio "Por punto"** — cada copia elige su propio miembro de forma independiente.

## Relacionado

- [Reflejar](node-mirror) — la versión de una sola forma · [PlaceVariant](node-placevariant) · [RotateVariant](node-rotatevariant) · [RotateMirrorVariant](node-rotatemirrorvariant) — la misma idea colocada, rotada, o ambas.
- [Recopilar](node-collect) — construye la Colección · [Aleatorio](node-random) — un miembro distinto por copia mediante **Índice** · [Listas y colecciones](lists-collections)
