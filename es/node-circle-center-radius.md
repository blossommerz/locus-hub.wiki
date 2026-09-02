<!-- breadcrumb -->
[Inicio](Home) › [Primitivas](nodes-primitives) › Círculo: centro y radio

‹ Anterior: [Círculo: centro y punto](node-circle-center-point) | Siguiente: [Círculo: 3 puntos](node-circle-3-points) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-circle-center-radius.png" width="60" alt="Icono del nodo Círculo: centro y radio">&nbsp;&nbsp;&nbsp;Círculo: centro y radio (nodo)</h1>

*Un círculo en cada centro; el radio proviene de un número, del radio de un arco/círculo, o de la longitud de un segmento; o conecta un Campo de valores a Radio para tramas de semitono por círculo guiadas por imagen.*

<p align="center"><a href="../images/es/diagrams/node-circle-center-radius.png"><img src="../images/es/diagrams/node-circle-center-radius.png" width="334" alt="Diagrama del nodo Círculo: centro y radio"></a></p>

**Categoría:** [Primitivas](nodes-primitives) · **Menú Añadir:** Primitivas ▸ Círculo: centro y radio


## Entradas

- **Centro** (punto) — el punto central de cada círculo.
- **Radio** (cualquiera) — el radio en **mm** — un número, una **lista** (un radio por centro), un campo de valores, o tomado del radio de otro arco/círculo o de la longitud de un segmento.

## Salidas

- **Geometría** (región) — un círculo completo por centro, cada uno su **propia región**. Los círculos superpuestos permanecen como formas separadas, no como recortes pares-impares.

## La entrada Radio

El conector **Radio** es de tipo *cualquiera*, así que adopta el color y la forma de lo que conectes — y el nodo lee un radio de cada tipo a su manera.

### Un número

<p align="center"><a href="../images/es/diagrams/node-circle-radius-number.png"><img src="../images/es/diagrams/node-circle-radius-number.png" width="380" alt="Radio a partir de un número"></a></p>

Conecta un número — escrito en el valor de Radio, o proveniente de un nodo [Deslizador](node-slider), [Número](node-number) o [Matemática](node-math). Cada centro obtiene un círculo de exactamente ese radio.

### Un círculo

<p align="center"><a href="../images/es/diagrams/node-circle-radius-circle.png"><img src="../images/es/diagrams/node-circle-radius-circle.png" width="380" alt="Radio a partir de un círculo"></a></p>

Conecta otro círculo (una *región*). El nodo lee el radio exacto de ese círculo y lo reutiliza — leído directamente, nunca medido ni muestreado — así muchos círculos pueden coincidir con un mismo maestro.

### Un arco o un segmento

<p align="center"><a href="../images/es/diagrams/node-circle-radius-curve.png"><img src="../images/es/diagrams/node-circle-radius-curve.png" width="380" alt="Radio a partir de un arco o segmento"></a></p>

Conecta una *curva*. De un **arco** el nodo toma el radio del arco; de un **segmento** recto toma la longitud del segmento. En cualquier caso, esa distancia se convierte en el radio.

### Dos o más puntos

<p align="center"><a href="../images/es/diagrams/node-circle-radius-points.png"><img src="../images/es/diagrams/node-circle-radius-points.png" width="380" alt="Radio a partir de dos o más puntos"></a></p>

Conecta una lista de *puntos*. Con dos puntos, el nodo usa la distancia entre ellos; con tres o más, usa su distancia media desde el centroide — un radio promedio.

### Un campo de valores

<p align="center"><a href="../images/es/diagrams/node-circle-radius-field.png"><img src="../images/es/diagrams/node-circle-radius-field.png" width="380" alt="Radio a partir de un campo de valores"></a></p>

Conecta un *campo* de valores (por ejemplo [Muestrear imagen](node-image-sample) → [Mapeador de curva](node-graph-mapper)). El radio de cada círculo se muestrea del campo en su propio centro, así una cuadrícula de centros se convierte en una trama de semitono — puntos dimensionados según el tono local.

### Una lista de radios

Conecta una **lista** de números y los círculos toman un radio cada uno, emparejados con los centros índice a índice — una [Serie](node-series) pasada por algo de [Matemática](node-math), por ejemplo. Así es como una dispersión de [Filotaxis](phyllotaxis) hace crecer sus flósculos: los radios de índice-√ que colocan los puntos también dimensionan los círculos.

## Relacionados

- **En la vista de modelado:** [Círculo de compás](draw-compass-circle) — dibuja el mismo círculo directamente en el lienzo.
- [Muestrear imagen](node-image-sample) · [Mapeador de curva](node-graph-mapper) · [Aleatorio](node-random) — fuentes de campo de valores para la entrada **Radio**.
- [Nodos compatibles con campos](field-nodes) — qué entradas pueden leer un campo · [El proceso de semitonos](pipeline)
