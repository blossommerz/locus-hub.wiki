<!-- breadcrumb -->
[Inicio](Home) › [Primitivas](nodes-primitives) › Rectángulo: Dirigido

‹ Anterior: [Rectángulo: Alineado a ejes](node-rectangle-xy-aligned) | Siguiente: [Cuadrado](node-square) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rectangle-directed.png" width="60" alt="Icono del nodo Rectángulo: Dirigido">&nbsp;&nbsp;&nbsp;Rectángulo: Dirigido (nodo)</h1>

*Un rectángulo a partir de una arista y un ancho perpendicular — en cualquier ángulo.*

<p align="center"><a href="../images/es/diagrams/node-rectangle-directed.png"><img src="../images/es/diagrams/node-rectangle-directed.png" width="334" alt="Diagrama del nodo Rectángulo: Dirigido"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Rectángulo: Dirigido

**Esquina 1** y **Esquina 2** fijan una arista — la línea base — y el rectángulo se construye perpendicular a ella, así que inclinar esa arista inclina todo el rectángulo. Qué tan lejos queda la arista opuesta de la línea base es el **ancho**. Empareja las listas de esquinas índice a índice, un rectángulo por par. Para un rectángulo vertical que nunca se inclina, usa [Rectángulo: Alineado a ejes](node-rectangle-xy-aligned).

## Fijando el ancho

La única entrada **Ancho** fija la arista lejana, y *cómo* depende de qué conectes — un punto, un número, o un campo de valores.

### A través de un punto

<p align="center"><a href="../images/es/diagrams/node-rectangle-directed-through.png"><img src="../images/es/diagrams/node-rectangle-directed-through.png" width="380" alt="Ancho desde un punto conectado a la entrada Ancho"></a></p>

Conecta un **punto** a **Ancho** y la arista lejana se coloca de manera que pase por él — el ancho se convierte en la distancia perpendicular de la línea base a ese punto. Recurre a esto cuando el rectángulo necesita alcanzar un lugar específico. Un punto conectado tiene prioridad; en caso contrario se lee un número o un campo.

### Un número

<p align="center"><a href="../images/es/diagrams/node-rectangle-directed-width-number.png"><img src="../images/es/diagrams/node-rectangle-directed-width-number.png" width="380" alt="Ancho desde un número"></a></p>

Conecta un número a **Ancho** — escrito, o desde un [Deslizador](node-slider) o [Número](node-number). Cada rectángulo obtiene ese ancho perpendicular fijo; un valor negativo lo construye al otro lado de la línea base.

### Un campo de valores

<p align="center"><a href="../images/es/diagrams/node-rectangle-directed-width-field.png"><img src="../images/es/diagrams/node-rectangle-directed-width-field.png" width="380" alt="Ancho desde un campo de valores"></a></p>

Conecta un campo de valores a **Ancho** (por ejemplo [Muestrear imagen](node-image-sample) → [Mapeador de curva](node-graph-mapper)). El ancho de cada rectángulo se muestrea del campo en el punto medio de su línea base, así que una fila de líneas base se convierte en barras cuyas alturas leen la imagen.

## Entradas

- **Esquina 1** (punto) / **Esquina 2** (punto) — la arista de línea base.
- **Ancho** (cualquiera) — fija la arista lejana de cuatro maneras: un **punto** (la arista pasa por él), un **número** (en **mm**), un **campo de valores**, o una **lista** (un ancho por rectángulo). Las listas de puntos y números se emparejan con las esquinas índice a índice.

## Salidas

- **Geometría** (región) — un rectángulo por par de esquinas.

## Relacionado

- **En la vista de modelado:** [Rectángulo (dirigido)](draw-rect-directed) — dibuja el mismo rectángulo directamente en el lienzo.
- [Muestrear imagen](node-image-sample) · [Mapeador de curva](node-graph-mapper) — fuentes de campo de valores para la entrada **Ancho** (barras guiadas por imagen).
- [Nodos compatibles con campos](field-nodes) — qué entradas pueden leer un campo · [El pipeline de semitono](pipeline)
