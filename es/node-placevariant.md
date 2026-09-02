<!-- breadcrumb -->
[Inicio](Home) › [Transformar](nodes-transform) › PlaceVariant

‹ Anterior: [Colocar](node-place) | Siguiente: [RotateVariant](node-rotatevariant) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-placevariant.png" width="60" alt="Icono del nodo PlaceVariant">&nbsp;&nbsp;&nbsp;PlaceVariant (nodo)</h1>

*Estampa un miembro de una Colección en cada sitio, elegido por Índice (base 0, con envolvente).*

<p align="center"><a href="../images/es/diagrams/node-placevariant-effect.png"><img src="../images/es/diagrams/node-placevariant-effect.png" width="540" alt="Efecto de PlaceVariant: una colección de 3 miembros (triángulo, cuadrado, pentágono, indexados 0-1-2) estampada un miembro por sitio a lo largo de una cuadrícula de 3 por 2, el índice cíclico así cada sitio recibe una variante distinta."></a></p>

<p align="center"><a href="../images/es/diagrams/node-placevariant.png"><img src="../images/es/diagrams/node-placevariant.png" width="334" alt="Diagrama del nodo PlaceVariant"></a></p>

Conecta un campo Aleatorio Por punto a Índice para una variante distinta por sitio (una tesela por celda de la retícula); un número simple da a cada sitio el mismo miembro. Rotación/Escala cada una toma un número o un campo de valores muestreado donde cae la copia

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ PlaceVariant


## Entradas

- **Colección** (cualquiera) — el conjunto de miembros entre los que elegir.
- **Puntos** (punto) — los sitios objetivo; un miembro cae en cada uno.
- **Índice** (cualquiera) — qué miembro estampar (base 0, con envolvente); un número, un campo para una tirada por sitio, o una **lista** (un índice por sitio).
- **Punto base** (punto) — el lugar del miembro elegido que cae sobre cada sitio; por defecto su centroide.
- **Rotación°** (cualquiera) — gira alrededor de la base antes del movimiento; un número, un campo de valores muestreado donde cae la copia, o una **lista** (uno por copia).
- **Escala** (cualquiera) — redimensiona alrededor de la base antes del movimiento; un número, un campo de valores muestreado donde cae la copia, o una **lista** (uno por copia).

## Salidas

- **Geometría** (cualquiera) — las copias estampadas como una lista, cada una su propio grupo.

## La entrada Índice — un miembro o una tirada por sitio

**Índice** (tipado *cualquiera*) elige qué miembro de la **Colección** conectada recibe cada sitio:

- **Un número** — cada sitio estampa ese único miembro (base 0; con envolvente, y los negativos cuentan desde el final).
- **Un campo Aleatorio "Por punto"** — cada sitio elige su propio índice de forma independiente, así que cada celda de la retícula recibe una variante distinta.
- **Cualquier otro campo de valores** — muestreado por sitio, así que un patrón espacial elige el miembro.

**Rotación°** y **Escala** se comportan como las de [Colocar](node-place): un número se aplica de manera uniforme, un campo de valores se muestrea donde cae cada copia.

## Relacionado

- [Colocar](node-place) — la versión de una sola forma · [RotateVariant](node-rotatevariant) · [MirrorVariant](node-mirrorvariant) · [RotateMirrorVariant](node-rotatemirrorvariant) — la misma idea con rotación y reflexión.
- [Recopilar](node-collect) — construye la Colección · [Aleatorio](node-random) — un miembro distinto por sitio mediante **Índice** · [Listas y colecciones](lists-collections)
