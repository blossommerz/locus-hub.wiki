<!-- breadcrumb -->
[Inicio](Home) › La cadena de semitonos

‹ Anterior: [Filotaxis](phyllotaxis) | Siguiente: [Nodos sensibles a campos](field-nodes) ›

# Campos guiados por imagen

<!-- /breadcrumb -->

# La cadena de semitonos

*Guiar geometría desde una imagen — Imagen → Muestrear imagen → Mapeador de curva → un nodo sensible a campos → Realizar.*

Locus puede guiar geometría a partir de una **imagen**, de modo que una foto o un degradado se convierte en un campo de puntos, líneas o teselas variables — un semitono. Es una cadena de nodos pequeña y componible.

## La cadena

1. **Imagen** — carga una imagen ráster en el grafo de nodos.
2. **Muestrear imagen** — lee el brillo de la imagen (o un canal concreto) en un
   **campo de valores**: una función que devuelve un número para cualquier punto del espacio, según el
   píxel que haya ahí. Gestiona cómo la imagen se envuelve o se estira sobre tu diseño.
3. **Mapeador de curva** — remapea esos valores a través de una curva editable (como las
   Curvas de Photoshop), con mínimo/máximo de salida — así controlas cómo el brillo se traduce en tu efecto.
   Tiene un interruptor de vista previa para el fantasma del campo en el lienzo.
4. **Un nodo sensible a campos** — conecta el campo a un nodo que acepte uno (Escalar, Desfase,
   Radio de círculo, Ángulo de rotar, Colocar, …). El nodo muestrea el campo **por elemento**,
   dándole a cada forma un valor según dónde está.
5. **[Realizar](realize)** — hace real el campo de geometría resultante.

## El ejemplo canónico

<p align="center"><a href="../images/es/diagrams/pipeline-placement.png"><img src="../images/es/diagrams/pipeline-placement.png" width="70%" alt="Lienzo de modelado: una imagen de degradado radial suave colocada por sus dos puntos de esquina inferior etiquetados LL y LR, con un solo contorno de cuadrado pequeño en el origen"></a></p>

<p align="center"><a href="../images/es/diagrams/pipeline-array.png"><img src="../images/es/diagrams/pipeline-array.png" width="70%" alt="El cuadrado único dispuesto en una cuadrícula de 21 por 21 cuadrados que cubre el área de la imagen, con los puntos de esquina LL y LR marcados"></a></p>

<p align="center"><a href="../images/es/diagrams/pipeline-graph.png"><img src="../images/es/diagrams/pipeline-graph.png" width="100%" alt="El grafo de nodos: los puntos referenciados LL y LR entran en un nodo Imagen que muestra la miniatura del degradado, hacia Muestrear imagen; una Región cuadrada referenciada entra en Matriz; Matriz entra en la geometría de Escalar y el campo de la imagen entra en la entrada de escala de Escalar; Escalar entra en una Vista previa, con vistas previas también en la imagen y en la matriz"></a></p>

<p align="center"><a href="../images/es/diagrams/pipeline-result.png"><img src="../images/es/diagrams/pipeline-result.png" width="70%" alt="El resultado del semitono: un campo de cuadrados negros, grandes en el centro brillante y que se afinan hasta puntos diminutos hacia los bordes oscuros, con los puntos de esquina LL y LR marcados"></a></p>

Una cuadrícula de formas pequeñas → **Escalar** guiado por un campo de imagen → cada forma dimensionada por el
brillo local = un semitono clásico. Sustituye Escalar por Rotar o Desfase y la misma
imagen guía un efecto distinto. Aquí está de principio a fin.

**1 — Coloca la imagen y dibuja el motivo.** Referencia dos puntos como las esquinas inferiores de la imagen (LL, LR), luego dibuja un cuadrado pequeño en el origen — la forma a repetir.

**2 — Dispón el cuadrado en matriz sobre la imagen.** Un nodo **Matriz** llena el área de la imagen con copias — aquí una cuadrícula de 21×21 con un espaciado de 11 mm.

**3 — El grafo de nodos.** La **Región cuadrada** referenciada alimenta **Matriz**; el brillo de la imagen (**Imagen → Muestrear imagen**) alimenta la entrada *Escala* de **Escalar**; **Matriz** alimenta la *Geometría* de **Escalar**. Escalar muestrea el campo por copia. (Este ejemplo mínimo muestra la vista previa de cada etapa y se salta el Mapeador de curva opcional.)

**4 — El resultado.** Cada copia se escala según el brillo que hay debajo — grande donde la imagen es brillante, reduciéndose a nada donde es oscura. Un semitono.

## A continuación

Consulta [Nodos sensibles a campos](field-nodes) para ver qué entradas leen un campo.
