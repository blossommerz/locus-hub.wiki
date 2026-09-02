<!-- breadcrumb -->
[Inicio](Home) › Filotaxis — una dispersión de girasol

‹ Anterior: [El sistema de teselado aleatorio](random-tiler) | Siguiente: [La cadena de semitonos](pipeline) ›

# Patrones y simetría

<!-- /breadcrumb -->

# Filotaxis — una dispersión de girasol

*Una receta corta y práctica — coloca cientos de puntos en una espiral gobernada enteramente por el grafo de nodos.*

<p align="center"><a href="../images/es/diagrams/const-golden-angle.png"><img src="../images/es/diagrams/const-golden-angle.png" width="100%" alt="Una dispersión de girasol por filotaxis: puntos colocados en giros sucesivos de 137,5° con el radio creciendo como la raíz cuadrada del índice"></a></p>

<p align="center"><a href="../images/es/diagrams/phyllotaxis-graph.png"><img src="../images/es/diagrams/phyllotaxis-graph.png" width="100%" alt="El grafo de nodos de la filotaxis: Serie alimenta dos ramas — una Multiplicar por goldenAngle da los ángulos; una Potencia de 0,5 y luego Multiplicar por spacing da los radios — ambas entran en Punto: polar, cuyos puntos alimentan Colocar, que estampa un motivo en cada uno."></a></p>

Esta es la espiral que forma la cabeza de un girasol: cientos de flósculos empaquetados con tanta regularidad que no aparece ningún hueco ni costura en todo el disco. No los colocas a mano. Describes la regla una sola vez en el grafo de nodos y dejas que todo el campo se derive de ella.

## La regla detrás de la espiral

Numera los puntos `0, 1, 2, 3, …` y coloca el punto `i` usando dos valores calculados a partir de su índice:

- **Ángulo** — `i × goldenAngle`, donde `goldenAngle` es **137,50776°**. Cada punto se sitúa un giro dorado más allá que el anterior. Ese ángulo es la razón por la que los flósculos nunca se alinean en radios: ningún número entero de vueltas se repite jamás, así que cada punto nuevo cae en el hueco más ancho que queda.
- **Radio** — `spacing × √i`. La raíz cuadrada es lo que hace que el disco se empaquete de forma **uniforme**. El área crece con el cuadrado del radio, así que escalonar el radio por √i le da a cada punto sucesivo la misma porción de área — los flósculos mantienen el mismo tamaño desde el centro hasta el perímetro.

`goldenAngle` es una constante con nombre de la paleta: no escribes los dígitos, escribes su nombre y lo colocas como un Número. Consulta [Constantes y conversiones de unidades](constants) para ver la paleta completa.

## Construyéndolo en el grafo de nodos

Todo lo siguiente ocurre en la ventana de Nodos. El nodo [Matemática](node-math) **entiende listas**: le das una lista entera y aplica su operación a cada elemento — así que construyes toda la dispersión sin un solo bucle.

1. **[Serie](node-series)** — fija **Cantidad 400, Inicio 0, Paso 1**. Esta es la lista de índices `i`: los números `0, 1, 2, … 399` en un solo cable grueso.
2. **[Matemática](node-math)** ajustado a **×**, con **A = i** y **B = goldenAngle**. Cada índice se multiplica por el ángulo dorado, dando la lista de **ángulos**.
3. Construye los radios en dos pasos:
   - **[Matemática](node-math)** ajustado a **^ (potencia)**, con **A = i** y **B = 0,5** — eso es √i para cada índice.
   - **[Matemática](node-math)** ajustado a **×**, con **B = spacing** (empieza por unos **8**). Esto escala √i hasta la lista de **radios**. Como Matemática se aplica sobre toda la lista, ambas operaciones se ejecutan en los 400 índices a la vez.
4. **[Punto: polar](node-point-polar)** — conecta **Ángulo = ángulos**, **Radio = radios**, y deja **Centro** en el origen. Lee las dos listas índice a índice y devuelve la **lista de puntos** — la espiral en sí.
5. **[Colocar](node-place)** un pequeño motivo sobre esos puntos para que crezca un flósculo en cada uno — o conecta la lista de **radios** a un **[Círculo: centro y radio](node-circle-center-radius)** (su entrada Radio entiende listas) para que cada círculo crezca hacia el perímetro.
6. **Realizar** para consolidar los fantasmas en geometría real que puedas seleccionar y sobre la que seguir construyendo.

## Jugando con ella

Cambia una entrada y todo el campo responde en vivo:

- **Cantidad** fija qué tan lleno está el disco — sube [Serie](node-series) a 800 para una cabeza más densa, o bájalo a 100 para una dispersión más rala.
- **spacing** fija cuán apretados se empaquetan los flósculos — un valor menor atrae toda la espiral hacia dentro.
- **goldenAngle** es el número mágico. Muévelo aunque sea una fracción de grado fuera de 137,50776° y el empaquetado uniforme colapsa en brazos curvos visibles — una buena forma de ver exactamente cuánto está haciendo el ángulo dorado.

## Relacionado

- [Serie](node-series) — la lista de índices que impulsa toda la dispersión.
- [Punto: polar](node-point-polar) — convierte pares de ángulo y radio en puntos.
- [Matemática](node-math) — aritmética que entiende listas para los ángulos y los radios.
- [Constantes y conversiones de unidades](constants) — donde viven `goldenAngle` y el resto de la paleta.
- [Listas y colecciones](lists-collections) — cómo el cable grueso lleva una lista entera a través de un nodo.
