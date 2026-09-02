<!-- breadcrumb -->
[Home](Home) › Escribir coordenadas

‹ Anterior: [Puntos](points) | Siguiente: [Líneas, rayos y segmentos](lines) ›

# Modelado — Dibujar

<!-- /breadcrumb -->

# Escribir coordenadas

*Suelta un punto en coordenadas exactas escribiéndolas en la paleta de comandos — en tus propias unidades, absolutas o relativas.*

A veces sabes exactamente dónde va un punto. En vez de hacer clic y luego corregirlo en el panel de Capas, escribe las coordenadas directamente en la **paleta de comandos** de modelado.

## Colocar un punto por coordenadas

Con la ventana de modelado enfocada, abre la paleta de comandos y escribe un par de números separados por una **coma o un espacio**:

```
40, 25
```

Locus ofrece un comando **Punto nuevo (40, 25)**; pulsa **Intro** y suelta un punto libre ahí y lo selecciona — un paso de deshacer.

## Tus unidades, no milímetros

Los números se leen en tu **unidad de visualización actual** (fijada en [Preferencias](preferences)) y se convierten por ti. Locus guarda toda la geometría en **milímetros** por dentro, pero nunca tienes que pensar en mm a menos que esa sea tu unidad de trabajo — escribe `1, 0.5` en pulgadas y obtienes un punto una pulgada a la derecha, media pulgada arriba. La vista previa muestra la unidad para que puedas confirmar.

## Relativo a un punto seleccionado

Selecciona primero un solo punto, luego encabeza la entrada con **`+`** o **`−`** y Locus lee el par como un **desfase** desde ese punto:

- Punto seleccionado en (0.5, 0.5), escribe `+0.1, 0.5` → un nuevo punto en (0.6, 1.0).

Con **ningún** punto individual seleccionado, un signo inicial es solo una coordenada negativa — `-5, 3` sigue creando un punto absoluto en (−5, 3).

> [!TIP]
> Como el atajo puede empezar con un signo o un punto decimal, la paleta **se abre con `.`, `+` y `−`** además de con letras y dígitos. Simplemente empieza a escribir la coordenada — no necesitas abrir la paleta primero.

## Mover un punto ya colocado

Para reposicionar un punto existente, expande su fila en el panel de Capas y edita sus campos **X / Y** — aceptan aritmética, no solo un número simple: `+`, `−`, `*` y `/`, con la precedencia normal (así que `10*2+5` se lee como 25). Las mismas expresiones funcionan en las entradas numéricas de nodos. Ver [Puntos](points).

> [!NOTE]
> **Los milímetros son la unidad interna.** Todo lo que escribes en un campo con unidad — aquí, los campos X/Y del panel de Capas, y las entradas numéricas de nodos — se convierte a milímetros para guardarse y de vuelta a tu unidad de visualización para leerse. Si un número alguna vez parece estar desviado por un factor de conversión de unidades, revisa tu unidad de trabajo en Preferencias.

## Relacionado

- [Puntos](points) · [Preferencias](preferences)
