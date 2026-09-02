<!-- breadcrumb -->
[Home](Home) › Datos

‹ Anterior: [Intersection Points](node-intersection-points) | Siguiente: [Explode Segment](node-explode-segment) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-data.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Nodos de Datos</h1>

*La categoría Datos de la paleta de nodos.*

Añade estos desde **Datos** en el menú de nodos. Cada uno enlaza a su propia página.

<img src="../images/icons/node-explode-segment.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Segment](node-explode-segment)** — los dos extremos de un segmento (Inicio, Fin).

<img src="../images/icons/node-explode-line.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Line](node-explode-line)** — los dos puntos que definen una línea infinita.

<img src="../images/icons/node-explode-ray.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Ray](node-explode-ray)** — el origen de un rayo y un punto a lo largo de él.

<img src="../images/icons/node-explode-arc.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Arc](node-explode-arc)** — el centro, los extremos y el radio de un arco.

<img src="../images/icons/node-explode-circle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Circle](node-explode-circle)** — el centro y el radio de un círculo.

<img src="../images/icons/node-explode-polygon.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Explode Rectangle / Polygon](node-explode-polygon)** — los puntos de esquina y los segmentos de arista de una forma cerrada.

<img src="../images/icons/node-vertices.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Vertices](node-vertices)** — los puntos de esquina de una región o curva, como puntos; conéctalo a Preview para inspeccionar esquinas o detectar duplicados.

<img src="../images/icons/node-control-points.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Control Points](node-control-points)** — los puntos de control Bézier de cualquier arista cúbica, como puntos (vacío para aristas de línea/arco).

<img src="../images/icons/node-separate-by-type.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Separate by Type](node-separate-by-type)** — divide la geometría en sus puntos sueltos, curvas abiertas y regiones cerradas.

<img src="../images/icons/node-filter-by-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Filter by Area](node-filter-by-area)** — conserva o rechaza regiones cerradas por área (Mín/Máx; Máx 0 = sin límite superior); los puntos y curvas abiertas pasan a Conservados.

<img src="../images/icons/node-filter-by-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Keep Every Nth](node-filter-by-index)** — conserva cada elemento N-ésimo y rechaza el resto (Cada fija el paso, Desfase la fase); ambas salidas están activas.

<img src="../images/icons/node-keep-range.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Keep Range](node-keep-range)** — conserva una serie contigua de elementos (Inicio a Inicio+Cantidad); el resto va a Rechazados.

<img src="../images/icons/node-keep-by-pattern.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Keep by Pattern](node-keep-by-pattern)** — conserva elementos por una máscara de texto (0/1 o T/F) o una lista de índices, conectada desde un nodo Texto; el resto va a Rechazados.
<img src="../images/icons/node-math.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Math](node-math)** — combina dos números (Sumar / Restar / Multiplicar / Dividir) desde un desplegable en línea; protege contra división por cero y resultados no finitos.

<img src="../images/icons/node-separate-xy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Separate XY](node-separate-xy)** — divide un punto en sus números X e Y (dos salidas numéricas).

<img src="../images/icons/node-distance.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Distance](node-distance)** — la distancia en línea recta entre dos puntos, como número; mide un tramo en vez de derivarlo (el segundo vértice de un hexágono, por ejemplo).

<img src="../images/icons/node-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Length](node-length)** — la longitud total de las curvas de entrada: un segmento, un arco, o el perímetro de un contorno completo (piezas de línea + arco sumadas).

<img src="../images/icons/node-angle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Angle](node-angle)** — el ángulo interior en un vértice entre dos lados (Vértice→A, Vértice→B), en grados 0-180; las mismas unidades que el Ángulo de Rotate.

<img src="../images/icons/node-radius.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Radius](node-radius)** — el radio de un círculo o arco (exacto), o la longitud de un segmento, extraído como número.

<img src="../images/icons/node-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Area](node-area)** — el área total encerrada de las regiones de entrada como número (huecos restados, arcos exactos); el gemelo de área de Length.

<img src="../images/icons/node-collect.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Collect](node-collect)** — reúne entradas en una lista; cada elemento se mantiene separado (añade un conector a medida que conectas).

<img src="../images/icons/node-item-at-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Item at Index](node-item-at-index)** — extrae un elemento de una lista por su posición (base 0; los negativos cuentan desde el final).

<img src="../images/icons/node-list-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[List Length](node-list-length)** — cuántos elementos contiene una lista/colección (cada región, curva, punto o rayo es un elemento, la misma división que usa Item at Index); aliméntala a un Máx de Random o a una cantidad de Array.

<img src="../images/icons/node-reverse.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Reverse](node-reverse)** — invierte el orden de los elementos de una lista.

<img src="../images/icons/node-shift.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Shift](node-shift)** — rota el orden de la lista según Cantidad, con envolvente (positivo mueve los elementos del frente al final).

<img src="../images/icons/node-sort.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Sort](node-sort)** — ordena elementos por Área, X, Y, Radio o Ángulo; Descendente lo invierte.

<img src="../images/icons/node-dedupe.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Dedupe](node-dedupe)** — elimina formas duplicadas funcionalmente idénticas (misma forma, mismo lugar, dentro de una tolerancia), conservando la primera; p. ej.

<img src="../images/icons/node-weld-vertices.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Weld Vertices](node-weld-vertices)** — fusiona vértices coincidentes dentro de cada contorno y elimina las aristas de longitud cero que dejan (Tolerancia fija la cercanía); la solución para los redondeos que fallan en puntos duplicados.

<img src="../images/icons/node-cleanup.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Cleanup](node-cleanup)** — elimina artefactos de aguja/astilla: suelda vértices coincidentes, elimina picos (los pelos que deja un recorte booleano casi tangente), y descarta contornos por debajo de un área mínima.

<img src="../images/icons/node-select-outer-edges.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Select Outer Edges](node-select-outer-edges)** — el perímetro de la entrada: cada arista con un solo vecino (las aristas interiores/compartidas tienen dos).

<img src="../images/icons/node-mark-as-seam.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Marcar como costura](node-mark-as-seam)** — marca las aristas dadas (p. ej. de Seleccionar aristas exteriores) como costuras para que Soldar pueda disolver límites de tesela/copia.
