<!-- breadcrumb -->
[Inicio](Home) › [Imagen y campos](nodes-image-fields) › Muestrear imagen

‹ Anterior: [Imagen](node-image) | Siguiente: [Mapeador de curva](node-graph-mapper) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-image-sample.png" width="60" alt="Icono del nodo Muestrear imagen">&nbsp;&nbsp;&nbsp;Muestrear imagen (nodo)</h1>

*Convierte una imagen en un CAMPO de valores (brillo/R/G/B/alfa) para guiar otros nodos; haz clic en las pastillas para fijar el canal y el ajuste (mosaico/espejo/estirar).*

<p align="center"><a href="../images/es/diagrams/node-image-sample-effect.png"><img src="../images/es/diagrams/node-image-sample-effect.png" width="500" alt="Una imagen en degradado a la izquierda convertida en un campo de puntos a la derecha, cada uno dimensionado según el brillo muestreado."></a></p>

<p align="center"><a href="../images/es/diagrams/node-image-sample.png"><img src="../images/es/diagrams/node-image-sample.png" width="334" alt="Diagrama del nodo Muestrear imagen"></a></p>

**Categoría:** [Imagen y campos](nodes-image-fields) · **Menú Añadir:** Imagen y campos ▸ Muestrear imagen


## Entradas

- **Imagen** (cualquiera) — la imagen a muestrear en el espacio.
- **Canal** (desplegable) — qué canal leer: **Brillo** (por defecto), **Rojo**, **Verde**, **Azul**, o **Alfa**. Se muestra como desplegable cuando no está conectado; conecta un entero de 0 a 4 para controlarlo.
- **Ajuste** (desplegable) — cómo se lee el campo fuera de los bordes de la imagen: **Estirar** (fija el borde, por defecto), **Mosaico** (repite), o **Espejo**.

## Salidas

- **Campo** (cualquiera) — el canal muestreado como un campo de posición a valor.

## Relacionados

- [Imagen](node-image) — coloca la imagen que esto muestrea · [Mapeador de curva](node-graph-mapper) — remapea el campo a través de una curva · [Aleatorio](node-random) — un campo de valores a partir de un sorteo aleatorio en vez de una imagen.
- [Nodos compatibles con campos](field-nodes) — qué entradas pueden leer un campo · [El proceso de semitonos](pipeline)
