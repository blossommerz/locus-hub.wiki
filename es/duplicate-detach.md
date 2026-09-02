<!-- breadcrumb -->
[Home](Home) › Duplicar, separar y propiedad

‹ Anterior: [Herramientas de transformación](transform-tools) | Siguiente: [Regiones y booleanos](regions-booleans) ›

# Modelado — Edición

<!-- /breadcrumb -->

# Duplicar, separar y propiedad

*Haz una copia independiente, corta un objeto de su construcción y entiende qué objetos son propietarios de cuáles.*

## Duplicar

**Duplicar** (menú Editar, o ⌘D — Ctrl+D en Windows) crea un **clon independiente** del
objeto o grupo seleccionado. La copia es algo propio: lleva sus propias aristas de
contorno en lugar de compartirlas con el original, así que editar o añadir una costura
a una tesela ya no cambia su copia, y borrar una tesela solo elimina sus propias aristas.

La copia sigue apoyándose en los mismos puntos subyacentes que el original — así que
cae en la misma retícula — pero todo lo que la hace un objeto separado está clonado.
El resultado es un nivel superior limpio y una eliminación simple y predecible.

<p align="center"><a href="../images/es/diagrams/duplicate-result.png"><img src="../images/es/diagrams/duplicate-result.png" width="100%" alt="Izquierda, el modelo: un triángulo sobre los puntos A, B, C y su copia independiente desplazada debajo sobre puntos nuevos D, E, F. Derecha, el panel de Capas: dos regiones Triangle de nivel superior, la original anidando los puntos A, B, C, la copia anidando los puntos totalmente nuevos D, E, F, así puedes ver que la copia está construida sobre sus propios puntos."></a></p>

> [!NOTE]
> Como un duplicado tiene sus propias aristas, los cambios por arista no viajan entre
> un objeto y su copia. Si quieres que los dos se mantengan en sincronía, transforma el
> original en su lugar — consulta [Herramientas de transformación](transform-tools).

### Un objeto simple frente a un grupo

Duplicar trata los dos casos de forma un poco distinta:

- **Un objeto simple** (un solo círculo, región, segmento — no un grupo) se copia
  **totalmente independiente.** Sus puntos definitorios también se copian en profundidad
  y toda la copia se desplaza un pequeño paso constante en pantalla respecto al
  original, así que es una traslación independiente que puedes mover a cualquier
  lugar sin tocar la fuente.
- **Un grupo** se copia sobre los **mismos puntos subyacentes** que el original — cae
  en la misma retícula — así que los dos se mantienen registrados a la cuadrícula de
  puntos compartida.

Ambos son de solo lectura respecto a la geometría que copian, así que duplicar nunca
altera un clúster o una retícula existentes.

## Separar

**Separar** corta un objeto de su **linaje de construcción** — la cadena de puntos y
pasos a partir de la que se construyó. Copia los puntos definitorios que necesita en
puntos libres nuevos, así que el andamiaje original se puede borrar sin llevarse el
objeto con él. Así es como levantas una forma de la geometría sobre la que se
construyó (por ejemplo, una construcción apoyada en un SVG importado) y dejas que
se sostenga por sí sola.

<p align="center"><a href="../images/es/diagrams/detach-result.png"><img src="../images/es/diagrams/detach-result.png" width="100%" alt="Izquierda, el modelo: un triángulo cuyos puntos de esquina ahora muestran flechas de arrastre — libres para moverse. Derecha, el panel de Capas antes y después: antes, los tres puntos del Triángulo son calculados (impulsados por su construcción); después de Separar, el mismo Triángulo se sostiene sobre tres puntos libres nuevos D, E, F propios."></a></p>

Separar tiene cuidado con la geometría compartida: si un punto o arista también lo
usa algo fuera de tu selección, copia esa pieza en lugar de arrastrar consigo al
vecino. Separar una tesela nunca altera a una gemela contigua.

## Propiedad de objetos, en términos sencillos

Los objetos en Locus pueden **poseer** otros objetos. Un objeto poseído se anida bajo
su propietario en el panel de Capas, viaja con él, y se elimina cuando se elimina su
propietario. Por ejemplo, una región es propietaria de sus propias aristas de contorno
— le pertenecen, viven bajo ella, y desaparecen con ella.

- Los objetos **independientes** son los que hiciste directamente. Se sitúan en el
  nivel superior y se sostienen por sí solos.
- Los objetos **poseídos** pertenecen a un padre y se anidan debajo de él.

Duplicar y Separar tratan ambos sobre la propiedad: Duplicar le da a una copia sus
**propias** aristas (en lugar de compartirlas), y Separar libera un objeto de aquello
sobre lo que se construyó para que se vuelva independiente.

## Separar frente a Consolidar

Suenan parecidos pero cortan lazos distintos:

- **Separar** corta un objeto de su **construcción** — los puntos y pasos a partir de
  los que se dibujó.
- **Consolidar** corta un resultado del **grafo de nodos** — convierte la geometría
  producida por nodos en geometría de construcción libre y editable a mano.

Si tu objeto salió del grafo de nodos y quieres editarlo a mano, eso es Consolidar,
no Separar. Consulta [Consolidar](bake).
