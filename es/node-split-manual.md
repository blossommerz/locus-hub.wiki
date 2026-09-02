<!-- breadcrumb -->
[Home](Home) › [Combinar](nodes-combine) › Separar (Manual)

‹ Anterior: [Split (Bake)](node-split) | Siguiente: [Intersection Points](node-intersection-points) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-split-manual.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-split-manual.png" width="60" alt="Icono del nodo Separar (Manual)">&nbsp;&nbsp;&nbsp;Separar (Manual) (nodo)</h1>

*Separar, pero solo cuando se activa su disparador — aparca el resultado entre pulsos, para fragmentaciones pesadas.*

<p align="center"><a href="../images/es/diagrams/node-split-manual.png"><img src="../images/es/diagrams/node-split-manual.png" width="334" alt="Diagrama del nodo Separar (Manual)"></a></p>

**Categoría:** [Combinar](nodes-combine) · **Menú Añadir:** Combinar ▸ Separar (Manual)

## Entradas

- **Ejecutar** (disparador) — un pulso que ejecuta la fragmentación una vez. Conecta un [Button](node-button) a esta entrada y púlsalo para recalcular.
- **Regiones** (región) — las regiones a fragmentar, exactamente igual que las toma [Split](node-split).

## Salidas

- **Región** (región) — las caras fragmentadas de la última ejecución, cada una su propio grupo.

## Por qué una versión manual

La geometría es idéntica a [Split](node-split) — produce cada cara disjunta. La diferencia está en *cuándo* se calcula. Una fragmentación completa sobre cientos de regiones superpuestas es pesada, y no quieres que se vuelva a resolver cada vez que una entrada sin relación se mueve un poco.

Separar (Manual) espera. Solo recalcula cuando su disparador **Ejecutar** pulsa, y mantiene (aparca) el resultado anterior el resto del tiempo. Construye el resto de tu grafo con libertad, y luego pulsa el [Button](node-button) cuando estés listo para pagar el coste de la fragmentación.

Para ver la imagen de lo que produce la fragmentación, consulta [Split](node-split).

## Relacionados

- [Split (Bake)](node-split) — la versión estándar, y el diagrama de efecto
- [Button](node-button) — la fuente de pulsos que impulsa Ejecutar
- [Regions & booleans](regions-booleans) — la visión general de los booleanos
