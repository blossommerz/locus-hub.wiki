<!-- breadcrumb -->
[Home](Home) › Trabajar con clústeres

‹ Anterior: [Inspeccionar](node-data-box) | Siguiente: [Entrada](node-cluster-input) ›

# Clústeres

<!-- /breadcrumb -->

<h1><img src="../images/icons/clusters.png" width="60" alt="Icono de Clústeres">&nbsp;&nbsp;&nbsp;Clústeres</h1>

*Reduce una receta a un único nodo reutilizable que puedes editar, guardar y estampar.*

Un **clúster** reduce una subreceta completa a un único nodo. En vez de un enredo de una docena de nodos, obtienes un nodo ordenado con solo los sockets que importan — y puedes reutilizarlo en distintos diseños.

## Crear un clúster

<p align="center"><a href="../images/es/diagrams/cluster-before.png"><img src="../images/es/diagrams/cluster-before.png" width="100%" alt="Un grafo de nodos construyendo una mediatriz: un segmento de referencia s1 alimenta a Descomponer segmento, cuyos puntos Inicio y Fin alimentan a dos nodos Círculo: Centro y punto; los dos círculos alimentan a Puntos de intersección, cuyos dos puntos se extraen con dos nodos Elemento en índice y se unen con un nodo Línea."></a></p>

<p align="center"><a href="../images/es/diagrams/cluster-after.png"><img src="../images/es/diagrams/cluster-after.png" width="100%" alt="El mismo grafo tras Agrupar selección: los ocho nodos de construcción se sustituyen por una única ficha de clúster apilada etiquetada Perp Bisector con una etiqueta Clúster, exponiendo solo una entrada Segmento y una salida Línea, conectada desde s1 a una Vista previa."></a></p>

Selecciona los nodos que quieres agrupar y ejecuta **Agrupar selección** — desde el **menú Clúster** (botones en la parte superior del menú, tanto en la barra de menú nativa como en el menú dentro de la ventana) o desde la búsqueda de nodos. Locus los envuelve en un nodo de clúster, manteniendo intacta cada conexión con el resto del grafo de nodos. Para volver a desarmarlo, selecciona el clúster y ejecuta **Desagrupar selección** — recuperas los nodos originales, conectados exactamente como antes.

*Antes — una receta de mediatriz: ocho nodos convirtiendo un segmento en la línea que lo biseca.*

*Después de **Agrupar selección** — los ocho nodos colapsan en un único clúster **Perp Bisector**, mostrando solo los sockets que importan: un **Segmento** de entrada, una **Línea** de salida.*

## Editar dentro de un clúster

<p align="center"><a href="../images/es/diagrams/cluster-inside.png"><img src="../images/es/diagrams/cluster-inside.png" width="100%" alt="Dentro del clúster Perp Bisector. Un rastro de migas de pan que dice Root luego Perp Bisector se sitúa en la esquina superior izquierda. La construcción va de izquierda a derecha entre dos nodos límite: un nodo Entrada Segmento a la izquierda y un nodo Salida Línea a la derecha, que declaran los sockets de cara Segmento y Línea del clúster."></a></p>

**Haz doble clic en el cuerpo de un clúster** para entrar y editar sus nodos hijos en su lugar. Un rastro de migas de pan (Root ▸ Clúster ▸ …) en la parte superior muestra a qué profundidad estás; haz clic en una miga o pulsa **Esc** para volver a salir. Los clústeres pueden anidarse, así que puedes descender por varios niveles.

*Dentro del clúster — el rastro de migas de pan (**Root ▸ Perp Bisector**) muestra dónde estás y te devuelve al exterior. Los nodos de **Entrada** y **Salida** en cada extremo son los que declaran los sockets de cara del clúster.*

Las ediciones dentro de un clúster se propagan hacia fuera de inmediato — tu patrón en la ventana del modelo sigue actualizándose mientras trabajas, y guardar siempre es correcto incluso a mitad de una edición.

## Sockets de Entrada y Salida

Los sockets de un clúster provienen de nodos especiales de **Entrada de clúster** y **Salida de clúster** que viven dentro de él. Cada Entrada trae un valor desde el padre; cada Salida devuelve un resultado hacia fuera. Añádelos desde la categoría Clúster mientras estás dentro de un clúster, y su orden de arriba a abajo fija el orden de los sockets en la cara del clúster — arrastra uno arriba o abajo para reordenar.

### Entradas editables en línea

Si una entrada de clúster alimenta un número simple dentro — un recuento, o la opción Enderezar de abajo — su socket se vuelve **editable en línea**: haz doble clic en él y escribe un valor, sin necesidad de cableado. Las entradas que llevan geometría permanecen solo por cable, ya que no hay nada que escribir para una forma.

## Reutilización entre diseños

Guarda un clúster terminado una vez y estámpalo en cualquier archivo. **Clic derecho en un clúster** para guardarlo — **Guardar en la biblioteca** (mantenerlo en Locus para reutilizarlo) o **Guardar en archivo** (escribirlo para compartirlo). Un clúster de biblioteca aparece tanto en la búsqueda de nodos como **Biblioteca: &lt;nombre&gt;** como bajo el **desplegable Biblioteca del menú Clúster**, que lista cada clúster guardado listo para soltar. En la app de escritorio la biblioteca **persiste entre sesiones**, así que tus clústeres guardados están ahí la próxima vez que abras Locus.

Las instancias soltadas son totalmente autocontenidas — la receta viaja dentro del clúster, así que un archivo guardado lleva todo lo que necesita sin dependencia externa.

## Enderezar en clústeres de grupos de papel tapiz

Los clústeres de grupo de papel tapiz cuya retícula es oblicua — p1, p2, cm, cmm, p3, p6, p3m1, p31m y p6m — exponen una entrada **Enderezar**. Actívala para desalinear el bloque de repetición para que quede cuadrado a la página en vez de seguir el ángulo de la retícula oblicua o hexagonal. Los ocho grupos siempre rectangulares no la ofrecen, porque su bloque ya está enderezado.

## Los clústeres de grupo de papel tapiz sueldan las aristas de sus teselas

Todo clúster de grupo de papel tapiz (los 17 grupos, normales y `rand`) **suelda las aristas de tesela coincidentes por defecto** — las costuras donde una copia repetida se encuentra con la siguiente se disuelven en una única arista en vez de dejarse como dos aristas superpuestas una encima de la otra. Eso es lo que mantiene limpia una exportación para corte láser o basada en líneas: sin líneas duplicadas que trazar dos veces, sin hueco donde el redondeo de coma flotante deja una grieta capilar entre teselas.

La soldadura no está expuesta en la cara del clúster — se fija en el nodo de teselado interno. Si necesitas las costuras sin soldar (por ejemplo, para seleccionar e inspeccionar aristas de tesela individuales), haz doble clic para entrar en el clúster y desactiva Soldar directamente en ese nodo.

> [!CAUTION]
> **Confirmar contra la build**
> Qué grupos exponen Enderezar, si la soldadura está activada por defecto, y el conjunto exacto de clústeres de grupo de papel tapiz disponibles, puede diferir en tu versión — comprueba lo que realmente hay en el clúster que tienes delante.

## Clúster frente a Grupo

Dos cosas suenan parecido pero hacen trabajos distintos:

- Un **clúster** es funcional: empaqueta nodos reales en un único nodo reutilizable con sus propios sockets, editable por dentro y guardable en la biblioteca.
- Un **Grupo** es cosmético: un fondo coloreado que ordena el lienzo sin reducir nada. Ver [Mantener el grafo de nodos ordenado](organizing).

## Los nodos de Entrada y Salida de clúster

Dentro de un clúster, estos dos nodos declaran sus sockets — solo están disponibles mientras estás editando un clúster.

<img src="../images/icons/node-cluster-input.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Entrada](node-cluster-input)** — declara un socket de entrada del clúster.

<img src="../images/icons/node-cluster-output.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Salida](node-cluster-output)** — declara un socket de salida del clúster.
