<!-- breadcrumb -->
[Home](Home) › [Datos](nodes-data) › Desplazar

‹ Anterior: [Reverse](node-reverse) | Siguiente: [Sort](node-sort) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-shift.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-shift.png" width="60" alt="Icono del nodo Desplazar">&nbsp;&nbsp;&nbsp;Desplazar (nodo)</h1>

*Rota el orden de una lista una cantidad, con envolvente.*

<p align="center"><a href="../images/es/diagrams/node-shift.png"><img src="../images/es/diagrams/node-shift.png" width="334" alt="Diagrama del nodo Desplazar"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Desplazar

## Entradas

- **Geometría** (cualquiera) — la lista a rotar.
- **Cantidad** (número, editable — por defecto 1) — cuántas posiciones rotar. **Positivo mueve los elementos del frente al final**; da la vuelta, así que nada se pierde.

## Salidas

- **Geometría** (cualquiera) — los mismos elementos en orden rotado.

## Para qué sirve Desplazar

Recicla una lista sin descartar nada: con **Cantidad 1**, el elemento 0 pasa al final, el elemento 1 se convierte en el primero, y así sucesivamente, dando la vuelta. Úsalo para **cambiar la fase** de un patrón guiado por índice, o para alinear dos listas que un nodo [Place](node-place) o de variante lee índice a índice — desplaza una hasta que el emparejamiento encaje.

## Relacionados

- [Reverse](node-reverse) — invierte el orden en vez de rotarlo
- [Sort](node-sort) — reordena por una clave medida
- [Lists & collections](lists-collections) — cómo viaja una lista por un solo cable
