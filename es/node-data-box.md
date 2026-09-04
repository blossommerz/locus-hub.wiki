<!-- breadcrumb -->
[Inicio](Home) › [Visualización](nodes-display) › Inspeccionar

‹ Anterior: [Realizar](node-realize) | Siguiente: [Trabajar con clústeres](clusters) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-data-box.png" width="60" alt="Icono del nodo Inspeccionar">&nbsp;&nbsp;&nbsp;Inspeccionar (nodo)</h1>

*Muestra una lectura de texto de cualquier dato que fluya hacia dentro — cada tipo de dato recibe una descripción propia y específica de su tipo, y hacer clic en una línea resalta esa pieza en la ventana de Modelado.*

<p align="center"><a href="../images/es/diagrams/node-data-box.png"><img src="../images/es/diagrams/node-data-box.png" width="334" alt="Diagrama del nodo Inspeccionar"></a></p>

**Categoría:** [Visualización](nodes-display) · **Menú Añadir:** Visualización ▸ Inspeccionar


## Entradas

- **Datos** (cualquiera) — el valor a mostrar como texto.

## Lo que muestra

Inspeccionar adapta su lectura a cualquier tipo de valor que llegue, ya sea un valor único o una lista:

- **Número** — el valor, formateado de forma sencilla.
- **Booleano** — `true` o `false`.
- **Cadena de texto** — el texto entre comillas, o `(empty string)` (cadena vacía).
- **Punto** — las coordenadas `(x, y)` de cada punto, una por línea. Un valor multipunto también recibe una línea de resumen con el cuadro delimitador.
- **Curva** — cada contorno como `closed`/`open` (cerrado/abierto) · número de segmentos · longitud, y cada rayo como su punto de inicio. Una línea de construcción infinita se lee `infinite line` (línea infinita) y queda excluida de la longitud total del resumen. El resumen totaliza el número de contornos, el número de segmentos y la longitud total.
- **Región** — cada contorno como `fill`/`hole` (relleno/hueco) · área · número de curvas. El resumen totaliza el número de grupos, el área neta, el área bruta y el número de huecos.
- **Color** — hexadecimal más `rgb(...)`, con un porcentaje `α` añadido siempre que el color no sea totalmente opaco.
- **Imagen** — dimensiones en píxeles y porcentaje de opacidad; el resumen da sus límites en el espacio del mundo.
- **Dimensión** — el tipo y el valor medido de cada dimensión (una longitud, un ángulo en grados, o un radio/diámetro). Un valor multidimensión recibe un recuento en su resumen.
- **Campo** (lo que genera [Muestrear imagen](node-image-sample)) — su resolución de muestreo; el resumen da sus límites en el espacio del mundo cuando hay una vista previa disponible.
- **Vacío** (nada conectado, o un resultado vacío) — un guion.

## Listas

Conecta una lista e Inspeccionar numera cada elemento en su propia línea. Cuando todos los elementos comparten un tipo, un bloque de resumen debajo los totaliza — los números obtienen mín/máx/suma/media, los booleanos obtienen un reparto verdadero/falso, otros tipos obtienen un recuento. Una lista que mezcla tipos se marca como `mixed` (mixta), y cada línea se etiqueta con el tipo de su propio elemento.

## Clic para resaltar

Haz clic en una línea del cuerpo del nodo Inspeccionar para resaltar esa pieza específica de geometría en la ventana de Modelado — un punto de una lista, un solo contorno de una curva multicontorno, una región, una dimensión entre varias, o un elemento completo de una lista. Esto solo muestra como fantasma los datos que llevan geometría (puntos, curvas, regiones, dimensiones, imágenes); una línea escalar, de color o de campo no tiene nada que resaltar.

## Salidas

_Ver la descripción anterior._
