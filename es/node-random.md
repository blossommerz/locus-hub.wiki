<!-- breadcrumb -->
[Inicio](Home) › [Entrada](nodes-input) › Aleatorio

‹ Anterior: [Color](node-color) | Siguiente: [Botón](node-button) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-random.png" width="60" alt="Icono del nodo Aleatorio">&nbsp;&nbsp;&nbsp;Aleatorio (nodo)</h1>

*Un número aleatorio con semilla — el primo aleatorio del Deslizador.*

<p align="center"><a href="../images/es/diagrams/node-random.png"><img src="../images/es/diagrams/node-random.png" width="334" alt="Diagrama del nodo Aleatorio"></a></p>

**Aleatorio** produce un valor extraído del mismo tipo de serie que usa un [Deslizador](node-slider): se ajusta a **Mín + k·Paso** dentro de **[Mín, Máx]**. La **Semilla** elige *qué* valor sale — cambia la semilla para volver a tirar — así que el resultado es estable hasta que una de sus entradas cambia, en lugar de parpadear en cada recálculo.

Tiene dos salidas, y la diferencia es la clave de los patrones aleatorios:

- **Valor** es un único número — una sola tirada para todo el grafo de nodos.
- **Por punto** es un *campo espacial*: una tirada nueva en cada sitio donde se muestrea, una elección por posición de la retícula. Cada tirada está ligada al **índice del sitio** — su lugar en el orden de emisión de la retícula — no a sus coordenadas, así que la elección de un sitio **se mantiene pegada a ese sitio** aunque muevas, escales o rotes todo el campo. Así es como una dispersión `_rand` da a cada celda de un patrón su propia tesela aleatoria que sobrevive a ser transformada.

**Categoría:** Entrada · **Menú Añadir:** Entrada ▸ Aleatorio

## Entradas

- **Semilla** (número) — qué valor extraer; cámbiala para volver a tirar.
- **Mín** / **Máx** (número) — los extremos del rango.
- **Paso** (número) — el incremento al que se ajusta la tirada.

## Salidas

- **Valor** (número) — una tirada, compartida en todos los sitios donde está conectada. Se ajusta a la serie **Mín + k·Paso**; cambia **Semilla** para volver a tirar.
- **Por punto** (campo) — un *campo de valores*, no un número simple: una tirada distinta en cada sitio donde se muestrea, cada una ajustada a la misma serie **Mín + k·Paso**. Como es un campo, solo se conecta a **entradas compatibles con campos** (las que muestrean una vez por sitio — ver el consejo); conéctalo a una entrada numérica normal y no se leerá como número. Cada tirada está ligada al **índice** de su sitio, así que el campo es determinista — el mismo sitio siempre recibe la misma elección hasta que cambien **Semilla**, **Mín**, **Máx** o **Paso**, y la elección sigue al sitio a través de cualquier transformación.

> [!TIP]
> Conecta **Por punto** a una entrada compatible con campos — una que se muestrea una vez por sitio — para variar cada copia de forma independiente: un **Índice** de [Colocar](nodes-transform)/PlaceVariant, un **Ángulo** de [Rotar](nodes-transform), un **Radio** de [Círculo](nodes-primitives). Conecta **Valor** para un único número aleatorio compartido.

## Relacionado

- [Muestrear imagen](node-image-sample) · [Mapeador de curva](node-graph-mapper) — las otras formas de construir un campo de valores, guiadas por una imagen en lugar de una tirada aleatoria.
- [Nodos compatibles con campos](field-nodes) — qué entradas pueden leer un campo · [El pipeline de semitono](pipeline)
