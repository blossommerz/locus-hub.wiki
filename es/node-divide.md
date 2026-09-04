<!-- breadcrumb -->
[Inicio](Home) › [Construir](nodes-construct) › Dividir

‹ Anterior: [Punto medio](node-midpoint) | Siguiente: [Punto en curva](node-point-on-curve) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-divide.png" width="60" alt="Icono del nodo Dividir">&nbsp;&nbsp;&nbsp;Dividir (nodo)</h1>

*Los n−1 puntos que dividen cada tramo A→B en n partes iguales (Partes es editable; empareja listas índice a índice). También funciona con un arco o círculo conectado a Segmento.*

<p align="center"><a href="../images/es/diagrams/node-divide-effect.png"><img src="../images/es/diagrams/node-divide-effect.png" width="100%" alt="Efecto de Dividir: un segmento del Punto A al Punto B dividido en cinco partes iguales por cuatro puntos espaciados uniformemente."></a></p>

<p align="center"><a href="../images/es/diagrams/node-divide.png"><img src="../images/es/diagrams/node-divide.png" width="334" alt="Diagrama del nodo Dividir"></a></p>

**Categoría:** [Construir](nodes-construct) · **Menú Añadir:** Construir ▸ Dividir


## Entradas

- **Segmento** (curva) — un segmento, arco o círculo cuyo tramo se divide; conecta este *o* los dos puntos de abajo. Un segmento/arco/círculo conectado tiene prioridad sobre Punto A / Punto B, y cada segmento recto, arco y círculo conectado se divide. Un arco abierto suelta sus n−1 puntos interiores, igual que un tramo recto; un círculo completo no tiene extremos, así que obtiene los n puntos completos, espaciados uniformemente desde su ángulo de inicio en sentido antihorario.
- **Punto A** (punto) / **Punto B** (punto) — los extremos del tramo, usados cuando no hay ningún segmento conectado. Las listas de puntos se emparejan índice a índice; un punto solitario en un lado se comparte con todos los puntos del otro.
- **Partes** (cualquiera) — en cuántas partes iguales dividir cada tramo (editable, por defecto 4 → 3 puntos interiores). Toma un número o un campo de valores.

## Salidas

- **Puntos** (punto) — una **lista** de puntos, no uno solo: los n−1 puntos de división interiores de cada tramo, aplanados en una sola lista (todos los tramos en orden). Divide un segmento en 5 partes y obtienes una lista de 4 puntos. Para extraer un punto específico — la primera división, o la del medio — conecta esto a un nodo [Elemento en índice](node-item-at-index) y fija su **Índice** (base 0: 0 es el punto más cercano a A, contando hacia B). Todo lo que esté aguas abajo y acepte una lista de puntos (Colocar, Polígono a través de [Recopilar](node-collect), etc.) puede tomar toda la lista a la vez.

## Relacionados

- **En la vista de modelado:** [Dividir](construct-divide) — construye los mismos puntos de división directamente en el lienzo.
