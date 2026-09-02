<!-- breadcrumb -->
[Inicio](Home) › Herramientas de transformación

‹ Anterior: [Seleccionar objetos](selection) | Siguiente: [Duplicar, separar y propiedad](duplicate-detach) ›

# Modelado — Edición

<!-- /breadcrumb -->

# Herramientas de transformación

*Mueve, rota, escala y refleja objetos enteros como construcciones en vivo — así que editar el origen actualiza el resultado.*

## El menú Transformar

<p align="center"><a href="../images/es/diagrams/transform-tools.png"><img src="../images/es/diagrams/transform-tools.png" width="100%" alt="Las cuatro herramientas de transformación del lienzo, cada una sobre un motivo en forma de L. Mover: el origen arrastrado a lo largo de un vector hasta una copia movida. Escalar: una copia redimensionada crecida desde un centro a lo largo de rayos de proyección. Rotar: el original a las 9 en punto girado en sentido horario alrededor de un centro hasta una copia rotada. Reflejar: una copia reflejada a través de una línea de espejo, con su lateralidad invertida. En cada caso el origen es neutro, el resultado lleva el acento, y el control de la herramienta (vector, centro, arco, eje) en gris."></a></p>

El menú Transformar tiene cuatro formas de dar nueva forma a un objeto directamente en el lienzo:
**Mover**, **Escalar**, **Rotar** y **Reflejar**. Cada una toma un objeto
existente — o un grupo entero — y produce un resultado en vivo del mismo tipo.

Antes de transformar, selecciona los puntos sobre los que quieres actuar. Ejecutar **Seleccionar
raíces** primero es la configuración habitual: captura los puntos fundacionales para que toda la
construcción se mueva junta mientras todo lo construido encima se mantiene conectado. Consulta
[Seleccionar objetos](selection).

### Mover, Escalar, Rotar

Estos tres comparten una interacción. Eliges un **centro** alrededor del cual trabajar, luego un
punto de **referencia**, luego arrastras un **tirador**:

- **Mover** — desliza la selección la cantidad que arrastres, sin redimensionar ni girar.
- **Escalar** — redimensiona alrededor del centro; cuán lejos está el tirador del centro
  frente a la referencia fija el factor.
- **Rotar** — gira alrededor del centro por el ángulo entre la referencia y el
  tirador.

También puedes escribir valores exactos. Pulsa una tecla numérica durante el flujo para abrir un
cuadro de valor — un factor para escalar, grados para rotar, o un desplazamiento para mover — y
aplícalo con precisión.

> [!NOTE]
> La rotación cuenta los **grados positivos como sentido horario** en pantalla.

Mientras arrastras, Locus dibuja retroalimentación de la operación: un círculo y una línea para
escalar, radios y un arco para rotar, un vector para mover. Los clics de referencia y tirador
se ajustan a intersecciones y a curvas cercanas.

### Reflejar

Reflejar refleja un objeto entero a través de un eje en una **imagen especular en vivo** del
mismo tipo — los segmentos siguen siendo segmentos, los arcos siguen siendo arcos, los círculos
mantienen su radio, y los grupos reflejan a sus miembros. Es un comando de selección: selecciona el
objeto o los objetos a reflejar más una línea, segmento o rayo para usar como eje de reflexión, luego
ejecuta Reflejar. Si hay una sola línea infinita seleccionada, esa es el eje; en caso contrario se usa
la última línea que seleccionaste.

## Estas son construcciones asociativas

<p align="center"><a href="../images/es/diagrams/transform-assoc.png"><img src="../images/es/diagrams/transform-assoc.png" width="90%" alt="Un reflejo como construcción en vivo. Antes: una L original y su copia reflejada a través del eje. Después de editar el original — su brazo vertical dibujado el doble de alto — la copia reflejada se actualiza para coincidir automáticamente. La copia sigue al origen."></a></p>

Lo clave del menú Transformar: cada resultado se mantiene **enlazado a su
origen**. Si vuelves atrás y mueves, redimensionas o editas el original, la copia
transformada se actualiza para coincidir automáticamente. Borra el origen (o el eje, en el caso de un
reflejo) y el resultado desaparece con él. Esto es lo que convierte a estas en verdaderas
construcciones en vez de ediciones de una sola vez.

> [!TIP]
> Como el enlace está en vivo, puedes esbozar un motivo, reflejarlo o disponerlo en matriz, y luego
> seguir refinando el original — toda la disposición lo sigue.

## No es lo mismo que las matrices del grafo de nodos

No confundas estas transformaciones de construcción con los nodos de matriz del grafo de
nodos, que estampan muchas copias en una cuadrícula:

- **Matriz** — una cuadrícula ortogonal simple: una cantidad y un espaciado en X e Y.
- **Matriz: dirigida** — dispone teselas a lo largo de dos direcciones arbitrarias en vez de
  filas y columnas rectas, para retículas cizalladas, oblicuas, hexagonales o centradas. También
  ofrece una opción **Upright** para evitar que una retícula inclinada se incline, así
  el bloque general tiende a rectangular mientras cada celda sigue cayendo exactamente en
  la retícula.

Recurre al menú Transformar cuando quieras mover o reflejar un objeto específico y
quieras que las ediciones lo sigan; recurre a los nodos de matriz cuando quieras un campo de
repeticiones. Consulta el [grafo de nodos](node-library) para las matrices.
