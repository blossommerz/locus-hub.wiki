<!-- breadcrumb -->
[Inicio](Home) › [Entrada](nodes-input) › Color

‹ Anterior: [Interruptor](node-toggle) | Siguiente: [Aleatorio](node-random) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-color.png" width="60" alt="Icono del nodo Color">&nbsp;&nbsp;&nbsp;Color (nodo)</h1>

*Una fuente de color RGBA que genera el color como un vector.*

<p align="center"><a href="../images/es/diagrams/node-color.png"><img src="../images/es/diagrams/node-color.png" width="560" alt="Diagrama del nodo Color"></a></p>

El nodo **Color** guarda un color y lo entrega al grafo de nodos. Su función más habitual es tintar geometría: conéctalo a la entrada **Relleno** o **Trazo** de un nodo [Estilo](node-style), y la geometría que fluye a través de él — incluido lo que muestre una [Vista previa](nodes-display) más abajo en la ventana de Modelado — toma ese color.

## El selector de color

Haz doble clic en la muestra del nodo para abrir el selector de color completo. Cada control está vinculado al mismo color — mueve cualquiera y el resto se actualiza para coincidir.

<p align="center"><a href="../images/es/diagrams/color-picker.png"><img src="../images/es/diagrams/color-picker.png" width="380" alt="El selector del nodo Color: una rueda de matiz-saturación con un marcador, un deslizador vertical de luminosidad y una muestra de vista previa en vivo en la parte superior; luego filas H, S, L, R, G, B y A, cada una con un deslizador de degradado y un campo numérico; y un campo Hex con un botón Listo en la parte inferior."></a></p>

- **Rueda de matiz-saturación** — haz clic o arrastra el marcador para fijar el color. El **ángulo** alrededor de la rueda es el **matiz**; la **distancia desde el centro** es la **saturación** (centro = gris, borde = totalmente saturado).
- **Deslizador de luminosidad** (la barra vertical junto a la rueda) — oscuro abajo, claro arriba. La rueda se repinta para mostrar esa porción de luminosidad.
- **Muestra de vista previa** — el panel grande de la derecha muestra el color actual, incluida su transparencia.
- **H · S · L** — **Matiz** (0–360°), **Saturación** (0–100%), **Luminosidad** (0–100%). Cada uno tiene un deslizador y un campo numérico en el que puedes escribir.
- **R · G · B** — los canales **Rojo**, **Verde** y **Azul** (0–255) — el mismo color expresado como primarios de pantalla.
- **A** — **Alfa**, la opacidad de 0 (totalmente transparente) a 100% (totalmente opaco).
- **Hex** — el código hexadecimal de seis dígitos. Léelo, o escribe uno para saltar directamente a un color.
- **Listo** — cierra el selector; el nodo conserva el color en el que lo dejaste.

**Categoría:** Entrada · **Menú Añadir:** Entrada ▸ Color

## Salidas

- **Color** — el color elegido, transportado como un vector (RGBA) que otros nodos pueden leer.

> [!TIP]
> Un nodo Color solo *guarda* un color — el nodo [Estilo](node-style) es lo que lo aplica a la geometría. Añade un Estilo antes de Realizar y el color se consolida en el modelo.
