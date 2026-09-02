<!-- breadcrumb -->
[Inicio](Home) › Soldar y costuras

‹ Anterior: [Limpiar](cleanup) | Siguiente: [Paletas de estilo y Reentintar](style-palettes) ›

# Modelado — Edición

<!-- /breadcrumb -->

# Soldar y costuras

*Fusiona copias teseladas en una forma continua marcando los bordes límite que deben disolverse.*

<p align="center"><a href="../images/es/diagrams/weld-seams-stages.png"><img src="../images/es/diagrams/weld-seams-stages.png" width="680" alt="Tres etapas: una sola tesela base con un círculo recortado en cada borde y sus bordes marcados como costuras; cuatro teselas dispuestas en matriz 2x2 de modo que los semicírculos de borde se encuentran formando círculos completos con los límites compartidos marcados como costuras; y un campo grande soldado donde las costuras interiores se han disuelto, dejando círculos completos continuos con el perímetro exterior intacto."></a></p>

Cuando replicas un motivo en un campo teselado o dispuesto en matriz, cada copia conserva sus propios bordes — así que donde se tocan dos copias, obtienes una línea doblada corriendo por la costura. **Soldar** disuelve esos límites compartidos y fusiona las copias en una región continua. El truco es decirle a Soldar qué bordes son límites de copia (disolverlos) y cuáles son líneas de patrón reales (conservarlas). Para eso son las **costuras**.

## Qué es una costura

Una costura es un borde recto que marcas para decir *esto es un límite de tesela o de copia*. Marcarlo explícitamente — en vez de dejar que Locus lo adivine después — es lo que hace que la soldadura sea fiable en patrones densos, donde antes adivinar disolvía de más y abría agujeros.

Una vez marcada, una costura **sobrevive a toda la cadena**. Se mantiene a través de:

- transformaciones y replicación — Rotar, Matriz y Matriz: dirigida conservan la marca,
- booleanas — intersecar un patrón con un borde marcado como costura marca exactamente los bordes derivados del borde, dejando en paz los bordes propios del patrón,
- Deformación polar — un borde radial recto del dominio se mantiene como costura a través de la deformación,
- realizar la geometría de nodos de vuelta al modelo.

## Marcar costuras

Hay varias formas de marcar, según dónde viva tu geometría.

- **En geometría dibujada a mano** — selecciona un segmento recto (o una región, para marcar sus bordes límite rectos) y activa el interruptor **Costura** en la paleta de estilo. También puedes escribir **Marcar como costura** o **Quitar costura** desde la paleta de comandos.
- **En geometría del grafo de nodos** — la geometría realizada desde nodos no se puede marcar a mano, así que márcala aguas arriba en el grafo de nodos. **Seleccionar aristas exteriores** extrae el perímetro de un campo teselado (cada arista que limita con una sola tesela), y el nodo **Marcar como costura** estampa esas aristas como costuras. Conecta uno al otro y habrás marcado todo el contorno en un solo movimiento.

Para revisar tu trabajo, activa **Ver ▸ Ver costuras** — cada borde marcado como costura se traza en verde neón brillante, tanto en tu modelo como en la vista previa en vivo del grafo de nodos.

## Cómo guían la soldadura las costuras

<p align="center"><a href="../images/es/diagrams/weld-seams-conditions.png"><img src="../images/es/diagrams/weld-seams-conditions.png" width="560" alt="Una tarjeta de reglas con cuatro casos de borde: una costura que se encuentra con otra costura (un límite de copia compartido) se disuelve; una costura sin pareja como un perímetro exterior sobrevive; una línea de patrón sin marcar sobrevive; y cualquier arco o curva, que nunca es una costura, sobrevive."></a></p>

La regla es deliberadamente estricta: Soldar disuelve un borde recto **solo cuando es una costura que se sitúa exactamente sobre otra costura**. Todo lo demás sobrevive — las líneas de patrón interiores sin marcar, los arcos y curvas (que nunca son costuras), y una costura sin pareja, como un perímetro exterior. Así que marcar los límites de copia, y solo los límites de copia, te da una fusión limpia con el perímetro intacto y sin agujeros.

> [!TIP]
> El ajuste **Weld Tol** es una pequeña holgura para el desajuste menor de coma flotante entre dos lados de una costura. Mantenlo pequeño — no es un dial de "soldar cualquier cosa". Ampliarlo demasiado hace que bordes no relacionados colisionen y rompe la fusión.

## Por qué el dominio tiene que ser cuadrado

<p align="center"><a href="../images/es/diagrams/weld-seams-polar.png"><img src="../images/es/diagrams/weld-seams-polar.png" width="560" alt="Dos anillos de Deformación polar. Un dominio torcido se deforma en un anillo que no logra cerrar: una costura radial se abre en una separación que se ensancha hacia el radio exterior, así que la costura queda sin soldar. Un dominio cuadrado y alineado a los ejes se deforma en un anillo continuo con las costuras disueltas."></a></p>

Para que dos copias se suelden, sus límites compartidos tienen que alinearse exactamente — el perfil derecho de la copia uno tiene que coincidir con el perfil izquierdo de la copia dos, borde a borde. Eso solo ocurre cuando el dominio desde el que teselas está **alineado a los ejes y abarca un número entero de periodos de la retícula**.

Un dominio dibujado incluso ligeramente torcido es la razón habitual de que una soldadura no haga nada: una inclinación de un par de centésimas de unidad puede dejar los dos límites a una décima de unidad de distancia en el radio exterior, y nada tan separado se fusionará. La solución es ajustar el dominio a un rectángulo verdaderamente alineado a los ejes, dimensionado a un múltiplo exacto del vector de la retícula. Con el dominio cuadrado, las costuras de copia se disuelven a la tolerancia por defecto y el patrón corre continuamente alrededor del anillo.

> [!CAUTION]
> **Confirma contra la versión**
> Cuadrar el dominio importa más para la Deformación polar, donde las copias envuelven alrededor de un centro y los pequeños desajustes de límite crecen con el radio. Si una soldadura de deformación deja costuras, revisa el rectángulo del dominio antes de tocar Weld Tol.
