<!-- breadcrumb -->
[Inicio](Home) › El sistema de teselado aleatorio

‹ Anterior: [Leer la notación de simetría](symmetry-notation) | Siguiente: [Filotaxis](phyllotaxis) ›

# Patrones y simetría

<!-- /breadcrumb -->

# El sistema de teselado aleatorio

*Aleatoriedad controlada dentro de un grupo de papel tapiz — dispersa una mezcla de teselas por celda manteniendo una simetría estricta.*

A veces no quieres el mismo motivo en cada celda — quieres variedad. Un campo donde cada celda contiene una de varias teselas, mezcladas de forma que se lea como algo vivo en vez de mecánico, pero aun así anclado a un grupo de simetría real para que se repita y se lea como *patrón*, no como ruido. Ese es el sistema de teselado aleatorio, y los diseños que lo usan llevan `_rand` en su nombre.

El truco es la aleatoriedad **controlada**. La dispersión es aleatoria en qué tesela cae dónde, pero la simetría de papel tapiz subyacente es estricta — cada regla del grupo se sigue cumpliendo. Obtienes variedad y estructura al mismo tiempo.

## Los elementos constructivos

Los clústeres de teselado aleatorio se ensamblan a partir de unas pocas piezas pequeñas y sencillas. Rara vez las conectas a mano — los clústeres `_rand` lo hacen por ti — pero saber qué hace cada una hace que todo el conjunto sea predecible.

### Longitud de lista + Aleatorio

**Longitud de lista** cuenta cuántas teselas hay en tu colección. Dale un grupo de seis teselas y te dice seis.

**Aleatorio** es una tirada de dados con semilla. Le das un rango y una semilla, y produce un número — pero la *misma* semilla siempre produce el *mismo* resultado, así que tu patrón es reproducible. Conecta Longitud de lista al límite superior de Aleatorio y los dados se ajustan automáticamente al número exacto de teselas que has proporcionado. Añade o quita una tesela y el rango se redimensiona solo.

Aleatorio también produce una versión **por punto**: en vez de un solo número, saca una tirada independiente en cada posición por la que se le pregunta. Eso es lo que le permite a un solo Aleatorio darle una tesela distinta a cada celda de la retícula.

### PlaceVariant — elegir una tesela por sitio

**PlaceVariant** es el nodo que hace la dispersión real. Estampa una copia en cada sitio de la retícula, y en cada sitio elige **cuál** miembro de tu colección soltar, según un índice. Conecta las tiradas por punto de Aleatorio a ese índice y cada celda recibe su propia tesela — una mezcla genuina, estable hasta que cambias la semilla. Aliméntalo con un número fijo en su lugar y cada celda muestra la misma tesela, lo cual es útil para previsualizar una sola opción.

### Aleatorio por punto — semillas estables por índice

Al principio, la tirada por punto estaba ligada a la *posición* de cada celda. Eso causaba una rareza frustrante: mover o escalar todo el patrón hacía que cada celda volviera a tirar, desordenando tu disposición cuidadosa. La solución vincula cada tirada al **índice** de la celda — su lugar en el orden de emisión — en vez de a dónde está en el espacio. Ahora la mezcla se mantiene en su sitio cuando transformas el patrón; una celda conserva su tesela al mover, escalar o rotar la retícula.

> [!TIP]
> Si un patrón `_rand` se reorganiza cuando no has tocado la semilla, eso solía ser el problema de posición-frente-a-índice. En una versión actual la mezcla debería mantenerse estable a través de las transformaciones — solo cambiar la semilla la reorganiza.

## Mantener las teselas enteras intactas

Una tesela suele ser más de una forma — varias regiones que juntas forman una unidad. La dispersión tiene que mover una tesela como un *todo*, no lanzar sus piezas por separado. El sistema hace esto con **un nivel de anidamiento de listas**: una colección de teselas donde cada tesela puede llevar sus propias varias regiones. Longitud de lista cuenta *teselas*, no formas sueltas, y PlaceVariant estampa una tesela entera — todas sus regiones juntas — por celda. Consulta [Listas y colecciones](lists-collections) para ver cómo funciona este anidamiento.

## Un clúster `_rand` para cada grupo

Igual que cada grupo de papel tapiz se distribuye como un preajuste de clúster, **cada uno de los 17 grupos también trae un gemelo `_rand`** — `p1_rand`, `pm_rand`, `pgg_rand`, hasta llegar a la familia hexagonal `p3m1`, `p31m`, `p6` y `p6m`. Cada gemelo reutiliza exactamente el dominio y las guías de su grupo, y solo cambia el paso del patrón: en vez de disponer un motivo en matriz, dispersa una tesela aleatoria por celda. Lo sueltas en el lienzo y lo alimentas con una **colección** de teselas más una **semilla** en vez de un solo motivo. Cada clúster `_rand` viene con su propio archivo de ejemplo para que puedas verlo funcionando.

## Aleatoriedad por copia

Dentro de una sola celda, algunos grupos hacen varias copias de una tesela — una celda `p6`, por ejemplo, gira seis copias alrededor de un punto. Por defecto, toda la roseta de seis muestra la *misma* tesela elegida al azar. Si prefieres que cada una de las seis se elija de forma independiente — seis teselas distintas en una roseta — los nodos de **variante de simetría** se encargan de eso: estampan el conjunto completo de rotaciones o reflexiones del grupo en cada sitio y hacen una tirada aleatoria nueva por **cada copia**, no solo por celda. Eso traslada la variedad de por celda a por copia, para una mezcla más rica.

> [!NOTE]
> Los teselados aperiódicos — los teselados de Penrose y similares, que nunca se repiten exactamente — quedan **fuera de alcance**. El teselado aleatorio se mantiene estrictamente dentro de los 17 grupos de papel tapiz repetitivos: la disposición de las teselas varía, pero el patrón sigue teselando el plano de forma periódica.

## Relacionado

- [Listas y colecciones](lists-collections) — el anidamiento que mantiene las teselas enteras intactas.
- [Los 17 grupos de papel tapiz](wallpaper-groups) — los grupos sobre los que se construye cada gemelo `_rand`.
