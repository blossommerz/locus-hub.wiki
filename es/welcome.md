<!-- breadcrumb -->
[Inicio](Home) › Bienvenida

Siguiente: [Cómo surgió Locus](history) ›

# Primeros pasos

<!-- /breadcrumb -->

# Bienvenido a Locus Studio

*Qué es Locus Studio, para quién es, y cómo encajan sus dos ventanas.*

<a href="../images/welcome/two-windows.png"><img src="../images/welcome/two-windows.png" width="100%" alt="La interfaz completa de Locus Studio: la ventana de Modelado a la izquierda mostrando un patrón de tesela ojival azul en construcción, el panel de Capas en el medio listando los objetos agrupados de la construcción, y la ventana de Nodos a la derecha con el grafo de nodos Tesela → Desfase → clúster p1 que repite el motivo"></a>

Locus Studio es una aplicación para diseñar **patrones geométricos** de forma paramétrica.
Se construyó desde cero para sustituir un mosaico de herramientas de diseño de propósito general por
una sola aplicación que habla el lenguaje de la geometría directamente: construcción exacta, simetría y salida vectorial limpia.

## La idea de las dos ventanas

<a href="../images/welcome/finished-pattern.png"><img src="../images/welcome/finished-pattern.png" width="100%" alt="Un patrón terminado de Locus: un tejido entrelazado de teselas de hueso/H en gris con contornos blancos sobre un fondo oscuro, teselado a través del plano"></a>

Todo en Locus vive en uno de dos espacios de trabajo, y están enlazados en vivo:

- La **ventana de Modelado** es un lienzo de geometría dinámica. Colocas puntos y construyes con
  segmentos, líneas, rayos, círculos, arcos, bisectrices, tangentes y booleanas — cada una
  una construcción real que se mantiene editable. Arrastra un punto definitorio y todo lo construido
  a partir de él se actualiza.

- La **ventana de Nodos** es un grafo de nodos de flujo de datos visual, construido a mano en el lienzo. Los conectores tipados
  llevan datos a lo largo de cables de nodo a nodo — un deslizador hacia el radio de un círculo, una cuadrícula hacia
  una matriz — y el resultado se materializa de vuelta en la ventana de Modelado.

Te moverás entre ellas constantemente. Un buen modelo mental: **la ventana de Modelado es
donde dibujas y decides; la ventana de Nodos es donde parametrizas y repites.**

## Para qué sirve

El objetivo final es un **patrón terminado y utilizable**. Locus conoce los 17 grupos de simetría
de papel tapiz, puede dispersar teselas bajo aleatoriedad controlada, y puede guiar
geometría desde una imagen para crear campos al estilo semitono. Los diseños terminados se exportan como
**SVG** — trazados vectoriales limpios y exactos, listos para usar en cualquier herramienta que lea vectores.

## Cómo se ve la geometría aquí

Locus mantiene la geometría como **líneas y arcos exactos**, no como polilíneas que
aproximan curvas. Su motor booleano devuelve arcos verdaderos de la unión, la intersección y la diferencia.
En la práctica eso significa que las esquinas se encuentran donde deben y las curvas se mantienen suaves a cualquier
zoom — lo cual importa para cualquier salida precisa.

## A dónde ir después

- **[Instalación y arranque](install)** — pon la app en marcha.
- **[Un recorrido por la interfaz](interface-tour)** — qué hay en pantalla.
- **[Tu primer patrón](first-pattern)** — un recorrido completo.
- **[Conceptos fundamentales](core-concepts)** — las ideas que da por sentadas el resto del manual.

## Relacionado

- [Comunidad y soporte](community) — haz preguntas, comparte tu trabajo y consigue una licencia.
