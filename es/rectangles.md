<!-- breadcrumb -->
[Inicio](Home) › Rectángulos y cuadrados

‹ Anterior: [Compás y regla](compass-straightedge) | Siguiente: [Restringir con Mayús](constrain) ›

# Modelado — Dibujo

<!-- /breadcrumb -->

# Rectángulos y cuadrados

*Construir rectángulos y cuadrados en Locus, y cómo coloca cada herramienta sus puntos.*

<p align="center"><a href="../images/es/diagrams/rectangle-methods.png"><img src="../images/es/diagrams/rectangle-methods.png" width="100%" alt="Tres métodos de colocación, numerados por orden de clic. Rectángulo: alineado a ejes — haz clic en dos esquinas opuestas (1, 2); se mantiene alineado a los ejes. Rectángulo: dirigido — haz clic en dos esquinas adyacentes (1, 2) para fijar una arista inclinada, luego un tercer clic fija el ancho. Cuadrado — haz clic en dos esquinas adyacentes (1, 2); el lado igual se bloquea automáticamente a 90°, indicado por un marcador de ángulo recto y marcas de igual longitud."></a></p>

Locus te ofrece un par de formas de trazar figuras de cuatro lados, cada una adecuada a una forma distinta de pensar la figura que quieres. Esta página cubre las herramientas de rectángulo y cuadrado.

## Rectángulos

Hay dos herramientas de rectángulo, y la diferencia está en qué esquinas haces clic.

El **rectángulo alineado a ejes** se mantiene cuadrado respecto a los ejes horizontal y vertical. Lo colocas haciendo clic en **dos esquinas opuestas** — una esquina y la esquina diagonalmente opuesta a ella. Arrastres lo que arrastres, los lados se mantienen alineados a la cuadrícula.

El **rectángulo dirigido** puede situarse en cualquier ángulo. Lo colocas haciendo clic en **dos esquinas adyacentes** — esa primera arista fija tanto la longitud como la inclinación del rectángulo — y luego fijando el ancho del lado opuesto. Puedes fijar ese ancho de dos formas: haciendo clic en un **punto de paso** por el que debe pasar la arista lejana, o escribiendo un **valor de ancho** directamente. Esta es la herramienta a la que recurrir cuando quieres un rectángulo girado fuera de la cuadrícula.

## Cuadrados

La herramienta **cuadrado** funciona como los dos primeros clics del rectángulo dirigido, pero la forma queda bloqueada en cuadrado. Haces clic en **dos esquinas adyacentes** para fijar un lado, y el otro lado se gira un fijo de 90° respecto a él — así que el ancho siempre coincide automáticamente con la longitud del lado. No hace falta un tercer clic.

> [!TIP]
> También puedes obtener un cuadrado verdadero directamente desde el rectángulo alineado a ejes manteniendo **Mayús** mientras colocas la segunda esquina — fuerza que el ancho y el alto sean iguales. Consulta [Restringir la creación con Mayús](constrain).

## Los rectángulos y cuadrados son contornos, no rellenos

Los rectángulos y cuadrados se dibujan como un **grupo de contorno**, no como un bloque de color relleno. Cada uno es un paquete ordenado de sus cuatro puntos de esquina y cuatro segmentos de borde, mantenidos juntos como un grupo. Esto encaja con el enfoque de Locus de "dibuja las curvas, rellena cuando lo necesites" — obtienes geometría de contorno editable que puedes rellenar más tarde si quieres, en vez de que se te imponga una región sólida desde el principio.

Como las esquinas son puntos reales, puedes arrastrar cualquier esquina para redimensionar, y la forma se mantiene como un rectángulo correcto mientras lo haces. Borrar el rectángulo elimina todo su grupo de forma limpia. Un rectángulo con ancho o alto cero se rechaza, así que no puedes crear uno plano por accidente.

## Relacionado

- **En el grafo de nodos:** [Rectángulo: alineado a ejes](node-rectangle-xy-aligned) · [Rectángulo: dirigido](node-rectangle-directed) · [Cuadrado](node-square) — construye los mismos rectángulos como nodos.
