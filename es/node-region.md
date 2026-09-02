<!-- breadcrumb -->
[Inicio](Home) › [Combinar](nodes-combine) › Región

‹ Anterior: [Combinar](nodes-combine) | Siguiente: [Unión](node-union) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-region.png, ../images/es/diagrams/node-region.png -->
<h1><img src="../images/icons/node-region.png" width="60" alt="Icono del nodo Región">&nbsp;&nbsp;&nbsp;Región (nodo)</h1>

*Cierra un conjunto de curvas en una región rellena — el gemelo de nodo de la herramienta Región del modelo.*

<p align="center"><a href="../images/es/diagrams/node-region-effect.png"><img src="../images/es/diagrams/node-region-effect.png" width="500" alt="El nodo Región cierra un conjunto de curvas que se encuentran extremo con extremo en una región rellena, arcos incluidos (los arcos siguen siendo arcos). Las curvas que no cierran — mostradas como un tejado abierto con un hueco en un extremo — se descartan: no cerrado significa no región."></a></p>

<p align="center"><a href="../images/es/diagrams/node-region.png"><img src="../images/es/diagrams/node-region.png" width="334" alt="Diagrama del nodo Región"></a></p>

**Categoría:** [Combinar](nodes-combine) · **Menú Añadir:** Combinar ▸ Región

Región toma **curvas** sueltas que construiste en el grafo de nodos — segmentos y arcos — y cierra las que se encuentran extremo con extremo en una **región** rellena, para que puedan alimentar los nodos booleanos. Las curvas deben unirse extremo con extremo; los tramos abiertos que no cierran se descartan, y **los arcos siguen siendo arcos** (sin muestreo). Es la forma de nodo de la herramienta [Región](regions-booleans) del modelo.

## Entradas

- **Geometría** (cualquiera) — las curvas a cerrar.

## Salidas

- **Región** (región) — la(s) región(es) rellena(s).

## Relacionado

- **En la vista de modelado:** [Región](combine-region) — construye la misma región directamente en el lienzo.
- [Unión](node-union) · [Intersecar](node-intersect) · [Diferencia](node-difference) — conecta esto a los booleanos.
- [Regiones y booleanos](regions-booleans) · [Nodos de combinar](nodes-combine)
