<!-- breadcrumb -->
[Home](Home) › Dimensiones

‹ Anterior: [Paletas de estilo y Re-entintar](style-palettes) | Siguiente: [Reglas](rulers) ›

# Anotación

<!-- /breadcrumb -->

# Dimensiones

*Coloca anotaciones de dimensión en tu dibujo, elige qué mide cada una, restilízalas — y expórtalas fielmente.*

Una dimensión es una medida que colocas directamente sobre el dibujo para señalar el tamaño de algo — el tipo de línea de cota, con líneas de extensión y puntas de flecha, que esperarías en un dibujo técnico. Lee su medida en vivo y la etiqueta con el número.

A diferencia de una construcción, una dimensión es puramente una anotación: nunca pasa a formar parte de tu geometría y nada de lo que construyes depende de ella — está ahí para comunicar una medida, no para impulsar una. **Sí** exporta, sin embargo. Las dimensiones salen como geometría limpia y portátil en su propia capa de **Anotaciones**, así que se representan igual en Illustrator, DXF/CAD y el pipeline del láser — y se mantienen separables de la ruta de corte. Ver [Exportar SVG](export-svg) y [Exportar DXF](export-dxf).

También puedes construir una dimensión **en el grafo de nodos** — ver [Dimensión: lineal](node-dimension-linear), [Dimensión: angular](node-dimension-angle), y [Dimensión: radial](node-dimension-radial). Una dimensión hecha por nodo se comporta y exporta exactamente igual que una dibujada a mano.

## Tres herramientas de dimensión

Las dimensiones se dividen en tres herramientas dedicadas, cada una en el menú **Dibujar**:

- **[Dimensión: Lineal](draw-dimension)** — la distancia en línea recta entre dos puntos (alineada, horizontal o vertical).
- **[Dimensión: Ángulo](draw-dimension-angle)** — el ángulo entre dos aristas, o a través de tres puntos.
- **[Dimensión: Radial](draw-dimension-radial)** — el radio (o diámetro) de un círculo o arco.

### Colocar una dimensión lineal

Con **Dimensión: Lineal**, trabaja en tres clics:

1. Haz clic en el inicio del tramo. Si hay un punto ahí, el extremo se engancha a él; si no, cae en ese lugar. También puedes hacer clic en un **segmento o arista** en vez de dos puntos libres — pasa el cursor sobre un segmento y se resalta, listo para medir su longitud.
2. Haz clic en el final del tramo, de la misma manera.
3. Haz clic donde quieres que se sitúe la línea de cota — esto fija a qué distancia flota hacia el lado de lo que mide.

Una vista previa en vivo sigue tu cursor mientras avanzas. La dimensión terminada muestra líneas de extensión, la línea de cota con puntas de flecha, y el valor en una pequeña ficha, en posición vertical a lo largo de la línea. El número se lee en tu unidad de trabajo actual (**milímetros**), redondeado a **hasta cuatro decimales, recortando los ceros finales** — así que un 25 mm limpio se lee como `25`, no `25.0000`, mientras que un valor que necesita la precisión la muestra. La misma regla aplica al radio/diámetro de una dimensión radial y a la lectura en grados de una dimensión angular.

**Radial** y **Angular** tienen cada una su propia secuencia de clics — ver sus páginas.

## Qué mide cada dimensión

Una dimensión lleva un **tipo**. Qué tipos están disponibles depende de la herramienta:

**Lineal** (desde Dimensión: Lineal) — tres tipos, intercambiables después de crearla:

- **Alineada** (predeterminado) — la distancia recta entre los dos puntos, a lo largo de la línea que los une.
- **Horizontal** — solo el tramo X entre los dos puntos, ignorando cualquier desfase vertical.
- **Vertical** — solo el tramo Y entre los dos puntos, ignorando cualquier desfase horizontal.

Como Horizontal y Vertical leen un solo eje, el mismo par de puntos puede dar tres números diferentes — la distancia alineada, el ancho o el alto.

**Radial** (desde Dimensión: Radial) — **radio** o **diámetro** de un círculo o arco.

**Angular** (desde Dimensión: Ángulo) — el ángulo **menor** (≤ 180°) entre dos aristas, o su complemento **reflejo** (> 180°).

## Cambiar el tipo de una dimensión

**Clic derecho en una dimensión existente** para cambiar dentro de su familia — la medida se relee de inmediato a partir de las mismas elecciones:

- una dimensión **lineal** → alineada ↔ horizontal ↔ vertical;
- una dimensión **radial** → radio ↔ diámetro;
- una dimensión **angular** → ángulo menor ↔ reflejo.

La ficha de valor y su etiqueta siguen al nuevo tipo. (Cambiar *entre* familias — digamos una lineal a una radial — no es posible; elige la herramienta que coincida con lo que estás midiendo.)

## Colocación radial: dentro o fuera

Una dimensión de radio tiene dos colocaciones estándar, y Locus elige entre ellas según **dónde coloques la etiqueta**:

- Coloca la etiqueta **dentro** del arco y la línea de cota corre desde el centro hacia afuera hasta el arco, con la punta de flecha en el arco apuntando hacia afuera y el texto dentro.
- Colócala **fuera** y una línea guía corre desde fuera hacia dentro hasta el arco, la punta de flecha apunta hacia dentro, y el texto queda fuera.

Arrastra la etiqueta a través de ese límite para alternar entre las dos. Una pequeña **marca de centro** y una guía radial discontinua muestran la geometría de la que se lee el radio.

## En vivo y asociativo

Cuando un extremo de dimensión está enganchado a un punto, lo sigue. Mueve o escala la construcción y el valor de la dimensión se actualiza para coincidir — se mantiene honesto mientras el diseño cambia en vez de congelarse en el valor que tenía cuando la dibujaste.

## Edición

Selecciona una dimensión y aparecen tiradores. Arrastra la línea de cota (o sus extremos) para cambiar a qué distancia flota del tramo medido; arrastra la etiqueta para reposicionarla (y, en una radial, para alternar dentro/fuera). Arrastra un tirador de extremo sobre un punto diferente para reasignar qué mide ese extremo — suelta sobre un punto para engancharte a él. Los **puntos que definen** una dimensión también se muestran en el panel de Capas como filas reasignables, y el círculo objetivo de una radial / las dos aristas de una angular también se pueden reasignar ahí.

> [!NOTE]
> Las dimensiones solo se muestran cuando Ver ▸ Mostrar cotas está activado. Ese ajuste se recuerda entre sesiones, junto con los interruptores de cuadrícula y ejes.

## Estilizar una dimensión

Selecciona una dimensión y la franja de estilo te permite restilizarla como cualquier otro objeto:

- **Color** de la línea, las puntas de flecha y el número.
- **Grosor de línea** — cuán gruesa se dibuja la línea de cota.
- **Discontinuo** — una línea de medida discontinua si la quieres. Solo la línea de medida se hace discontinua; las líneas de extensión, las puntas de flecha y el número siguen sólidos. (Los discontinuos se respetan en SVG; DXF los colapsa a sólido, coincidiendo con cómo LightBurn e Illustrator leen un DXF.)
- **Puntas** — las propias puntas de flecha: elige el **estilo** (triángulo relleno, flecha abierta o marca arquitectónica), activa o desactiva una punta **por extremo**, y fija su **longitud × ancho en milímetros**. Lo que fijas es lo que exporta.

Color, grosor, discontinuo y puntas viajan todos con el deshacer y se guardan con tu archivo.

## Exportación fiel

Las dimensiones exportan como geometría real y consolidada — líneas de extensión, la línea de cota, el texto del valor y las puntas de flecha, todo junto bajo un grupo de **Anotaciones** (un `<g>` de SVG / una capa de DXF). Las puntas de flecha se consolidan como formas rellenas reales en vez de marcadores SVG, así que sobreviven sin cambios el viaje de ida y vuelta a Illustrator, DXF/CAD e importadores de láser. Como viven en su propia capa, el láser simplemente puede ignorarlas mientras corta.

> [!NOTE]
> El **tamaño de texto** del valor todavía se dibuja a un tamaño fijo y aún no es ajustable. Las puntas de flecha, sin embargo, **sí** son ajustables — ver la fila **Puntas** arriba.
