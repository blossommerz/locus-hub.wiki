<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Descomponer línea

‹ Anterior: [Descomponer segmento](node-explode-segment) | Siguiente: [Descomponer rayo](node-explode-ray) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1>Descomponer línea (nodo)</h1>
<!-- icon pending: ../images/icons/node-explode-line.png — Blossom to design + upload -->

*Los dos puntos que definen una línea infinita (Punto 1, Punto 2).*

<p align="center"><a href="../images/es/diagrams/node-explode-line-effect.png"><img src="../images/es/diagrams/node-explode-line-effect.png" width="460" alt="Una línea infinita con sus dos puntos definitorios extraídos como puntos acentuados, Punto 1 y Punto 2, con la línea pasando junto a ellos."></a></p>

<p align="center"><a href="../images/es/diagrams/node-explode-line.png"><img src="../images/es/diagrams/node-explode-line.png" width="334" alt="Diagrama del nodo Descomponer línea"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Descomponer línea


Una línea de construcción infinita se dibuja mucho más allá de sus dos puntos definitorios, pero los recuerda — Descomponer línea devuelve esos dos puntos **originales**, no los extremos extendidos a lo lejos. (Si una línea no tiene puntos definitorios guardados, recurre a los extremos dibujados.)

> [!NOTE]
> El conector de entrada es de tipo `cualquiera` (comodín gris), no específico de línea — ver [Descomponer segmento](node-explode-segment) para saber por qué toda la familia Descomponer funciona así.

## Entradas

- **Línea** (cualquiera) — la línea infinita a descomponer.

## Salidas

- **Punto 1** (punto) — el primer punto definitorio de la línea.
- **Punto 2** (punto) — el segundo punto definitorio de la línea.
