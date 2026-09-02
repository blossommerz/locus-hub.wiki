<!-- breadcrumb -->
[Home](Home) › Mantener ordenado el grafo de nodos

‹ Anterior: [Sliders & number inputs](sliders) | Siguiente: [Lists & collections](lists-collections) ›

# La ventana de Nodos

<!-- /breadcrumb -->

# Mantener ordenado el grafo de nodos

*Grupos, relés, disposición automática y otras herramientas para un grafo de nodos legible.*

Una receta de patrón crece rápido. Estas herramientas mantienen legible un grafo de nodos denso — todas son cosméticas, así que ninguna cambia lo que evalúa tu patrón.

## Grupos

Envuelve un conjunto de nodos en un **Grupo**: una caja coloreada y etiquetada dibujada detrás de ellos que se ajusta alrededor de sus miembros. Pulsa **⌘G** para agrupar tu selección y **⌘⇧G** para quitar un grupo (en Windows, usa **Ctrl** en cualquier lugar donde estas páginas muestren **⌘**). Recolorea o renombra desde su chip de etiqueta o el menú del clic derecho. Los grupos se guardan con tu archivo, y mover un grupo se lleva consigo a sus miembros.

> [!NOTE]
> Un Grupo aquí es puramente un fondo visual para organizar el lienzo. Es distinto de un clúster, que colapsa nodos en un único nodo reutilizable — ver [Clusters](clusters).

## Relés

Un **Relé** es una pequeña cápsula de paso que redirige y etiqueta un cable sin cambiar su valor. Haz doble clic en un cable para insertar uno, luego haz clic derecho sobre él para Insertar, Renombrar o Eliminar. Usa relés para dar nombre a una conexión larga, o para curvarla limpiamente alrededor de otros nodos.

## Ordenar disposición

<p align="center"><a href="../images/es/diagrams/asanoha-recipe.png"><img src="../images/es/diagrams/asanoha-recipe.png" width="100%" alt="Cinco etapas, de izquierda a derecha: una construcción de círculo de compás con un pequeño triángulo A–E–C; ese triángulo desfasado hacia adentro en una nervadura fina; el triángulo rotado en una unidad de tres ramas; rotado otra vez en una roseta de seis ramas; y la roseta teselada en un campo asanoha continuo."></a></p>

<p align="center"><a href="../images/es/diagrams/organizing-before.png"><img src="../images/es/diagrams/organizing-before.png" width="100%" alt="Un grafo de nodos enredado: tarjetas superpuestas y apiladas unas sobre otras, cables cortos que se doblan sobre sí mismos, sin dirección clara de flujo."></a></p>

<p align="center"><a href="../images/es/diagrams/organizing-after.png"><img src="../images/es/diagrams/organizing-after.png" width="100%" alt="El mismo grafo de nodos después de Ordenar: las mismas tarjetas y cables dispuestos en capas limpias de izquierda a derecha, con los nodos fuente a la izquierda fluyendo a través de Offset, Rotate, Segment y Array: Directed hasta un Preview a la derecha, con los cables enrutados limpiamente entre capas."></a></p>

Pulsa **⌘L** para organizar automáticamente todo el grafo de nodos. Locus dispone los nodos en capas limpias de izquierda a derecha con espaciado generoso para que los cables tengan espacio para respirar y rodearse entre sí. Es un solo paso, así que un único **⌘Z** lo revierte si no te gusta el resultado.

Esto es lo que vale eso en una receta real. El grafo de nodos de abajo construye un patrón *asanoha* (hoja de cáñamo) — un triángulo, desfasado en una nervadura fina, rotado en una roseta de seis ramas, y luego teselado por todo el plano:

*Construcción → desfase → rotar ×3 → rotar ×6 → matriz — una docena de nodos, más o menos.*

Ningún paso individual es difícil de conectar. Pero los nodos que se sueltan en el lienzo mientras la idea toma forma — un deslizador aquí, una referencia allá, donde haya espacio — se acumulan rápido. Construida con prisa y dejada donde creció, esa misma receta se ve así:

*Antes — la receta conectada con prisa: tarjetas superpuestas, cables que se doblan sobre sí mismos.*

Un solo **⌘L**, y los mismos nodos y los mismos cables caen en capas limpias de izquierda a derecha:

*Después de **⌘L** — los mismos nodos y los mismos cables, en capas limpias de izquierda a derecha.*

## Puntos de paso de cable

Puedes dar forma a un cable a mano:

- **Alt-clic** en un cable para soltar un punto de paso sobre él.
- **Arrastra** un punto de paso para reformar la curva; el cable fluye suavemente a través de él.
- Selecciona un punto de paso y pulsa **Suprimir** para eliminarlo.

Mueve un solo nodo y sus puntos de paso se quedan quietos mientras los extremos siguen a los conectores. Mueve un grupo entero o una selección múltiple y los cables enrutados a mano en su interior viajan junto con los nodos.

## Seleccionar aguas arriba y aguas abajo

Para capturar una rama entera, usa **⌘U** para añadir todo lo que alimenta *hacia* tu selección (aguas arriba) y **⌘⇧U** para añadir todo lo que *depende de* ella (aguas abajo). Ambos están también en el menú del clic derecho de un nodo. Útil para seleccionar una sub-receta antes de agruparla o moverla.

## Enmarcar un paquete de cables

Arrastrar un marco por el grafo de nodos normalmente recoge nodos. Pero cuando el recuadro no atrapa **ningún nodo**, selecciona en su lugar los **cables** que cruza — así puedes rodear con un marco un paquete suelto de conexiones y eliminarlas en un solo movimiento, sin buscar cada una por separado. Empieza el arrastre en el lienzo vacío, dibuja el recuadro solo sobre los cables que quieres, y pulsa **Suprimir** para cortarlos.

## Bloquear un nodo

Haz clic derecho en un nodo y elige **Bloquear** para mantenerlo en su sitio. Un nodo bloqueado no se puede mover ni editar, así que una parte del grafo que ya has decidido se queda quieta mientras trabajas alrededor de ella.

El bloqueo **respeta las dependencias y alcanza hasta el modelo**: bloquear un nodo también bloquea los objetos del modelo que ese nodo controla a través de una Referencia. Mientras el nodo está bloqueado, esos objetos no se pueden mover ni editar por debajo de él en el lienzo — la receta y la geometría que produce se mantienen sincronizadas. Desbloquea el nodo y quedan libres de nuevo.

## Deshacer para el grafo de nodos

El editor de nodos mantiene su **propio** historial de deshacer, separado del modelo — hasta 100 pasos. Un arrastre o edición completa cuenta como un solo paso, y se cubre cada tipo de cambio: añadir, eliminar, conectar, editar un valor, agrupar y dar forma a puntos de paso. Usa **⌘Z** para deshacer y **⌘⇧Z** para rehacer mientras el panel de Nodos está activo.

## Desactivar un nodo

Haz clic derecho en un nodo y elige **Desactivar** para saltarlo sin eliminarlo. Un nodo desactivado se atenúa con un borde discontinuo y simplemente pasa su entrada directamente a su salida, como si no estuviera ahí — genial para comparar un patrón con y sin un paso. Haz clic derecho de nuevo y elige **Activar** para volver a encenderlo.

> [!TIP]
> Los nodos que toman varias entradas — como las operaciones booleanas — pasan todas ellas cuando están desactivados, así que saltarse uno nunca descarta silenciosamente parte de tu geometría.

## Desconectar un nodo

**Desconectar** saca un nodo de un cable sin eliminarlo: lo que sea que alimente la primera entrada del nodo se une directamente a los destinos de su primera salida, así que el flujo se cierra como si el nodo se hubiera hecho a un lado. Es el inverso exacto de soltar un nodo sobre un cable. Lo encontrarás en el menú del clic derecho de un nodo, junto a Desactivar.

Desconectar conserva el nodo — solo lo separa de la ruta de paso, dejándolo en el lienzo para arrastrarlo a otro cable en vez de reconstruirlo. Una fuente conectada a una de sus *otras* entradas (un Slider en la Distance de un Offset, digamos) viaja con él. Y la reconexión se verifica por tipo igual que un cable dibujado a mano: si la entrada y la salida del nodo son de tipos distintos — Length toma geometría y da un número — sus vecinos se quedan sin conectar en vez de mal conectados.
