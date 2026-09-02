<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Descomponer rayo

‹ Anterior: [Descomponer línea](node-explode-line) | Siguiente: [Descomponer arco](node-explode-arc) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1>Descomponer rayo (nodo)</h1>
<!-- icon pending: ../images/icons/node-explode-ray.png — Blossom to design + upload -->

*El origen de un rayo y un punto a lo largo de él (Origen, A través de).*

<p align="center"><a href="../images/es/diagrams/node-explode-ray-effect.png"><img src="../images/es/diagrams/node-explode-ray-effect.png" width="460" alt="Un rayo con sus puntos Origen y A través de extraídos como puntos acentuados."></a></p>

<p align="center"><a href="../images/es/diagrams/node-explode-ray.png"><img src="../images/es/diagrams/node-explode-ray.png" width="334" alt="Diagrama del nodo Descomponer rayo"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Descomponer rayo


Un rayo recuerda el segundo punto real por el que se dibujó, así que Descomponer rayo devuelve ese punto real — no un paso sintético de una unidad a lo largo de la dirección del rayo.

> [!NOTE]
> El conector de entrada es de tipo `cualquiera` (comodín gris), no específico de rayo — ver [Descomponer segmento](node-explode-segment) para saber por qué toda la familia Descomponer funciona así.

## Entradas

- **Rayo** (cualquiera) — el rayo a descomponer.

## Salidas

- **Origen** (punto) — el punto de inicio del rayo.
- **A través de** (punto) — un punto a lo largo de la dirección del rayo.
