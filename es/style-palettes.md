<!-- breadcrumb -->
[Inicio](Home) › Paletas de estilo y Reentintar

‹ Anterior: [Soldar y costuras](weld-seams) | Siguiente: [Cotas](dimensions) ›

# Modelado — Edición

<!-- /breadcrumb -->

# Paletas de estilo y Reentintar

*Ocho trazos ya preparados por paleta — grados de lápiz, plumillas de rotring técnico, estándares de delineación — elegidos desde el panel de Capas y aplicados a todo un dibujo en un solo paso.*

Cada objeto que dibujas lleva un **trazo**: un color, un ancho y un discontinuo opcional. En vez de fijarlos a mano, Locus te da **paletas de estilo** — conjuntos con nombre de ocho trazos ya preparados con los que entintas desde la franja de estilo del **[panel de Capas](layers-panel)**. Elige una paleta, haz clic en una muestra, y la geometría seleccionada toma ese trazo.

## El ancho de trazo son milímetros reales

El ancho de un trazo se mide en **milímetros**, no en píxeles de pantalla — los mismos grosores que usaría un delineante (la serie ISO 128 recorre 0,13, 0,18, 0,25, 0,35, 0,50, 0,70, 1,00, 1,40 mm). Los anchos escalan con el zoom, así que una línea fina de 0,13 mm y una línea gruesa de 1,4 mm mantienen su relación real mientras haces zoom, y se exportan a esos tamaños reales.

## Las muestras pueden ser translúcidas

El color de una muestra puede llevar su propia opacidad — los ocho pigmentos de la paleta **Colored Pencil** están todos entintados a opacidad parcial, por lo que se leen translúcidos en vez de planos. Rellena o entinta con una muestra de opacidad por debajo del 100% y la geometría a la que se aplica se representa translúcida en esa medida, igual que el Alfa de un nodo Color.

## Las ocho paletas

<p align="center"><a href="../images/es/diagrams/style-palettes.png"><img src="../images/es/diagrams/style-palettes.png" width="100%" alt="Las ocho paletas de estilo en una cuadrícula — cada paleta como una fila de sus ocho ranuras de trazo ordenadas (Graphite de 4H a 6B, plumillas ISO de Rapidograph, anillo de tono de Colored Pencil, Sepia, ISO 128 codificado por discontinuo, Blueprint, AutoCAD, Fusion), con las ranuras alineadas en columnas a través de cada paleta"></a></p>

Cada paleta son ocho muestras que comparten una idea. Una muestra de solo trazo reentinta una forma sin tocar su relleno.

*Las ocho paletas de trazo de tinta de dibujo. Aplica una muestra para reentintar una forma; **Reentintar** mapea cada objeto a la misma ranura de una paleta nueva. Los trazos se muestran en sus pesos reales en milímetros, así que la progresión de anchos y las ranuras codificadas por discontinuo de ISO / Blueprint se leen fielmente.*

- **Graphite** — grados de lápiz de 4H a 6B; el trazo se oscurece y engrosa a la vez. *(Sobre un fondo oscuro esta paleta se convierte en **Chalk** — la misma progresión, en tonos pálidos.)*
- **Rapidograph** — una sola tinta negra, ocho plumillas a lo largo de la serie de anchos ISO 128.
- **Colored Pencil** — ocho pigmentos translúcidos de un solo peso, distribuidos uniformemente alrededor del círculo de tonalidad (OKLCh, luminosidad y croma constantes) — para distinguir partes, no para jerarquía. El gris pertenece a Graphite.
- **Sepia** — bistre y agalla de hierro, el registro de manuscrito, en diluciones desde un lavado tenue hasta la tinta a plena intensidad.
- **ISO 128** — el estándar de delineación, donde el **patrón de discontinuo lleva el significado**: visible, oculta, eje, fantasma, plano de corte, cota, achurado.
- **Blueprint** — azul cianotipo: sobre papel la inversión de diazo, sobre fondo oscuro la propia impresión.
- **AutoCAD** — los colores de índice (rojo / amarillo / verde / cian / azul / magenta / …) sobre negro, con el grosor de línea codificado por color — espacio modelo, no un plotteado.
- **Fusion** — el estado de restricción como color: negro es resuelto, azul todavía tiene libertad, naranja es construcción.

## Claro y oscuro son conjuntos separados

Las paletas están creadas **dos veces** — una para un fondo claro, otra para uno oscuro — porque un trazo no es indiferente al fondo: el 6B casi negro de Graphite desaparece en un lienzo oscuro, así que su forma oscura (**Chalk**) recorre la progresión al revés en trazos pálidos para significar lo mismo. Cambiar la app entre claro y oscuro te mantiene en la misma paleta — las ranuras coinciden entre los dos conjuntos — y las muestras simplemente se rehacen para el nuevo fondo.

## Aplicar un estilo, y qué hereda la geometría nueva

Haz clic en una muestra para entintar la selección actual. Con **nada** con estilo seleccionado, la muestra que elijas se vuelve **pegajosa** — la geometría nueva la toma. Pero cuando *sí* tienes algo seleccionado y sus objetos coinciden en un estilo, la geometría nueva hereda **ese** en su lugar, así que lo que dibujas coincide con lo que ya hay. Vaciar la selección revierte a la muestra pegajosa.

## Copiar estilo — el cuentagotas

Para hacer que un objeto se parezca a otro, usa **Copiar estilo** (el cuentagotas — desde la paleta de comandos). Selecciona primero el objeto u objetos que quieres cambiar, ejecuta Copiar estilo, luego haz clic en el objeto cuyo aspecto quieres: todo su estilo — **relleno, color de trazo, ancho y discontinuo** — se entrega a tu selección en un solo paso. Un campo que el origen no lleva (digamos que no tiene relleno) se *borra* en los destinos en vez de dejarse atrás, así que el resultado coincide de verdad con el origen. Se aplica como un solo deshacer, y **Esc** cancela la elección.

## Reentintar — restilizar todo un dibujo

**Reentintar** lleva un dibujo entero a la paleta seleccionada de una sola vez. El estilo actual de cada objeto se compara con las muestras de cada paleta y se reentinta a la **misma ranura** del destino — el *HB* de Graphite se convierte en el *medio* de Sepia, el *oculto* de ISO 128 se convierte en el *oculto* de Blueprint, y así sucesivamente. Es un solo paso de deshacer, y funciona a través de un cambio claro↔oscuro: busca en ambos conjuntos creados, así que un objeto entintado en modo claro sigue reentintándose correctamente después de que cambies a oscuro.

El discontinuo también se compara: un objeto discontinuo nunca colapsa sobre una muestra sólida (o el *oculto* de ISO 128 se leería como *visible fino*, que solo se diferencia por su discontinuo), y entintar en una ranura sólida borra un discontinuo que dejó la ranura anterior.

> [!TIP]
> Las paletas cambian **cómo** se lee un dibujo — su tinta — no la geometría. Reentintar es la forma más rápida de ver una construcción como lápiz, como un plano cianotipo, o en el registro de delineación ISO sin volver a dibujar nada.

## Relacionado

- [El panel de Capas](layers-panel) — donde vive la franja de estilo
- [Temas](themes) — los colores propios de la interfaz de la app, algo distinto de estas tintas de dibujo
- [Exportar SVG](export-svg) · [Exportar DXF](export-dxf)
