<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Quitar duplicados

‹ Anterior: [Ordenar](node-sort) | Siguiente: [Soldar vértices](node-weld-vertices) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-dedupe.png" width="60" alt="Icono del nodo Quitar duplicados">&nbsp;&nbsp;&nbsp;Quitar duplicados (nodo)</h1>

*Elimina formas duplicadas funcionalmente idénticas (misma forma, mismo lugar, dentro de una tolerancia), conservando la primera; p. ej.*

<p align="center"><a href="../images/es/diagrams/node-dedupe-effect.png"><img src="../images/es/diagrams/node-dedupe-effect.png" width="440" alt="Una forma en L con un duplicado fantasma encima siendo eliminado, más una forma distinta conservada — las copias idénticas se descartan, se conserva la primera."></a></p>

<p align="center"><a href="../images/es/diagrams/node-dedupe.png"><img src="../images/es/diagrams/node-dedupe.png" width="334" alt="Diagrama del nodo Quitar duplicados"></a></p>

las copias coincidentes que un Rotar deja en la simetría de un patrón

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Quitar duplicados


## Entradas

- **Geometría** (cualquiera) — el flujo del que descartar formas duplicadas.
- **Tolerancia** (número) — qué tan cerca deben estar dos formas para contar como idénticas.

## Salidas

- **Geometría** (cualquiera) — la geometría con los duplicados eliminados.
