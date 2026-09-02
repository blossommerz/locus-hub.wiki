<!-- breadcrumb -->
[Home](Home) › Nodos que admiten campos

‹ Anterior: [La cadena de semitonos](pipeline) | Siguiente: [El archivo .locus](locus-format) ›

# Campos guiados por imagen

<!-- /breadcrumb -->

# Nodos que admiten campos

*Qué entradas de nodo aceptan un campo de valores, para que una imagen pueda impulsarlas por elemento.*

<p align="center"><a href="../images/es/diagrams/field-nodes-effects.png"><img src="../images/es/diagrams/field-nodes-effects.png" width="100%" alt="Seis paneles, el mismo campo de imagen radial impulsando un nodo distinto que admite campos en cada uno: Escala (cuadrados dimensionados por brillo), Radio del círculo (círculos), Rotar (cuadrados girados), Ancho del rectángulo (barras que se ensanchan), Desfase (contornos anidados), y Rotar y Escalar (marcas que crecen y giran a la vez) — más grandes hacia el centro brillante, encogiéndose hasta nada en los bordes oscuros"></a></p>

Un **campo de valores** es un número que varía a través del espacio (consulta
[La cadena de semitonos](pipeline)). Ciertas entradas de nodo aceptan un campo en
lugar de un solo número — cuando lo hacen, el nodo muestrea el campo **una vez por elemento**,
así que cada forma de una lista obtiene su propio valor según su posición.

*Una imagen, seis resultados — el mismo campo conectado a un nodo distinto en cada panel. Cada forma muestrea el campo en su propia posición, así que el efecto crece hacia el centro brillante y se desvanece en los bordes oscuros.*

## Entradas que leen un campo

- **Escala** — factor por elemento (alrededor del centroide de cada elemento). El
  impulsor canónico de semitonos.
- **Desfase** — distancia de desfase por elemento.
- **Círculo** — radio por elemento.
- **Rotar** — ángulo (en grados) por elemento.
- **Rectángulo** — ancho dirigido por elemento.
- **Colocar** — la rotación y la escala aplicadas a cada estampado, muestreadas en
  cada punto de destino.

## Cómo saberlo

Si una entrada numérica acepta un campo, conectar un campo en ella simplemente funciona — el valor
se vuelve por elemento en lugar de uniforme. Conecta un número normal y la entrada se comporta
con normalidad (el mismo valor en todas partes).

> [!CAUTION]
> **La lista crece**
> Con el tiempo se van añadiendo más entradas que admiten campos (radio de redondeo/chaflán, espaciado de matriz y
> otras se han discutido). Confirma el conjunto actual contra la build al finalizar
> esta página.
