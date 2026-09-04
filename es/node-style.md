<!-- breadcrumb -->
[Home](Home) › [Visualización](nodes-display) › Estilo

‹ Anterior: [Display](nodes-display) | Siguiente: [Preview](node-preview) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-style.png" width="60" alt="Icono del nodo Estilo">&nbsp;&nbsp;&nbsp;Estilo (nodo)</h1>

*Estampa Relleno / Trazo / Ancho de trazo sobre la geometría; viaja a través de las transformaciones y se materializa con la forma en el modelo (Ancho de trazo 0 = sin trazo).*

<p align="center"><a href="../images/es/diagrams/node-style-effect.png"><img src="../images/es/diagrams/node-style-effect.png" width="560" alt="Efecto de Estilo: un polígono relleno de blanco liso se convierte en una forma con relleno dorado y contorno terracota, con las entradas Relleno, Trazo y Ancho de trazo señaladas sobre el resultado estilizado."></a></p>

<p align="center"><a href="../images/es/diagrams/node-style.png"><img src="../images/es/diagrams/node-style.png" width="334" alt="Diagrama del nodo Estilo"></a></p>

**Categoría:** [Visualización](nodes-display) · **Menú Añadir:** Visualización ▸ Estilo


## Entradas

- **Geometría** (cualquiera) — la forma sobre la que estampar el estilo.
- **Relleno** (color) — tiñe el interior de la región. Un color con menos de opacidad completa (su Alfa en el selector del nodo [Color](node-color)) se representa translúcido.
- **Trazo** (color) — colorea el contorno o la curva abierta. Mismo comportamiento de alfa que Relleno: un color de trazo translúcido se representa translúcido.
- **Ancho de trazo** (número) — el ancho del trazo en mm; 0 = sin trazo.
- **Guion** (número) — la longitud del guion en mm; 0 lo deja sin discontinuar.
- **Espacio** (número) — la longitud del espacio en mm entre guiones.

## Salidas

- **Geometría** (cualquiera) — la misma geometría con el estilo adjunto.
