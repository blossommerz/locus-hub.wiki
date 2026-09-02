<!-- breadcrumb -->
[Inicio](Home) › [Imagen y campos](nodes-image-fields) › Mapeador de curva

‹ Anterior: [Muestrear imagen](node-image-sample) | Siguiente: [Combinar](nodes-combine) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-graph-mapper.png" width="60" alt="Icono del nodo Mapeador de curva">&nbsp;&nbsp;&nbsp;Mapeador de curva (nodo)</h1>

*Remapea un valor (o un campo) a través de una curva editable al estilo Curvas de Photoshop; arrastra puntos en el nodo, escala a Salida Mín/Máx.*

<p align="center"><a href="../images/es/diagrams/node-graph-mapper-effect.png"><img src="../images/es/diagrams/node-graph-mapper-effect.png" width="360" alt="Una curva de remapeo en un cuadro de gráfico: el eje de entrada va de 0 a 1, el eje de salida de Salida Mín a Salida Máx, con puntos de control arrastrables sobre una curva en S."></a></p>

<p align="center"><a href="../images/es/diagrams/node-graph-mapper.png"><img src="../images/es/diagrams/node-graph-mapper.png" width="334" alt="Diagrama del nodo Mapeador de curva"></a></p>

**Categoría:** [Imagen y campos](nodes-image-fields) · **Menú Añadir:** Imagen y campos ▸ Mapeador de curva


## Entradas

- **Entrada** (cualquiera) — el número o campo a remapear a través de la curva.
- **Salida mín.** (número) — el extremo inferior del rango de salida.
- **Salida máx.** (número) — el extremo superior del rango de salida.
- **Vista previa** (activado/desactivado) — activa o desactiva la vista previa de la curva in situ.

## Salidas

- **Salida** (cualquiera) — el valor o campo remapeado.

## La entrada Entrada — un valor o un campo

**Entrada** es de tipo *cualquiera*:

- **Un solo número** — remapeado a través de la curva y devuelto como un número (escalado a Salida Mín / Máx).
- **Un campo de valores** — la curva se compone dentro del campo, así todo un campo guiado por imagen sale remapeado, listo para una entrada compatible con campos como el Radio de un Círculo o el Ángulo° de Rotar.

## Relacionados

- [Muestrear imagen](node-image-sample) — el campo de imagen que esto remapea · [Aleatorio](node-random) — otra fuente de campo de valores.
- [Nodos compatibles con campos](field-nodes) — qué entradas pueden leer un campo · [El proceso de semitonos](pipeline)
