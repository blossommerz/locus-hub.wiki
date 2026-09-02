<!-- breadcrumb -->
[Home](Home) › Limpiar

‹ Anterior: [Regiones y booleanos](regions-booleans) | Siguiente: [Soldar y costuras](weld-seams) ›

# Modelado — Editar

<!-- /breadcrumb -->

# Limpiar

*Elimina las agujas, picos y astillas que dejan los desfases y los recortes booleanos a lo largo de un contorno.*

Cuando construyes un patrón denso desfasando un motivo y luego recortándolo a un borde, el contorno puede acumular defectos diminutos — bigotes finos como pelos, picos como agujas y astillas de área casi nula. Limpiar los elimina para que la forma se rellene sólidamente y exporte limpia.

## De dónde vienen estos artefactos

No están en tu dibujo original — nacen donde las operaciones se encuentran en ángulos incómodos.

- Un **Desfase redondeado** seguido de un recorte booleano casi tangente es el caso clásico: en la punta de cada banda el borde del desfase se pasa un poco de la esquina y un pequeño muñón vuelve sobre él. Eso es una **aguja de sobrepaso**.
- Una unión donde dos aristas casi se encuentran pero no del todo deja un **bigote** — un vértice que se sale un pelo de la línea sobre la que debería estar.
- Un recorte que rebaja una forma hasta convertirla en astilla deja una **astilla** — un contorno con perímetro real pero casi sin área.

Si se dejan así, causan púas visibles y, peor aún, pueden dejar un contorno que no está del todo cerrado — lo que hace que un relleno descarte la forma entera en vez de rellenarla. En la salida eso aparece como escamas o bandas que simplemente no se rellenan, así que vale la pena limpiarlas antes de exportar.

## Qué hace Limpiar

Limpiar ejecuta una serie de pasadas sobre cada contorno cerrado. Puedes alternar cada una de forma independiente y ajustar su sensibilidad.

- **Soldar puntos** ajusta los vértices de unión que caen dentro de tu tolerancia sobre un único punto compartido, descartando cualquier arista que colapse a la nada. Los extremos de arco se reajustan alrededor de su propio centro y radio, así que un arco sigue siendo un arco verdadero.
- **Eliminar picos** encuentra una unión donde las dos aristas invierten la dirección — una esquina real nunca vuelve sobre sí misma. Un bigote corto se convierte en un puente recto; una aguja de sobrepaso se reasienta sobre una esquina compartida y se descarta el muñón, cuadrando la esquina.
- **Área mínima** descarta cualquier contorno cerrado cuya área verdadera (medida con sus arcos tenidos en cuenta, no solo sus esquinas) caiga por debajo del umbral que fijes — esto es lo que elimina astillas sin tocar bandas finas legítimas.
- **Achatar puntas** achaflana una cúspide genuinamente afilada hasta una punta plana. Está **desactivado por defecto** y rara vez se necesita — déjalo desactivado a menos que específicamente quieras achatar puntas afiladas.
- Una pasada final **sella cualquier hueco residual** con un microsegmento, así que todo contorno sale estanco — lo que permite que se rellene sólidamente bajo cualquier regla de relleno, no solo las simples.

Las pasadas se ejecutan en ese orden, así que una soldadura ordena las uniones antes de que la eliminación de picos reasiente las esquinas y Área mínima limpie lo que queda.

> [!TIP]
> Empieza con los valores predeterminados — Soldar puntos, Eliminar picos y Área mínima activados, Achatar puntas desactivado. Esa combinación cubre el caso de desfase-y-luego-recorte. Recurre a los valores de tolerancia y área solo si un defecto específico sobrevive o se come un detalle legítimo.

> [!CAUTION]
> **Confirmar contra la build**
> Área mínima elimina contornos diminutos enteros por área — fíjala demasiado alta y puedes perder elementos pequeños del patrón que querías conservar. Súbela poco a poco y observa qué desaparece.

## Un comando relacionado: Fusionar puntos coincidentes

Aparte de la limpieza de artefactos, hay un comando **Limpiar: fusionar puntos coincidentes** que consolida los puntos que están unos encima de otros en uno solo, redirigiendo todo lo que los referenciaba. Omite cualquier fusión que rompería una forma (colapsar un segmento a longitud cero, o fusionar el centro de un círculo con el propio círculo), así que es seguro ejecutarlo sobre una construcción que ha acumulado puntos duplicados sueltos.
