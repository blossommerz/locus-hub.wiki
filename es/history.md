<!-- breadcrumb -->
[Home](Home) › Cómo surgió Locus

‹ Anterior: [Bienvenida](welcome) | Siguiente: [Comunidad y soporte](community) ›

# Primeros pasos

<!-- /breadcrumb -->

# Cómo surgió Locus

*El camino desde un experimento en Blender hasta una app nativa de geometría exacta por curvas.*

Locus empezó con una decisión: tomarse en serio los grupos de simetría de papel tapiz como una forma de guiar el diseño para fabricación. La pregunta abierta era en qué construirlo.

Empecé en mi programa 3D favorito, Blender, usando sus nodos de geometría. Conseguí que la simetría funcionara — pero en cuanto pasé a formas curvas, aparecieron los límites de un modelo de vértice/arista/cara. Una malla solo puede aproximar una curva, y ni siquiera las curvas paramétricas simples eran realmente posibles.

Así que reescribí los sistemas de simetría en Rhino y Grasshopper. Eso resolvió la mayor parte de la geometría, pero la herramienta en sí se sentía lenta y torpe — potente, pero nunca del todo adecuada para un trabajo geométrico limpio.

Con el tiempo empecé de cero, como una aplicación web ligera. A medida que crecía, cada vez más partes necesitaban un backend compilado de verdad — y ahí es donde está Locus hoy: una aplicación en Tauri y Rust que compila a una app nativa para Mac o Windows, con geometría exacta de líneas y arcos de principio a fin.

La última pieza vino de pensar en quién podría usarlo. No todo el mundo habla inglés — así que en vez de apoyarme en palabras, construí la interfaz basada en iconos que Locus tiene ahora, donde las herramientas hablan en imágenes.

## Relacionado

- [Bienvenido a Locus Studio](welcome) — qué es y cómo encajan las dos ventanas.
