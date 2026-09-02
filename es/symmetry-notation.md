<!-- breadcrumb -->
[Inicio](Home) › Leer la notación de simetría

‹ Anterior: [Retícula hexagonal](hexagonal-lattice) | Siguiente: [El sistema de teselado aleatorio](random-tiler) ›

# Patrones y simetría

<!-- /breadcrumb -->

# Leer la notación de simetría

Cada uno de los [17 grupos de papel tapiz](wallpaper-groups) lleva un código corto — `p1`, `cmm`, `p4m`, `p6m` — y esos códigos no son arbitrarios. Son **notación internacional (Hermann–Mauguin)**, la abreviatura estándar que usan los cristalógrafos para los grupos de simetría bidimensionales, y son las mismas etiquetas que Locus pone en sus preajustes de clúster y en la mitad de notación del diagrama de cada grupo. Una vez que sabes leer el código, el nombre por sí solo te dice qué reflexiones, deslizamientos y rotaciones tiene un patrón.

## Qué codifica el símbolo

Un símbolo de grupo de papel tapiz se lee de izquierda a derecha como una receta corta:

1. **Letra de retícula — `p` o `c`.** `p` es una celda *primitiva*: el paralelogramo repetido lleva puntos de retícula solo en sus esquinas. `c` es una celda *centrada*: un punto de retícula adicional se sitúa en el centro, usado cuando un patrón rómbico es más limpio de describir sobre un rectángulo. Solo dos de los diecisiete son centrados — `cm` y `cmm`.
2. **Orden de rotación — `1`, `2`, `3`, `4` o `6`.** El orden más alto de simetría rotacional en el patrón. `1` significa ninguna (solo traslaciones); `2` es un medio giro (180°), `4` un giro de un cuarto (90°), y así sucesivamente. La *restricción cristalográfica* es la razón por la que las rotaciones de orden 5 y de orden 7 nunca aparecen — ninguna rotación así puede teselar el plano periódicamente.
3. **Símbolos de dirección — `m`, `g` o `1`.** Cada posición restante describe qué pasa a lo largo de una dirección de retícula concreta: `m` un eje de **reflexión** (espejo), `g` un eje de **deslizamiento** (reflejar y desplazar), `1` nada en absoluto en esa dirección.

Así que el símbolo nombra, en orden, el tipo de celda, la rotación más fuerte, y luego las reflexiones y deslizamientos dirección por dirección.

## Leer un símbolo, posición por posición

- **`p4m`** — celda primitiva, rotación de orden 4, líneas de reflexión. La forma completa `p4mm` deletrea que las reflexiones corren en *dos* direcciones distintas: a través de los centros de orden 4 y en diagonal entre ellos.
- **`pmg`** — primitiva, orden 2, con una **m** de reflexión en una dirección y una **g** de deslizamiento en la perpendicular. Forma completa `p2mg`.
- **`pgg`** — primitiva, orden 2, deslizamientos (**g**) en ambos sentidos y ninguna reflexión en absoluto. Forma completa `p2gg`.
- **`p3m1` frente a `p31m`** — ambos son primitivos con rotación de orden 3 y reflexiones, pero la *posición* de la `m` y del `1` registra dónde se sitúan esas reflexiones respecto a la retícula. En `p3m1` cada centro de orden 3 está **sobre** una línea de reflexión; en `p31m` las reflexiones corren a lo largo de los bordes de la celda y algunos centros de orden 3 quedan **fuera** de ellas. Los mismos ingredientes, disposición distinta — y la notación es la única parte del nombre que los distingue.

Ese último par es precisamente por qué importan las *posiciones* de dirección: `m1` y `1m` no son el mismo grupo.

## Forma corta frente a forma completa

Los códigos en la página de grupos de papel tapiz son la forma **corta** — los nombres de uso cotidiano. Cada uno también tiene una forma **completa** que escribe explícitamente cada posición:

| Corta | Completa | Corta | Completa |
|---|---|---|---|
| `p1` | `p1` | `cmm` | `c2mm` |
| `p2` | `p211` | `p4` | `p4` |
| `pm` | `p1m1` | `p4m` | `p4mm` |
| `pg` | `p1g1` | `p4g` | `p4gm` |
| `cm` | `c1m1` | `p3` | `p3` |
| `pmm` | `p2mm` | `p3m1` | `p3m1` |
| `pmg` | `p2mg` | `p31m` | `p31m` |
| `pgg` | `p2gg` | `p6` | `p6` |
| | | `p6m` | `p6mm` |

La forma corta simplemente omite los `1` y los `m` que se pueden deducir, siempre que no quede ambigüedad — `p1m1` se reduce a `pm`, `p2mm` a `pmm`. `p3m1` y `p31m` conservan sus `1` precisamente porque eso es lo que los distingue.

## El cuadro maestro

La referencia definitiva de una página es el **Chart 2** del artículo de 1978 de Doris Schattschneider, *The Plane Symmetry Groups: Their Recognition and Notation*. Dibuja las 17 celdas de retícula con sus elementos de simetría y da tanto la notación internacional corta como la completa para cada una — la fuente que siguen los diagramas de notación de Locus.

<a href="https://raw.githubusercontent.com/wiki/blossommerz/locus-hub/files/schattschneider-1978-plane-symmetry-groups.pdf"><img src="../images/symmetry-notation/schattschneider-chart2-p442.png" width="100%" alt="Schattschneider Chart 2 — los 17 grupos de simetría plana, cada uno dibujado como una celda de retícula con sus ejes de reflexión (líneas dobles), ejes de deslizamiento (discontinuos), centros de rotación (rombo de orden 2, triángulo de orden 3, cuadrado de orden 4, hexágono de orden 6), y notación internacional en forma corta con la notación completa entre paréntesis"></a>

*Chart 2 de Schattschneider (1978), p. 442. **Haz clic en el cuadro para descargar el artículo completo (PDF).** Reproducido como referencia.*

Leyendo el cuadro: las líneas dobles son ejes de reflexión (espejo), las líneas discontinuas son ejes de deslizamiento, y las pequeñas formas abiertas marcan centros de rotación — rombo = orden 2, triángulo = orden 3, cuadrado = orden 4, hexágono = orden 6. El contorno punteado en `cm` y `cmm` marca la "celda centrada". Estas son las mismas convenciones que Locus dibuja en la salida de **Guías** de cada grupo.

## Por qué este artículo

Antes de Schattschneider, la notación internacional (Hermann–Mauguin) vivía sobre todo en la literatura de cristalografía, donde había crecido para describir cristales tridimensionales y resultaba incómoda de aplicar a patrones planos y bidimensionales. Su artículo hizo dos cosas que lo convirtieron en una referencia estándar — todavía aparece en las bibliografías del campo, desde *The American Mathematical Monthly* hasta MathWorld:

- **Puso lado a lado los símbolos internacionales completos y cortos para los 17 grupos** en un solo cuadro claro, conciliando las notaciones en competencia que se usaban entonces y fijando los nombres que matemáticos, teóricos del teselado y diseñadores han usado desde entonces — los mismos códigos de la página de grupos de papel tapiz.
- Dio un **procedimiento práctico de reconocimiento**: una forma paso a paso de identificar a cuál de los 17 grupos pertenece un patrón periódico dado, preguntando cuál es su rotación más alta, si tiene reflexiones, y si tiene deslizamientos. El enfoque de tabla de decisión reproducido en innumerables textos posteriores (y en Wikipedia hoy) desciende de este.

Esa combinación — una notación que puedes *leer* y un método que puedes *seguir* — es la razón por la que el artículo importa cuando analizas la simetría de papel tapiz: convierte "¿cuál de los diecisiete es este?" de un juicio de experto en algo que cualquiera puede resolver y nombrar sin ambigüedad.

> **Cita.** Doris Schattschneider, "The Plane Symmetry Groups: Their Recognition and Notation," *The American Mathematical Monthly* **85**, n.º 6 (junio–julio de 1978): 439–450.

## Cómo se corresponde con lo que ves en Locus

La salida de **Guías** de cada grupo — la vista de notación en la página de [grupos de papel tapiz](wallpaper-groups) — dibuja exactamente estos elementos: líneas de reflexión como líneas dobles, líneas de deslizamiento discontinuas, y centros de rotación como los glifos de hexágono / cuadrado / triángulo / rombo. El código, el cuadro, y las guías en pantalla describen la misma simetría de tres formas.

## Relacionado

- [Los 17 grupos de papel tapiz](wallpaper-groups) — cada grupo como preajuste de clúster, con su teselado, nodo de clúster y diagrama de notación.
