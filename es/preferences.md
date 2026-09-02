<!-- breadcrumb -->
[Inicio](Home) › Ajustes

‹ Anterior: [Versionado](versioning) | Siguiente: [Temas](themes) ›

# Ajustes e idioma

<!-- /breadcrumb -->

# Ajustes

*Fija tus unidades de trabajo, ajusta cómo ordena la paleta de comandos, y mantén tus ajustes de vista entre sesiones.*

Locus mantiene un pequeño conjunto de ajustes que dan forma a cómo se ve y se comporta la app mientras trabajas. Se accede a ellos desde **Ajustes…** en el menú de la app, o con **⌘,** (**Ctrl+,** en Windows).

> [!TIP]
> Ajustes es para el *comportamiento* — unidades, paso de las flechas, la paleta de comandos. Para cambiar los **colores** de la app, usa el diálogo aparte de **Temas…** (justo debajo de Ajustes… en el menú de la app). Consulta [Temas](themes).

> [!CAUTION]
> **Confirma contra la versión**
> El sistema de ajustes todavía se está construyendo. Espera que la lista de ajustes crezca, y confirma las opciones exactas contra la versión que estés ejecutando.

## Unidades de trabajo

La geometría en Locus siempre se guarda en milímetros, pero tú eliges las unidades en que *ves y escribes*. Elige entre:

- Milímetros
- Pulgadas
- Pies
- Metros

Cambiar la unidad de trabajo solo **reetiqueta** los números en los campos X/Y del panel de Capas — nunca reescala tu geometría. Un círculo que mide 25,4 mm simplemente se lee como 1,0 in cuando cambias a pulgadas. El cambio se aplica en vivo: el panel se reetiqueta en el momento, sin recargar.

La misma unidad también gobierna el paso de ajuste fino con las teclas de flecha (ver más abajo), así que un paso por defecto de 0,1 se lee como 0,1 mm en milímetros y se ajusta con naturalidad cuando cambias de unidad.

### El grafo de nodos siempre está en milímetros

La unidad de trabajo reetiqueta solo el lado de **modelado**. El grafo de nodos no la sigue — **las entradas numéricas de los nodos siempre están en milímetros**, sea cual sea tu unidad de trabajo. Nada en el lado de nodos entiende de unidades, porque los números de un nodo no son todos longitudes: Cantidad X y Espaciado X están uno junto al otro, y Semilla, Índice y Ángulo no son longitudes en absoluto. No hay una única unidad razonable con la que reetiquetarlos, así que se quedan en mm.

Eso está bien mientras trabajes en mm. Pero en cuanto tu unidad de trabajo *no* es mm, los dos paneles muestran números que se parecen pero significan cosas distintas — un `25` en el panel de Capas son 25 pulgadas, mientras que un `25` en un nodo son 25 milímetros. Así que Locus lo dice, sin rodeos: aparece una franja de aviso en la parte superior del panel de nodos, justo debajo de su barra de iconos, que dice

> ⚠ Los valores de los nodos están en milímetros — la unidad de trabajo es pulgadas

dibujada con el resalte de selección de tu tema para que sea difícil pasarla por alto. Solo está ahí mientras la unidad de trabajo no sea mm — vuelve a milímetros y desaparece sola. También puedes descartarla con la **×** de la franja; se queda descartada durante el resto de esa sesión de la app (cerrar y reabrir la ventana de nodos no la trae de vuelta), y se rearma en un reinicio real o la próxima vez que salgas de mm.

## Paso de las flechas

Cuando el panel de modelado está enfocado y no estás escribiendo en un campo, las teclas de flecha mueven los puntos libres seleccionados un pequeño paso. Mantén **Mayús** para moverlos diez veces más lejos. Fijas el paso base en Ajustes, expresado en tu unidad de trabajo actual (por defecto 0,1).

## Intervalo de autoguardado

Con qué frecuencia Locus escribe una **instantánea de recuperación** de tu trabajo en segundo plano, en segundos — **por defecto 120**. La instantánea es una red de seguridad guardada aparte; nunca toca tu archivo `.locus` guardado, y si la app se cierra inesperadamente, el siguiente inicio ofrece restaurar el trabajo recuperado. Consulta [Guardar y abrir](save-open) para ver el panorama completo.

El autoguardado es una **función con licencia** — el intervalo se aplica cuando tu copia de Locus tiene licencia.

## Longitud de marca

Dos ajustes, en milímetros, fijan la longitud por defecto de las marcas que dejan las herramientas de [compás y regla](compass-straightedge) — uno para las marcas de **compás** (arco) y otro para las de **regla** (línea). Esta es solo la longitud inicial; puedes redimensionar cualquier marca después con las flechas arriba/abajo.

## Límite de orden de comandos

La paleta de comandos aprende qué comandos usas más y los hace flotar hacia arriba. Sin control, un comando que ejecutaste decenas de veces en el pasado podría quedar fijado arriba para siempre — incluso después de que cambies de modo de trabajo.

El **límite de orden de comandos** limita cuánto puede pesar en ese orden el historial de un solo comando. Una vez que un comando alcanza el límite, los usos adicionales dejan de subirlo más, así que el orden se mantiene sensible a lo que estás haciendo ahora.

- Límite por defecto: 10
- Mínimo: 1
- Se guarda en vivo al cambiarlo

Si tenías un comando con un recuento histórico muy alto de antes, el límite también se aplica al leerlo — así que no se quedará fijado arriba tras un cambio de modo.

## Ocultar puntos automáticamente

Desactivado por defecto. Cuando está activado, los puntos que una operación *crea como subproducto* — los puntos adicionales que se acumulan mientras dibujas curvas — se ocultan en el momento en que la operación termina, para mantener legible una construcción cargada. No se mueven ni se agrupan: se quedan exactamente donde están, siguen resolviéndose y ajustándose, conservan su fila en Capas, y vuelven con su propio interruptor de ojo.

Tres reglas evitan que oculte algo que querías conservar:

- Los puntos que ya estaban ahí antes de la operación nunca se tocan.
- Un punto creado del que depende algo *fuera* de la operación se queda visible — ya forma parte del dibujo, no es andamiaje.
- Una operación cuyo propósito entero son puntos — Punto, Punto medio, Intersección — los deja en paz.

## Visualización de cuadrícula y ejes

Locus recuerda tus ajustes de vista — como si se muestran la cuadrícula, los ejes y las etiquetas de puntos — así que tu espacio de trabajo vuelve tal como lo dejaste entre sesiones.

> [!TIP]
> La mayoría de los ajustes se aplican en el momento en que los cambias. La única excepción es el idioma, que recarga la ventana para que todos los menús y etiquetas se reconstruyan — consulta [Idioma e internacionalización](internationalization).
