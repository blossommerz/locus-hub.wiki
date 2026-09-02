<!-- breadcrumb -->
[Inicio](Home) › [Transformar](nodes-transform) › Rotar

‹ Anterior: [Trasladar XY](node-translate-xy) | Siguiente: [Escalar](node-scale) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotate.png" width="60" alt="Icono del nodo Rotar">&nbsp;&nbsp;&nbsp;Rotar (nodo)</h1>

*N copias rotadas de geometría alrededor de un punto central; o conecta un Campo de valores a Ángulo para rotar cada elemento en su sitio según la imagen (un campo de flujo/orientación).*

<p align="center"><a href="../images/es/diagrams/node-rotate-effect.png"><img src="../images/es/diagrams/node-rotate-effect.png" width="420" alt="Una forma en L a las 9 en punto rotada en sentido horario alrededor de un centro en pasos de 90 grados."></a></p>

<p align="center"><a href="../images/es/diagrams/node-rotate.png"><img src="../images/es/diagrams/node-rotate.png" width="334" alt="Diagrama del nodo Rotar"></a></p>

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ Rotar


## Entradas

- **Geometría** (cualquiera) — la forma a rotar.
- **Centro** (punto) — el pivote alrededor del cual giran las copias.
- **Ángulo°** (cualquiera) — grados por paso (positivo gira en sentido horario); un número para la matriz, un campo de valores para girar cada elemento en su sitio, o una **lista** (un ángulo por elemento).
- **Repetir** (número) — cuántas copias rotadas hacer; la copia k gira k × Ángulo°.
- **Añadir original** (activado/desactivado) — también conserva el original junto a las copias.

## Salidas

- **Geometría** (cualquiera) — las copias rotadas como una lista, cada una su propio grupo.

## La entrada Ángulo° — número frente a campo

**Ángulo°** está tipada *cualquiera*, y todo el nodo cambia de comportamiento con ella:

- **Un número** — la matriz rotacional: **Repetir** copias de la geometría, cada una girada un Ángulo° más alrededor del punto **Centro** (**Añadir original** conserva el original junto a ellas).
- **Un campo de valores** — cada elemento se rota en cambio **en su sitio**, alrededor de su propio centroide, según el valor del campo ahí. **Repetir**, **Centro** y **Añadir original** se ignoran — esto es un campo de flujo/orientación a partir de una imagen. (Un elemento con simetría rotacional como un círculo no muestra cambio.)

## Relacionado

- **En la vista de modelado:** [Rotar](transform-rotate) — aplica la misma rotación directamente en el lienzo.
- [RotateVariant](node-rotatevariant) — convierte un miembro distinto de una Colección en cada ranura de rotación en lugar de una forma fija.
- [Nodos de transformación](nodes-transform)
