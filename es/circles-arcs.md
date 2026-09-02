<!-- breadcrumb -->
[Home](Home) › Círculos y arcos

‹ Anterior: [Líneas, rayos y segmentos](lines) | Siguiente: [Elipses](ellipses) ›

# Modelado — Dibujar

<!-- /breadcrumb -->

# Círculos y arcos

*Dibuja círculos por centro y punto, por radio de compás, o por tres puntos, y traza arcos exactos.*

<p align="center"><a href="../images/es/diagrams/circle-methods.png"><img src="../images/es/diagrams/circle-methods.png" width="100%" alt="Tres formas de construir un círculo. Círculo: Centro y punto — un centro y un punto sobre el círculo, unidos por un radio en forma de radio de rueda. Círculo: Centro y radio — el radio tomado de otro objeto: un círculo fuente transfiere su radio al nuevo círculo. Círculo: 3 puntos — el circuncírculo que pasa por tres puntos. El círculo producido es azul; los puntos que lo definen y la geometría fuente son oscuros."></a></p>

Los círculos y arcos en Locus son exactos — se mantienen como geometría circular real de principio a fin, en vez de aproximarse con muchas aristas cortas. Esa precisión es lo que permite que los booleanos, desfases y exportaciones salgan limpios.

## Círculo por centro y punto

El círculo más directo: haz clic en un centro, luego haz clic en un segundo punto que quede sobre el círculo. La distancia entre ellos es el radio. Como ambos son puntos vivos, arrastrar cualquiera de los dos redimensiona o mueve el círculo, y todo lo construido sobre él lo sigue.

## Círculo por centro y radio (el compás)

El círculo de compás fija su radio a partir de un **valor** en vez de un punto sobre el círculo. Haz clic en un centro, luego proporciona el radio de una de dos maneras:

- Escribe un **número**.
- Toma el radio de un objeto existente — haz clic en un segmento (su longitud se vuelve el radio) o en otro círculo o arco (su radio se vuelve el radio).

Cuando tomas el radio de otro objeto, el vínculo se mantiene vivo: redimensiona esa fuente y todo círculo de compás construido a partir de ella también se redimensiona. Esta es la manera de mantener una familia de círculos anclados a un tamaño compartido y editable.

## Círculo por tres puntos (circuncírculo)

Haz clic en tres puntos y Locus dibuja el único círculo que pasa por todos ellos — el circuncírculo. Su centro y radio se derivan de los tres puntos, así que se mantiene vivo mientras los arrastras. Si los tres puntos caen en línea recta no hay círculo que dibujar, y ese caso simplemente se omite.

## La herramienta Arco

<p align="center"><a href="../images/es/diagrams/arc-winding.png"><img src="../images/es/diagrams/arc-winding.png" width="70%" alt="El mismo centro, inicio y fin en ambos paneles. Arco menor: barrer el cursor por el camino corto confirma el arco más corto (la alternativa, el arco más largo, se muestra discontinuo). Arco mayor: barrer por el camino largo confirma el arco más largo (el más corto discontinuo). Una flecha muestra la dirección de barrido a lo largo del arco confirmado."></a></p>

Un arco es un círculo parcial. Haz clic en un centro, luego en un punto de inicio, luego **gira el cursor** para barrer el arco hasta su final — el arco se previsualiza en vivo mientras te mueves, y el clic lo confirma. El radio viene de la distancia entre el centro y el inicio.

Girar es lo que te da control sobre hacia dónde va el arco. Bárrelo por el camino corto para el arco menor, o lleva el cursor por el camino largo para confirmar el arco mayor. (Cuando un arco se construye en cambio a partir de un conjunto fijo de tres puntos, toma el camino corto entre ellos.)

## Rellenar un círculo o una elipse

Un círculo completo (o una [elipse](ellipses)) es un objeto **rellenable** de primera clase — no necesitas envolverlo en un bucle de región para darle un relleno. Dos formas de hacerlo:

- Selecciona el círculo y usa la herramienta **Región**, o
- Elige la herramienta **Relleno** y haz clic **dentro** del círculo.

En cualquier caso Locus rellena la curva cerrada en su lugar. Su muestra de Relleno se muestra entonces en la franja de estilo de Capas, su interior se vuelve seleccionable con clic, y el relleno **exporta a SVG** (ver [Exportar SVG](export-svg)). Cuando los círculos se anidan, hacer clic con la herramienta Relleno rellena el **más pequeño** que encierra el clic.

> [!TIP]
> Como los círculos y arcos se mantienen exactos, un boolean entre ellos vuelve como arcos — no como una aproximación poligonal — y los desfases y la exportación a SVG también se mantienen exactos. Recurre a arcos reales en vez de a polígonos de muchos lados siempre que la precisión importe.

## Relacionado

- **En el grafo de nodos:** [Círculo: Centro y punto](node-circle-center-point) · [Círculo: Centro y radio](node-circle-center-radius) · [Círculo: 3 puntos](node-circle-3-points) · [Arco](node-arc) — construye los mismos círculos y arcos como nodos.
