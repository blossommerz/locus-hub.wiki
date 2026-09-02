<!-- breadcrumb -->
[Home](Home) › Constantes y conversiones de unidades

‹ Anterior: [Listas y colecciones](lists-collections) | Siguiente: [Resumen](node-library) ›

# La ventana de Nodos

<!-- /breadcrumb -->

# Constantes y conversiones de unidades

*Valores con nombre que puedes soltar directamente en el grafo de nodos — constantes matemáticas y conversiones milímetro ↔ unidad de trabajo — solo escribiendo su nombre.*

En la paleta de nodos, escribe el **nombre** de una constante y pulsa Intro: Locus suelta un nodo [Número](node-number) con ese valor, nombrado según la constante. Los nombres se **emparejan de forma difusa**, así que unas pocas letras las encuentran (`gold` → `goldenAngle`, `mmto` → la familia de mm a unidad). Ver [Añadir y conectar nodos](adding-nodes) para la paleta de entrada rápida.

## Constantes matemáticas

| Nombre | Valor | Notas |
|---|---|---|
| `pi` | 3.14159… | π |
| `tau` | 6.28319… | 2π — una vuelta completa; `tau / N` divide el círculo en N |
| `e` | 2.71828… | el número de Euler |
| `phi` | 1.61803… | la proporción áurea |
| `sqrt 2` | 1.41421… | |
| `sqrt 3` | 1.73205… | |
| `sqrt 5` | 2.23607… | |
| `silver` | 2.41421… | la proporción plateada, 1 + √2 |
| `goldenAngle` | 137.50776° | en **grados**, coincidiendo con el Ángulo° de Rotar |

## Constantes de conversión de unidades

Como [los números de nodo son siempre milímetros](preferences#the-node-graph-is-always-millimeters), estas constantes convierten hacia y desde tu **unidad de trabajo**. Multiplica un valor por uno para moverlo entre unidades.

| Nombre | Valor | Uso |
|---|---|---|
| `intomm` | 25.4 | pulgadas → mm |
| `mmtoin` | 0.03937… | mm → pulgadas |
| `fttomm` / `mmtoft` | 304.8 / 0.00328… | pies ↔ mm |
| `mtomm` / `mmtom` | 1000 / 0.001 | metros ↔ mm |
| `sqintosqmm` / `sqmmtosqin` | 645.16 / 0.00155… | pulgadas cuadradas ↔ mm² |

Las mismas cuatro (longitud en ambos sentidos, área en ambos sentidos) existen para cada unidad que no sea mm, y cualquier unidad nueva añadida a la app obtiene su conjunto automáticamente.

---

## Ejemplos

### `goldenAngle` — una dispersión de filotaxis

<p align="center"><a href="../images/es/diagrams/const-golden-angle.png"><img src="../images/es/diagrams/const-golden-angle.png" width="100%" alt="Una dispersión de girasol de filotaxis — puntos colocados en giros sucesivos de 137.5°, con el radio creciendo con la raíz cuadrada del índice"></a></p>

Coloca cada elemento `goldenAngle` más lejos alrededor que el anterior y los giros nunca se alinean — la dispersión uniforme y no repetitiva que llena un girasol. **Configuración de nodos:** [Serie](node-series) → [Matemática](node-math) × `goldenAngle` (los ángulos) y Matemática `^ 0.5` × espaciado (los radios) → [Punto: polar](node-point-polar) → [Colocar](node-place). Recorrido completo en la página [Filotaxis](phyllotaxis).

### `tau` — simetría de orden N par

<p align="center"><a href="../images/es/diagrams/const-tau.png"><img src="../images/es/diagrams/const-tau.png" width="60%" alt="Un dardo rotado por tau entre 6 en un rosetón limpio de seis pétalos"></a></p>

Una vuelta completa es `tau`, así que `tau / N` divide el círculo en exactamente N — sin escribir 60 y esperar que funcione. **Configuración de nodos:** [Número](node-number) `tau` → [Matemática](node-math) (÷ 6) → [Rotar](node-rotate) (Ángulo° a partir del resultado, Repetir 6, Centro en el origen) → un rosetón limpio de seis pétalos.

### `mmtoin` — trabajar en pulgadas

<p align="center"><a href="../images/es/diagrams/const-unit-convert.png"><img src="../images/es/diagrams/const-unit-convert.png" width="80%" alt="Un valor de 25.4 mm multiplicado por mmtoin da 1.00 in"></a></p>

El grafo de nodos siempre está en milímetros; multiplica un valor por `mmtoin` para leerlo o exportarlo en pulgadas (`intomm` va en el otro sentido, `sqmmtosqin` para áreas). **Configuración de nodos:** el valor → [Matemática](node-math) (× `mmtoin`).

## Relacionado

- [Añadir y conectar nodos](adding-nodes) — la paleta de entrada rápida · [Matemática](node-math) · [Filotaxis](phyllotaxis)
