<!-- breadcrumb -->
[Home](Home) › Añadir y conectar nodos

‹ Anterior: [Sockets y cables](sockets-and-wires) | Siguiente: [Deslizadores y entradas numéricas](sliders) ›

# La ventana de Nodos

<!-- /breadcrumb -->

# Añadir y conectar nodos

*Añade nodos desde el menú o la paleta de comandos y conéctalos rápido.*

Hay dos formas de colocar un nodo, y un puñado de pequeños trucos que hacen el cableado rápido cuando el grafo de nodos se llena.

## El menú Añadir

El menú Añadir agrupa los nodos en ocho categorías para que los bloques relacionados queden juntos:

- **Entrada** — fuentes de valores (deslizadores, números, interruptores, aleatoriedad)
- **Datos** — herramientas de listas y colecciones
- **Punto** — posiciones y trabajo con puntos
- **Curva** — líneas y contornos
- **Región** — áreas rellenas
- **Transformar** — mover, rotar, escalar, reflejar
- **Clúster** — los nodos de entrada y salida para construir clústeres reutilizables
- **Puente** — los nodos que mueven geometría hacia y desde el grafo de nodos

Explora una categoría cuando sepas más o menos qué tipo de cosa quieres pero no su nombre exacto.

## La paleta de comandos

Para ir rápido, abre la paleta de comandos y empieza a escribir. Busca en **todo** — cada nodo y comando — y muestra una breve descripción junto a cada resultado para que puedas distinguir nodos parecidos antes de colocar uno. La paleta también **aprende tu orden**: los nodos a los que recurres más suben con el tiempo, así que tus elecciones habituales aparecen primero.

> [!TIP]
> Escribir tres números separados por comas en la paleta crea un deslizador en vez de buscar. Ver [Deslizadores y entradas numéricas](sliders).

> [!TIP]
> **Entrada rápida para fuentes de valores.** Escribe un número suelto y pulsa Intro para soltar un nodo **Número** con ese valor. También puedes escribir una **constante con nombre** — se emparejan de forma difusa, así que unas pocas letras las encuentran — para soltar un Número con ese valor:
>
> - **Matemática:** `pi`, `tau`, `e`, `phi`, `sqrt 2` / `sqrt 3` / `sqrt 5`, `silver`, y `goldenAngle` (137.5°, en los mismos grados que usa Rotar).
> - **Conversiones de unidades:** como [los números de nodo son siempre milímetros](preferences#the-node-graph-is-always-millimeters), estas constantes convierten hacia y desde tu unidad de trabajo. `intomm` (25.4) y `mmtoin`, además de `fttomm` / `mmtoft` y `mtomm` / `mmtom` — y las versiones de **área** `sqintosqmm` / `sqmmtosqin` (y sus equivalentes en pies/metros). Multiplica por uno para mover un valor entre unidades: un nodo Matemática que hace `valor × mmtoin` lee una longitud en mm expresada en pulgadas, `área × sqmmtosqin` convierte mm² en in². Las unidades nuevas que se añaden a la app obtienen sus cuatro constantes automáticamente.
>
> La lista completa, con ejemplos resueltos, está en la página [Constantes y conversiones de unidades](constants).

## Conectar nodos

Para conectar dos nodos, arrastra desde un socket de **salida** a un socket de **entrada**. La conexión solo se acepta si los dos extremos son de tipos compatibles — un tipo coincidente, o un socket *any* que acepta cualquier cosa.

### Soltar un nodo sobre un cable

No hace falta desconectar y volver a conectar para insertar un nodo a mitad de camino. Arrastra un nodo sobre un cable existente y, si tiene una entrada y una salida compatibles con lo que ese cable transporta, el cable se ilumina con un halo discontinuo para previsualizar el empalme. Suéltalo ahí y Locus reconecta la conexión para que pase **a través** de tu nuevo nodo — el enlace original se sustituye por dos, uno hacia el nodo y otro desde él.

Esta es la forma rápida de soltar un Rotar o un Estilo en medio de una cadena ya terminada.

## Pequeños ahorros de tiempo

- **Tab** confirma el campo que estás editando y salta al **siguiente valor editable** del nodo, con su texto preseleccionado. Mayús+Tab retrocede. Un nodo con varios campos — digamos la X y la Y de un punto — se rellena sin tocar el ratón.
- **Doble clic en el encabezado de un nodo** para renombrarlo. Tu nombre personalizado va a la izquierda; el tipo subyacente del nodo se queda a la derecha en texto más pequeño y claro para que nunca pierdas de vista qué es. Borra el nombre para volver al predeterminado.
- **Clic derecho en un nodo ▸ Ayuda** abre la página wiki de ese nodo en el visor de documentación integrado en la app — la forma más rápida de ir de un nodo a su referencia.

> [!NOTE]
> Renombrar un nodo es solo una etiqueta — no cambia lo que hace el nodo ni cómo se conecta.
