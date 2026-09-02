<!-- breadcrumb -->
[Home](Home) › Glosario

‹ Anterior: [Referencia de tipos de datos](data-types)

# Referencia

<!-- /breadcrumb -->

# Glosario

*Definiciones en lenguaje sencillo de los términos clave que encontrarás en Locus.*

Los términos con los que te encontrarás más a menudo en la ventana de modelado, el grafo de nodos y las herramientas de patrones.

> [!CAUTION]
> **Confirma contra la versión actual**
> Locus evoluciona rápidamente. Algunos de estos términos describen funciones que todavía se están puliendo — confirma el comportamiento exacto en la versión que estás usando.

## Términos

- **Asociativo** — la forma en que la geometría de Locus permanece conectada a lo que la define. Mueve un punto que la define y todo lo construido sobre él se actualiza, porque la relación se recuerda en lugar de quedar fijada de una vez para siempre.

- **Consolidar (Bake)** — convertir geometría viva y asociativa en formas simples e independientes que ya no se actualizan cuando cambian sus orígenes. Útil cuando quieres congelar un resultado.

- **Puente (Bridge)** — el enlace entre la ventana de Modelado y la ventana de Nodos. Lleva los objetos del lienzo al grafo de nodos y trae de vuelta los resultados materializados.

- **Clúster** — un nodo que empaqueta todo un subgrafo de nodos dentro de un único nodo, dibujado con un aspecto de "pila de papeles" para que destaque. Una forma de ordenar y reutilizar parte de un grafo de nodos.

- **Construcción** — tu diseño como una red viva de geometría relacionada: los puntos, curvas y regiones del lienzo junto con las relaciones que los unen.

- **Separar (Detach)** — desligar una pieza de geometría de lo que la definía, de modo que se vuelve independiente y deja de seguir a su antigua fuente.

- **Campo** — una distribución de valores o direcciones por el espacio a la que un patrón puede responder.

- **Dominio fundamental** — la única tesela de un patrón repetitivo. Cópiala según un grupo de simetría de papel tapiz y las copias llenan el plano sin huecos ni superposiciones.

- **Deslizador de punto (Glider)** — un punto anclado a una curva para que se deslice por ese soporte en vez de moverse libremente. Suelta un punto sobre un segmento, círculo o arco y se vincula a él.

- **Geometría gestionada** — formas creadas para ti por el puente desde el grafo de nodos. Están bloqueadas en el lienzo y su estilo lo define su nodo, no se editan a mano.

- **Nodo** — un único bloque en el grafo de nodos de Nodos. Cada nodo toma entradas, hace un trabajo y pasa los resultados a través de sus conectores. Consulta la [referencia de tipos de datos](data-types) para ver qué fluye entre ellos.

- **Realizar** — materializar el resultado de un nodo en geometría real sobre el lienzo de modelado.

- **Referencia** — un puntero vivo a un objeto existente, para que un nodo u otro objeto pueda usarlo sin copiarlo.

- **Región** — un área rellena y cerrada (a diferencia de una curva abierta). Consulta la [referencia de tipos de datos](data-types).

- **Costura (Seam)** — la línea donde se encuentran dos teselas o piezas de un patrón.

- **Soldar (Weld)** — fusionar en uno los puntos que están unos encima de otros, para que piezas separadas se unan limpiamente. Locus omite cualquier fusión que rompería tu construcción.

- **`_rand`** — una etiqueta de nombre para los patrones que usan aleatoriedad controlada. La variación está restringida dentro de un grupo de simetría de papel tapiz, así que el resultado global sigue siendo una simetría repetitiva estricta.

- **Grupo de simetría de papel tapiz (Wallpaper group)** — una de las 17 formas matemáticas en que un motivo puede repetirse para teselar un plano. Todo patrón de Locus corresponde a uno de ellos.
