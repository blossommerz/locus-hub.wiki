<!-- breadcrumb -->
[Inicio](Home) › Los 17 grupos de papel tapiz

‹ Anterior: [Modo de dos ventanas](two-window) | Siguiente: [Retícula oblicua](oblique-lattice) ›

# Patrones y simetría

<!-- /breadcrumb -->

# Los 17 grupos de papel tapiz

*Cómo distribuye Locus los 17 tipos de simetría de patrón repetitivo como preajustes de clúster listos para usar a los que alimentas un motivo.*

Cualquier patrón que se repite a través de una superficie plana — una tesela, un textil, la cara de un colgante — pertenece exactamente a uno de **17 tipos de simetría**. Los matemáticos los llaman los grupos de papel tapiz. Son el conjunto completo: cada patrón 2D repetitivo borde a borde en el mundo, por muy ornamentado que sea, se construye sobre uno de estos 17 esqueletos de reflexiones, rotaciones y deslizamientos. Aprende a trabajar con los grupos y podrás reproducir, variar o inventar cualquier diseño repetitivo a propósito en vez de por ensayo y error.

Los códigos cortos usados en estas páginas — `p4m`, `cmm`, `p6m` — son **notación internacional (Hermann–Mauguin)**, los nombres estándar de los cristalógrafos para estos grupos. Para saber cómo leerlos (qué significa cada letra y número), cómo se relacionan las formas corta y completa, y una copia descargable del cuadro de referencia clásico, consulta **[Leer la notación de simetría](symmetry-notation)**.

## Cómo se distribuyen los grupos

Locus te da cada grupo como un **preajuste de clúster** ya preparado — un paquete autocontenido de pasos de construcción que sueltas en tu grafo de nodos. Los preajustes se nombran con la abreviatura estándar: `p1`, `p2`, `pm`, `pg`, `cm`, `pmm`, `pmg`, `pgg`, `cmm`, `p4`, `p4g`, `p4m`, `p3`, `p31m`, `p3m1`, `p6` y `p6m`. No conectas las reflexiones y rotaciones a mano; el clúster lleva toda la receta para la simetría de ese grupo.

Para usar uno:

1. Busca en la paleta de nodos el grupo que quieres (por ejemplo, `p4m`) y suelta su clúster.
2. Aliméntalo con tu **motivo** — el pequeño dibujo que quieres repetir.
3. Fija el tamaño de la celda y cuántas veces se repite a lo ancho y a lo alto.

Cada clúster te da tres salidas:

- **Patrón** — el teselado terminado.
- **Dominio** — el dominio fundamental, la región más pequeña desde la que se repite el grupo.
- **Guías** — las líneas de reflexión y los centros de rotación, dibujados para que puedas posicionar tu motivo contra la simetría real del grupo.

## Las cuatro retículas

Todo grupo de papel tapiz se construye sobre una **retícula** subyacente — la forma de su celda repetitiva — y los diecisiete se clasifican en **cuatro familias de retícula**. Cada familia tiene su propia página, con cada grupo en ella mostrado como tres figuras: la vista del **teselado** (el motivo repetido, con la tesela del dominio fundamental resaltada y los vectores de celda `V1`/`V2` marcados, y una leyenda de lo que produce el clúster), el **nodo de clúster** del grupo, y la vista de **elementos de simetría** en notación internacional estándar (líneas de reflexión como líneas dobles, líneas de deslizamiento discontinuas, y centros de rotación como hexágono = orden 6, cuadrado = orden 4, triángulo = orden 3, rombo = orden 2). El teselado y su dominio resaltado son las salidas **Patrón**/**Dominio**; la notación es la salida **Guías**.

- **[Retícula oblicua](oblique-lattice)** — `p1`, `p2`. Una celda de paralelogramo general; solo traslaciones y medios giros, sin reflexiones ni deslizamientos.
- **[Retícula rectangular](rectangular-lattice)** — `pm`, `pg`, `pmm`, `pmg`, `pgg`, más las rectangulares centradas (rómbicas) `cm` y `cmm`. Líneas de reflexión y deslizamiento a lo largo de los bordes de la celda.
- **[Retícula cuadrada](square-lattice)** — `p4`, `p4m`, `p4g`. Rotaciones de orden 4, con o sin reflexiones.
- **[Retícula hexagonal](hexagonal-lattice)** — `p3`, `p3m1`, `p31m`, `p6`, `p6m`. Rotaciones de orden 3 y de orden 6, con reflexiones en los dos grupos con reflexión.

## La opción "Upright"

Nueve de los grupos se sitúan sobre una cuadrícula inclinada o hexagonal, lo que significa que el bloque terminado del patrón puede salir como un paralelogramo inclinado en vez de un rectángulo ordenado. Para esos grupos — `p1`, `p2`, `cm`, `cmm`, `p3`, `p6`, `p3m1`, `p31m`, `p6m` — el clúster expone un interruptor **Upright** que endereza el resultado en un bloque alineado a los ejes, más fácil de disponer, recortar y exportar. Los ocho grupos siempre rectangulares no lo necesitan, así que no muestran la opción.

> [!NOTE]
> Activar Upright cuadra solo el Patrón. Las superposiciones de Dominio y Guías mantienen su orientación original, así que no te sorprendas si esas líneas guía quedan en ángulo respecto a un patrón ya cuadrado.

## Actualizar un clúster ya soltado

Cuando sueltas un clúster en tu grafo de nodos, trae su propia **copia embebida** de la receta. Eso hace que tu archivo sea autocontenido — pero también significa que un clúster soltado es una instantánea. Si el preajuste se mejora más tarde, un clúster ya colocado no cambiará por sí solo. Para adoptar una versión actualizada, **vuelve a soltar** una copia nueva desde la paleta.

> [!CAUTION]
> **Confirma contra la versión**
> Los grupos de papel tapiz aquí funcionan a través de los preajustes de clúster distribuidos — ese camino es real y los 17 grupos están cubiertos. Un motor de simetría integrado independiente y dedicado (una forma más pulida, de un solo clic, de cambiar de grupo) todavía está en desarrollo. Trata los clústeres como la forma actual de trabajar, y comprueba tu versión antes de asumir que hay un motor independiente presente.

## Relacionado

- [Leer la notación de simetría](symmetry-notation) — cómo leer los códigos de los grupos, y el cuadro de referencia clásico.
- [Clústeres](clusters) — cómo se comportan los preajustes de clúster en el grafo de nodos.
