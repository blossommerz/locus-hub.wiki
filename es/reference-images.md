<!-- breadcrumb -->
[Inicio](Home) › Imágenes de referencia

‹ Anterior: [Guías](guides) | Siguiente: [El panel de Capas](layers-panel) ›

# Anotación

<!-- /breadcrumb -->

# Imágenes de referencia

*Coloca una imagen ráster detrás de tu trabajo como fondo para calcar o alinear.*

Una imagen de referencia es una fotografía que colocas en el lienzo para trabajar sobre ella — un boceto, una foto, un escaneo, un patrón existente — para poder calcarla o alinear tu construcción con ella. Se sitúa detrás de todo lo demás, puramente como algo para mirar. No es geometría: nada se ajusta a ella, nada depende de ella, y no se exporta.

### Colocar una imagen

Usa Archivo ▸ Importar imagen y elige una imagen. Cae sobre el lienzo centrada en el origen, con su propio tamaño en píxeles.

La imagen se ancla con **dos puntos de esquina** en su inferior-izquierda e inferior-derecha. Esos dos puntos fijan dónde está, qué tamaño tiene y cómo está rotada — y su proporción se mantiene bloqueada, así que nunca se deforma fuera de proporción. Arrastra cualquiera de las esquinas para mover, redimensionar o rotar toda la imagen.

### Ajustarla

- **Mover / escalar / rotar:** arrastra los dos puntos de esquina.
- **Atenuarla:** selecciona la imagen y cambia su transparencia en la franja de estilo de Capas. Bajar el alfa deja que tu construcción se lea con claridad sobre un fondo tenue — útil para calcar.

La imagen se guarda dentro de tu archivo de diseño, así que un diseño con una imagen de referencia se mantiene autocontenido y viaja con él.

### Es solo una referencia

Una imagen de referencia es un fondo y nada más:

- Tu construcción nunca se une a ella — no hay nada en la imagen a lo que ajustarse.
- Siempre se sitúa en la base absoluta de la pila, debajo de toda tu geometría.
- Queda fuera de la exportación SVG. Lo que dibujas sobre ella se exporta; el fondo no.

### No es lo mismo que un campo guiado por imagen

Colocar una imagen como fondo es distinto de usar una imagen para **guiar** un diseño. En el lado del grafo de nodos puedes muestrear una imagen para que sus valores claros y oscuros gobiernen parámetros a través del espacio — por ejemplo, convirtiendo una foto en un campo de puntos que crecen y se encogen según su brillo (un semitono). Ese es un uso en vivo y paramétrico de una imagen que produce geometría real, no un fondo pasivo.

Si quieres que la imagen dé forma a tu patrón en vez de solo guiar tu mano, consulta [la cadena de campos guiados por imagen](pipeline).

> [!NOTE]
> Regla general: importa una imagen de referencia cuando quieras *calcar o alinear a ojo*; usa un campo guiado por imagen cuando quieras que la propia imagen *genere* geometría.
