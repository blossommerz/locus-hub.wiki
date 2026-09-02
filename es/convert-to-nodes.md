<!-- breadcrumb -->
[Home](Home) › Convertir a nodos

‹ Anterior: [Consolidar](bake) | Siguiente: [Modo de dos ventanas](two-window) ›

# Uniendo Modelado y Nodos

<!-- /breadcrumb -->

# Convertir a nodos

*Convierte una construcción hecha a mano en un grafo de nodos paramétrico y vivo.*

<p align="center"><a href="../images/es/diagrams/convert-before-after.png"><img src="../images/es/diagrams/convert-before-after.png" width="100%" alt="Izquierda, la ventana de Modelado: una construcción a mano — puntos, un tenue círculo de compás, y una forma seleccionada resaltada. Una flecha etiquetada Convertir a nodos apunta a la derecha, a la ventana de Nodos: dos nodos Referencia (A y B) y un Deslizador alimentan un clúster Macro, cuya salida corre hacia un nodo Realizar."></a></p>

Dibujas un motivo a mano en el lienzo de Modelado — puntos, líneas, círculos, una construcción entera. **Convertir a nodos** toma el objeto u objetos que seleccionas y los reconstruye como un **grafo de nodos** que puedes impulsar con deslizadores y puntos de referencia. Todo aquello sobre lo que se apoya tu selección pero que no seleccionaste — los puntos, líneas o curvas aguas arriba de ella — se mantiene vivo en el lienzo y se alimenta como **referencia**. La selección es el límite: selecciona más para convertir más; deja algo sin seleccionar y sigue siendo una entrada viva. Es la contraparte paramétrica de dibujar a mano: bocétalo una vez, luego repítelo y varíalo en el sistema de nodos.

## Qué obtienes

<p align="center"><a href="../images/es/diagrams/convert-anatomy.png"><img src="../images/es/diagrams/convert-anatomy.png" width="100%" alt="El grafo de nodos generado. A la izquierda, dentro de un recuadro discontinuo etiquetado 'raíces, deslizadores e interruptores — se quedan en el lienzo, impulsan el grafo', dos nodos Referencia (A, B), un Deslizador y un Interruptor. Alimentan un nodo de clúster Macro apilado en el medio ('la construcción, empaquetada') — sus entradas incluyen un número t del Deslizador y un booleano 'side' del Interruptor — cuya salida Pattern corre hacia un nodo Realizar a la derecha ('un Realizar por objeto seleccionado')."></a></p>

El resultado viene en tres partes:

- **Puntos raíz, deslizadores e interruptores, guardados aparte.** Los puntos libres de los que cuelga tu construcción se quedan en el lienzo y alimentan el grafo mediante **nodos Referencia** — así que arrastrar un punto raíz en el lienzo impulsa todo el grafo en vivo. Cualquier otra cosa aguas arriba que no seleccionaste — una línea o curva sobre la que se apoya la selección — se referencia de la misma manera, manteniéndose viva en vez de reconstruirse. Los valores libres que no son puntos (la posición de un punto a lo largo de una curva, un recuento de dividir, una distancia de desfase) llegan como **Deslizadores**; y las elecciones de sí o no que hizo tu construcción — el giro de un arco, qué lado toma una tangente o una bisectriz de ángulo — salen como **Interruptores**. Ambos se sitúan fuera del clúster, así que puedes ajustarlos o invertirlos en cualquier momento.
- **La construcción, empaquetada como clúster.** Todo lo derivado de esas raíces — los puntos medios, tangentes, intersecciones, booleanos, etc. — se reconstruye como nodos reales y se envuelve en un único clúster llamado **Macro**. Ábrelo para ver o editar el cableado interior; déjalo colapsado para mantener el grafo ordenado.
- **Un nodo Realizar por objeto seleccionado.** Cada objeto que elegiste obtiene su propio nodo **Realizar** que lo materializa de vuelta en el modelo — un mapeo claro uno a uno, cada uno nombrable individualmente.

Leído de izquierda a derecha, el grafo es: **puntos raíz (+ deslizadores) → el clúster Macro → Realizar**.

## Tu original se queda donde está

La construcción hecha a mano no se destruye. Los objetos que convertiste se **ocultan** — guardados en un grupo llamado **Origen convertido**, recuperable cuando lo necesites. Todo lo que se quedó como entrada viva — los puntos raíz, y cualquier cosa aguas arriba que la selección solo referenció — se mantiene visible y editable en el lienzo, porque eso es lo que impulsa el nuevo grafo.

## Fiel, no solo válido

Convertir a nodos reproduce la **misma** construcción, no simplemente una que funcione. Preserva las decisiones que tomó tu construcción — qué cruce eligió una intersección, la dirección de giro de un arco, el lado de una tangente — así que la geometría reconstruida cae exactamente donde caía la original.

Maneja toda la gama de herramientas de dibujo y construcción — puntos, líneas, rayos, círculos, arcos, elipses, rectángulos y cuadrados, regiones y booleanos, deslizadores, reflexiones, puntos medios y divisiones, tangentes y bisectrices, incluso marcas y imágenes de referencia. Anotaciones como dimensiones y guías no forman parte de la geometría de una construcción, así que simplemente se dejan en su sitio; y en el raro caso de que algo aguas arriba todavía no se pueda reconstruir, Locus te lo dice claramente en vez de convertir solo una parte.

## Notas

- Ejecútalo desde la **paleta de comandos** — es un comando de la ventana de Modelado.
- En el [modo de dos ventanas](two-window), **combina las ventanas primero**; Convertir a nodos construye dentro del grafo de nodos y por ahora necesita ambas ventanas juntas.

> **Convertir a nodos reemplaza la antigua función Macro.** Donde antes definías y reproducías una macro de construcción, ahora la conviertes en un grafo de nodos vivo — más flexible, y se conecta directamente con todo lo demás que puede hacer el sistema de nodos.
