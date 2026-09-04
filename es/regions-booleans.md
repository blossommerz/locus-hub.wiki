<!-- breadcrumb -->
[Inicio](Home) › Regiones y booleanas

‹ Anterior: [Duplicar, separar y propiedad](duplicate-detach) | Siguiente: [Limpiar](cleanup) ›

# Modelado — Edición

<!-- /breadcrumb -->

# Regiones y booleanas

*Convierte curvas en regiones rellenas y combínalas con Unión, Intersecar y Diferencia exactas.*

Una región es una forma cerrada y rellena — el elemento constructivo que unes, restas y desfasas para componer un patrón. Locus mantiene las regiones exactas: cuando un borde es curvo, se mantiene como un arco verdadero, no como una aproximación troceada.

## Construir una región

Hay tres formas de hacer una.

- **A partir de puntos.** Elige tres o más puntos y Locus rellena el polígono que encierran. Si una esquina tiene dos o más puntos reales apilados en el mismo sitio, aparece un selector para que elijas cuál es esa esquina — la misma desambiguación que se usa en otros sitios para una pila de puntos coincidentes (consulta [Puntos](points#picking-among-stacked-points)). Volver a hacer clic en tu primera esquina cierra el bucle **por posición**, no por el objeto de punto exacto que elegiste, así que la región sigue cerrando de forma fiable incluso cuando su inicio y su fin resuelven a puntos distintos pero coincidentes.
- **A partir de bordes que encierran.** Selecciona curvas que ya cierran un bucle y conviértelas en una región rellena. Cuando los extremos están casi tocándose, Locus los suelda para que el borde cierre limpiamente (recibirás una breve confirmación cuando ocurra).
- **Rellenando un espacio encerrado.** Recurre a Relleno (el bote de pintura) y haz clic dentro de cualquier área que las curvas ya encierren. Locus traza las curvas circundantes, recorta el borde de ellas, y te entrega una región real — una que se mueve y se actualiza con la geometría de la que se recortó, y que se borra limpiamente cuando la eliminas. Relleno funciona contra segmentos rectos, arcos y círculos, y también contra **líneas infinitas y rayos** — un triángulo hecho de tres líneas, o dos segmentos y un rayo, cada uno inunda hasta un bucle limpio.

> [!NOTE]
> Relleno necesita un espacio genuinamente encerrado. Haz clic en un área abierta y no pasa nada. Hacer clic exactamente sobre una línea de borde es ambiguo — desplázate un poco hacia dentro de la región en su lugar.

> [!CAUTION]
> **Confirma contra la versión**
> Relleno todavía no puede inundar contra un borde de elipse o arco elíptico — solo se reconocen como muros los bordes rectos, los arcos circulares y los círculos.

## Unión, Intersecar, Diferencia

<p align="center"><a href="../images/es/diagrams/regions-booleans.png"><img src="../images/es/diagrams/regions-booleans.png" width="100%" alt="Dos regiones superpuestas A y B, luego los tres resultados booleanos — Unión (su contorno fusionado), Intersecar (la lente compartida) y Diferencia (A menos B, una media luna) — cada uno mostrando el área conservada rellena con las dos entradas en fantasma como contornos discontinuos"></a></p>

Las tres operaciones booleanas combinan regiones, y cada resultado vuelve como **geometría exacta** — los arcos se mantienen como arcos. Este es el motor booleano analítico propio de Locus, así que una forma de círculo y arco sobrevive a la operación en vez de degradarse en un polígono de muchos lados.

*Las mismas dos regiones bajo cada operación: **Unión** las fusiona en una sola forma, **Intersecar** conserva solo el área que comparten, y **Diferencia** devuelve A menos B. En cada panel de resultado las dos entradas aparecen en fantasma para que puedas leer qué se conservó.*

- **Unión** suelda todo en una sola región — toda la entrada fusionada en una única forma rellena, con sus huecos y todo.
- **Intersecar** conserva solo el área que comparten dos formas.
- **Diferencia** resta — devuelve la primera forma menos el resto.

### Trabajar sobre una lista

Intersecar y Diferencia **entienden listas**, lo que convierte recortar un patrón entero a una forma en un solo paso.

- La entrada **A** es el *sujeto* — si contiene muchas regiones separadas, cada una se procesa individualmente, así que una lista de diez formas de entrada da hasta diez formas de salida.
- La entrada **B** es la *herramienta* — una sola forma que recorta o resta de cada sujeto.

Así que para recortar un campo completo de motivos hasta un borde, alimenta el campo en A y el borde en B con Intersecar. Una sola región en A se comporta exactamente como una booleana simple de dos formas.

> [!TIP]
> Diferencia depende del orden — siempre es la primera forma menos el resto. Si una resta sale invertida o vacía, intercambia cuál forma es el sujeto.

## Desfasar una región

**Desfase** agranda o encoge el borde de una región por una distancia que fijas, resolviendo las esquinas como agudas, redondeadas, achaflanadas o dejadas abiertas. Un desfase de cero deja pasar la forma sin cambios. Desfase es cómo conviertes el contorno de un patrón en una banda cortable, y encaja de forma natural con el flujo de trabajo booleano de arriba.

Para redondear y biselar esquinas, consulta los nodos [Redondeo](node-fillet) y [Chaflán](node-chamfer).
