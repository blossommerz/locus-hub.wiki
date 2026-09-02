<!-- breadcrumb -->
[Inicio](Home) › [Transformar](nodes-transform) › Colocar

‹ Anterior: [Matriz: dirigida](node-array-directed) | Siguiente: [PlaceVariant](node-placevariant) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-place.png" width="60" alt="Icono del nodo Colocar">&nbsp;&nbsp;&nbsp;Colocar (nodo)</h1>

*Estampa una copia de una geometría sobre cada punto de una lista; su Punto base cae sobre cada punto (centroide si no está conectado).*

<p align="center"><a href="../images/es/diagrams/node-place-effect.png"><img src="../images/es/diagrams/node-place-effect.png" width="540" alt="Efecto de Colocar: una geometría en forma de L estampada sin cambios sobre cada punto de una cuadrícula de 3 por 2, el original en tinta neutra y las copias colocadas en acento, cada una cayendo por su punto base."></a></p>

<p align="center"><a href="../images/es/diagrams/node-place.png"><img src="../images/es/diagrams/node-place.png" width="334" alt="Diagrama del nodo Colocar"></a></p>

Rotación/Escala se aplican alrededor del punto base y cada una toma un número o un Campo de valores (muestreado donde cae la copia)

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ Colocar


## Entradas

- **Geometría** (cualquiera) — la forma a estampar sobre cada punto.
- **Puntos** (punto) — los sitios objetivo; una copia cae en cada uno.
- **Punto base** (punto) — el lugar de la fuente que cae sobre cada punto; por defecto el centroide.
- **Rotación°** (cualquiera) — gira alrededor del punto base antes del movimiento; un número, un campo de valores muestreado donde cae la copia, o una **lista** (uno por copia).
- **Escala** (cualquiera) — redimensiona alrededor del punto base antes del movimiento; un número, un campo de valores muestreado donde cae la copia, o una **lista** (uno por copia).

## Salidas

- **Geometría** (cualquiera) — las copias estampadas como una lista, cada una su propio grupo.

## Rotación° y Escala — número frente a campo

Tanto **Rotación°** como **Escala** están tipadas *cualquiera* y se aplican alrededor del punto base de la copia antes de moverla:

- **Un número** — la misma rotación / escala para cada copia.
- **Un campo de valores** — muestreado en cada **punto objetivo**, así que cada copia gira o se redimensiona según la imagen donde cae.

## Relacionado

- [PlaceVariant](node-placevariant) — estampa un miembro distinto de una Colección en cada sitio en lugar de una forma fija.
- [Nodos de transformación](nodes-transform)
