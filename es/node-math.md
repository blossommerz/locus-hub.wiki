<!-- breadcrumb -->
[Inicio](Home) › [Datos](nodes-data) › Matemática

‹ Anterior: [Conservar por patrón](node-keep-by-pattern) | Siguiente: [Separar XY](node-separate-xy) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-math.png" width="60" alt="Icono del nodo Matemática">&nbsp;&nbsp;&nbsp;Matemática (nodo)</h1>

*Combina dos números (Sumar / Restar / Multiplicar / Dividir / Módulo / Potencia) desde un desplegable en línea; protege contra división por cero y resultados no finitos. Compatible con listas.*

<p align="center"><a href="../images/es/diagrams/node-math.png"><img src="../images/es/diagrams/node-math.png" width="334" alt="Diagrama del nodo Matemática"></a></p>

**Categoría:** [Datos](nodes-data) · **Menú Añadir:** Datos ▸ Matemática


## Entradas

- **A** (número) — el primer operando.
- **B** (número) — el segundo operando.

## Salidas

- **Resultado** (número) — A y B combinados según la operación elegida.

> [!NOTE]
> **Módulo** devuelve el resto de A ÷ B y siempre **envuelve en positivo** (a diferencia de un `%` crudo), así que es seguro para envolver un índice o un desfase negativo de vuelta al rango — un valor justo por debajo de 0 sale justo por debajo de B, no negativo.
>
> **Potencia** eleva A a B (`A^B`) — así que `A ^ 0.5` es una raíz cuadrada, el truco que usa la receta [Filotaxis](phyllotaxis) para hacer crecer su radio de manera uniforme.

## Compatible con listas

A y B no tienen que ser números sueltos. Conecta una **lista** en cualquiera de los dos y Matemática mapea la operación sobre ella: una lista contra un escalar hace **broadcast** (el escalar se aplica a cada elemento), y dos listas se **emparejan índice a índice** (con la más corta). Así es como una [Serie](node-series) de índices se convierte en toda una lista de ángulos o radios en un solo nodo. Consulta [Listas y colecciones](lists-collections).
