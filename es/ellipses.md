<!-- breadcrumb -->
[Home](Home) › Elipses

‹ Anterior: [Círculos y arcos](circles-arcs) | Siguiente: [Compás y regla](compass-straightedge) ›

# Modelado — Dibujo

<!-- /breadcrumb -->

# Elipses

*Dibuja elipses y arcos elípticos exactos a partir de un centro y dos puntos de eje.*

<p align="center"><a href="../images/es/diagrams/ellipse-tools.png"><img src="../images/es/diagrams/ellipse-tools.png" width="72%" alt="Izquierda: una elipse a partir de tres puntos — un centro, un punto del Eje mayor (el radio hasta él fija el radio largo y la inclinación), y un punto del Eje menor (el radio corto). Derecha: un arco elíptico sobre la misma elipse, barrido desde un punto de inicio hasta un punto de fin con una flecha de recorrido; el resto de la elipse se muestra discontinuo."></a></p>

Las elipses son objetos de construcción de primer nivel en Locus, igual que los círculos y los arcos. Se construyen a partir de tres puntos, se renderizan con exactitud y se mantienen totalmente en vivo — cambia el objetivo de cualquiera de los puntos definitorios y la elipse se reconfigura.

## La herramienta Elipse

Una elipse se define mediante tres puntos: un **centro**, un punto sobre el **eje mayor** (que fija el radio largo y la inclinación) y un **punto del eje menor** (cuya distancia al eje mayor fija el radio corto). Haz clic en esos tres por turnos y Locus dibuja la elipse rellena.

Los tres puntos siguen siendo editables y se les puede cambiar el objetivo, así que la elipse nunca queda "consolidada" — arrastra el centro para moverla, arrastra el punto del eje mayor para alargarla o rotarla, arrastra el punto menor para engordarla o aplanarla.

## La herramienta Arco elíptico

Un arco elíptico es una porción abierta de una elipse. Parte de los mismos tres puntos de forma — centro, mayor, menor — y luego toma un punto de **inicio** y un punto de **fin** sobre la elipse. Haz clic en los tres puntos de forma, luego en un punto de inicio, luego mueve el cursor para barrer el arco por el camino corto o el largo, y haz clic para confirmar. Reproduce exactamente la herramienta de Arco circular.

## Rellenar una elipse

Una elipse cerrada es un objeto **rellenable** de primer nivel, igual que un círculo: selecciónala y usa la herramienta **Región**, o haz clic dentro de ella con la herramienta **Relleno**, y Locus rellena la curva en su lugar — sin necesitar un bucle de región. El relleno aparece en la franja de estilo del panel de Capas y se exporta a SVG. Consulta [Rellenar un círculo o una elipse](circles-arcs#filling-a-circle-or-ellipse).

## Renderizado exacto e intersecciones

Las elipses se dibujan como elipses reales en pantalla, no como cadenas de pequeñas aristas rectas. Los cruces también son exactos: donde una **línea, rayo o segmento** se encuentra con una elipse o un arco elíptico, Locus calcula los puntos de intersección precisos, y se respeta el barrido del arco — un cruce fuera del arco dibujado correctamente no se vincula.

> [!CAUTION]
> **Confirma contra la build**
> Hay un par de límites que conviene tener en cuenta. Donde una elipse se encuentra con un **círculo, arco u otra elipse**, el cruce se resuelve con muy alta precisión pero mediante un método numérico en lugar de una forma cerrada. Y las elipses aún no forman parte del arreglo de relleno por inundación, así que no puedes rellenar por inundación una región contra un límite de elipse. Confirma estos puntos contra tu versión si un diseño depende de ellos.

## Relacionado

- **En el grafo de nodos:** [Elipse](node-ellipse) · [Arco elíptico](node-elliptical-arc) — construye las mismas elipses como nodos.
