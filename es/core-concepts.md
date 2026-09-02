<!-- breadcrumb -->
[Home](Home) › Conceptos básicos

‹ Anterior: [Licencias y activación](licensing) | Siguiente: [Recorrido por la interfaz](interface-tour) ›

# Primeros pasos

<!-- /breadcrumb -->

# Conceptos básicos

*Las ideas que da por sentadas el resto del manual — construcción frente a grafo de nodos, geometría exacta, asociatividad, y la ley del compás y la regla.*

Un puñado de ideas recorren todo lo que hay en Locus. Entenderlas una vez hace que el
resto del manual encaje.

## Construcción frente a grafo de nodos

Locus tiene **dos formas de crear geometría**, y son complementarias:

- **Construcción** (ventana de Modelado) — construyes objetos a mano, cada uno definido
  en relación con otros: un punto medio *de* dos puntos, una tangente *a* un círculo, una
  intersección *de* dos líneas. Es directo y visual.
- **Grafo de nodos** (ventana de Nodos) — describes la geometría como un flujo de datos a través de nodos.
  Es paramétrico y repetible: un deslizador puede impulsar cien copias.

Ninguno reemplaza al otro. Típicamente **dibujas un motivo por construcción** y luego
**lo repites y varías en el grafo de nodos**.

<p align="center"><a href="../images/es/diagrams/two-ways.png"><img src="../images/es/diagrams/two-ways.png" width="100%" alt="Dos paneles uno junto al otro. Izquierda, la ventana de Modelado: una construcción de compás y regla — puntos A y B, el segmento entre ellos, dos arcos de compás cruzándose, y la mediatriz por su punto medio, construida a mano. Derecha, la ventana de Nodos: un pequeño grafo de nodos, un nodo Segmento conectado a un nodo Rotar, describiendo la geometría como un flujo de datos."></a></p>

## El color te dice el tipo

Locus codifica por color cada **tipo de dato**, y el mismo color significa el mismo tipo
*en todas partes donde mires* — así que una vez que la paleta hace clic, puedes leer toda la interfaz de
un vistazo.

Empieza en los **menús**. El icono de una herramienta se tiñe según lo que *produce*: las herramientas de puntos
son azules, las herramientas de curvas (segmentos, líneas, círculos) son verdes, y las herramientas de región (los
booleanos) son naranjas.

<p align="center"><a href="../images/es/diagrams/colour-menus.png"><img src="../images/es/diagrams/colour-menus.png" width="80%" alt="Dos menús abiertos. En Dibujar, las herramientas Punto y Punto medio tienen iconos azules (crean puntos) mientras que Segmento, Círculo y Rectángulo son verdes (crean curvas). En Combinar, Unión, Intersecar, Diferencia y Relleno son todos naranjas (crean regiones)."></a></p>

Elige una herramienta y ese color se propaga directamente. El **nodo** que crea lleva el
color en su **encabezado**; su socket de **salida** es del mismo color; y cualquier **cable**
que sale de él también se dibuja en ese color.

<p align="center"><a href="../images/es/diagrams/colour-headers.png"><img src="../images/es/diagrams/colour-headers.png" width="88%" alt="Tres mini nodos. Un nodo Punto tiene un encabezado azul, un socket de salida circular azul y un cable azul; un nodo Segmento es verde con un socket triangular verde y un cable verde; un nodo Unión es naranja con un socket cuadrado y un cable naranja — el mismo color en el encabezado, el socket y el cable en cada caso."></a></p>

Así que un encabezado verde, un socket verde y un cable verde están todos diciendo lo mismo:
*esto es una curva*. Los sockets añaden una **forma** además del color — una copia de seguridad
segura para daltónicos — así que puedes seguir distinguiendo tipos sin depender solo del color. Ver la
paleta completa en [Tipos de datos](data-types), y cómo se leen los cables en
[Sockets y cables](sockets-and-wires).

## Todo es asociativo

Los objetos recuerdan cómo se definieron. Una mediatriz *sabe* que biseca un
segmento en particular; mueve el segmento y la mediatriz se mueve. En el grafo de nodos, cambiar un
valor aguas arriba reevalúa todo lo que está aguas abajo. Rara vez editas la geometría directamente —
editas las **definiciones**, y la geometría sigue.

## Líneas y arcos exactos

Toda la geometría es **analítica** — líneas y arcos reales con matemática exacta detrás, no
polilíneas fingiendo ser curvas. El núcleo booleano (unión / intersecar / diferencia)
devuelve **arcos verdaderos**, así que los trazados se mantienen suaves y las esquinas se encuentran limpiamente a cualquier zoom.

## La ley del compás y la regla

El lienzo de Modelado sigue una ley de diseño:

> Nada en la construcción que un **compás y una regla** no pudieran hacer.

Sin escribir un ángulo, sin transportador, sin vértices colocados numéricamente. Esta es
una restricción deliberada que mantiene las construcciones honestas y, para el trabajo de patrones, exactas.

> [!NOTE]
> **El grafo de nodos es una capa paramétrica**
> La ley del compás y la regla gobierna el lienzo de **construcción**. El grafo de
> **nodos** es una capa paramétrica que deliberadamente va más allá — desfases, booleanos,
> rotación y matrices en cualquier ángulo, cuadrículas, campos guiados por imagen. Piensa en el lienzo
> como la construcción pura y el grafo de nodos como la máquina que la repite y varía.

## Unidades

Locus trabaja internamente en milímetros — el tamaño real de la pieza terminada.
Donde aparecen las medidas, están a esa escala del mundo real.

## El puente

<p align="center"><a href="../images/es/diagrams/realize-reference-bridge.png"><img src="../images/es/diagrams/realize-reference-bridge.png" width="100%" alt="Flujo de datos a través de la división Modelado | Nodos: un objeto dibujado en la ventana de Modelado se trae al grafo de nodos mediante un nodo Referencia (un puntero vivo, modelo → grafo de nodos), fluye a través de operaciones de nodos, y llega a un nodo Realizar cuya salida se envía de vuelta al modelo como geometría realizada que gestiona el grafo de nodos (grafo de nodos → modelo). Referenciar y Realizar son los dos puentes de dirección opuesta entre las ventanas."></a></p>

Las dos ventanas intercambian geometría mediante dos nodos:

- **Referenciar** toma un objeto del modelo y lo alimenta *hacia dentro* del grafo de nodos.
- **Realizar** toma la geometría del grafo de nodos y la hace *real* en el modelo.

Todo lo que construyes finalmente fluye a través de este puente. Ver
**[Uniendo Modelado y Nodos](realize)**.

## Relacionado

- [Comunidad y soporte](community) — haz preguntas, comparte tu trabajo y consigue una licencia.
