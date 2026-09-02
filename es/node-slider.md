<!-- breadcrumb -->
[Home](Home) › [Entrada](nodes-input) › Deslizador

‹ Anterior: [Input](nodes-input) | Siguiente: [Number](node-number) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-slider.png" width="60" alt="Icono del nodo Deslizador">&nbsp;&nbsp;&nbsp;Deslizador (nodo)</h1>

*Una fuente numérica arrastrable que puedes conectar a muchas entradas a la vez.*

<p align="center"><a href="../images/es/diagrams/node-slider.png"><img src="../images/es/diagrams/node-slider.png" width="282" alt="Diagrama del nodo Deslizador"></a></p>

El **Deslizador** es la entrada de trabajo del grafo de nodos: un número que fijas arrastrando, conectado a tantas entradas aguas abajo como quieras. Como todo el grafo de nodos está en vivo, arrastrar el deslizador actualiza en tiempo real todo lo que alimenta — una cantidad de repeticiones, un ángulo, un radio, un espaciado.

Un deslizador solo puede caer en valores de su propia serie — empezando en su **Mín** y subiendo por **Paso** (Mín, Mín + Paso, Mín + 2·Paso, …) hasta **Máx**. Ya sea que lo arrastres, escribas un valor, o lo fijes en el diálogo de configuración, el resultado se ajusta a un miembro real de esa serie.

**Categoría:** Entrada · **Menú Añadir:** Entrada ▸ Deslizador

## Salidas

- **Valor** (número) — el valor actual del deslizador.

## Configuración

Haz doble clic en el número del deslizador para abrir su configuración y fijar:

- **Valor** — el valor actual (ajustado a la serie).
- **Mín** / **Máx** — los extremos del rango.
- **Paso** — el incremento entre valores permitidos.

> [!TIP]
> Recurre a un nodo **Número** en su lugar cuando quieras una constante fija que cambies rara vez, y a un nodo **Aleatorio** cuando quieras un valor elegido de una serie por ti. Ver [Input nodes](nodes-input).
