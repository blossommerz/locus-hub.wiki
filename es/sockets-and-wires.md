<!-- breadcrumb -->
[Inicio](Home) › Conectores y cables

‹ Anterior: [Cómo funciona el grafo de nodos](overview) | Siguiente: [Añadir y conectar nodos](adding-nodes) ›

# La ventana de Nodos

<!-- /breadcrumb -->

# Conectores y cables

*Cómo codifica el grafo de nodos los tipos de datos — los colores y formas de los conectores, y qué te dicen el color y el grosor de un cable.*

Cada conexión en el grafo de nodos lleva datos **tipados**, y Locus codifica ese tipo en cómo *se ven* el conector y su cable. Una vez que sabes leer los colores y las formas, puedes rastrear lo que lleva cualquier cable sin hacer clic en nada.

## Tipos de conector — color y forma

<p align="center"><a href="../images/es/diagrams/socket-types-legend.png"><img src="../images/es/diagrams/socket-types-legend.png" width="640" alt="Los diez tipos de conector, cada uno mostrado con su forma y color"></a></p>

Cada tipo de dato tiene su propio **color** y su propia **forma**, así puedes distinguir los tipos incluso de un vistazo (incluso si el color es difícil de distinguir). Un **cable se dibuja en el color del tipo que lleva**, así que ambos extremos y la línea entre ellos coinciden.

| Tipo | Color | Forma | Qué lleva |
|---|---|---|---|
| **Número** | `#cc5de8` uva | anillo abierto | un valor simple |
| **Punto** | `#4dabf7` azul | círculo relleno | una posición |
| **Curva** | `#40c057` verde | triángulo | una línea o contorno |
| **Región** | `#ff922b` naranja | cuadrado relleno | un área rellena |
| **Booleano** | `#f06595` rosa | triángulo apuntando a la derecha | un indicador de encendido/apagado |
| **Color** | `#fcc419` amarillo | hexágono relleno | un color RGBA |
| **Imagen** | `#22b8cf` cian | cuadrado en contorno | una imagen ráster |
| **Cadena** | `#aeb6bf` gris pizarra | pentágono | texto |
| **Disparador** | `#845ef7` violeta | rombo hueco | un pulso (ejecución) que activa un nodo manual |
| **Cualquiera** | `#7c8a86` gris neutro | círculo relleno (igual que Punto) | un conector flexible que adopta lo que le des |

## El color del cable sigue al valor

Como un cable toma su color del tipo que lleva, el código de colores te dice el *flujo* de un vistazo. El conector **Cualquiera** es el caso interesante: **adopta el tipo de lo que sea que pase por él**. Conecta una región a un conector `any` y ese conector y su cable se leen como una región (naranja); conecta puntos y se leen en azul. El color que ves es el tipo *en vivo* — así que un cable `any` sigue diciéndote exactamente qué lleva.

## Grosor del cable — un valor frente a una lista

<p align="center"><a href="../images/es/diagrams/wire-thickness-legend.png"><img src="../images/es/diagrams/wire-thickness-legend.png" width="260" alt="Un cable delgado (un solo valor) sobre un cable grueso (una lista — una envoltura translúcida alrededor de un núcleo sólido)"></a></p>

El color te dice *qué tipo* lleva un cable; **el grosor te dice *cuántos*.** Un cable que lleva un **valor único** es una línea delgada. Un cable que lleva **más de una cosa** — varios puntos, todo un conjunto de teselas — se dibuja **grueso**, como una envoltura translúcida alrededor de un núcleo sólido.

Un cable grueso es tu pista de que una **lista** se mueve por esa conexión, no un solo elemento — lo cual importa porque una operación colocada sobre una lista se aplica a cada elemento de ella.

> [!TIP]
> Si un cable se ve más grueso que sus vecinos, lleva una lista. Los cables gruesos después de un nodo como [Recopilar](node-collect) o una [Matriz](node-array) te dicen que la lista sobrevivió a la operación.

## Relacionado

- [Cómo funciona el grafo de nodos](overview) — nodos, conectores, cables y evaluación en vivo
- [Añadir y conectar nodos](adding-nodes)
- [Referencia de tipos de datos](data-types)
