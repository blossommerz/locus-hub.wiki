<!-- breadcrumb -->
[Home](Home) › [Transformar](nodes-transform) › Matriz: dirigida

‹ Anterior: [Matriz](node-array) | Siguiente: [Colocar](node-place) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-array-directed.png" width="60" alt="Icono del nodo Matriz: dirigida">&nbsp;&nbsp;&nbsp;Matriz: dirigida (nodo)</h1>

*Matriz reticular a lo largo de dos vectores base; Vector 1/2 como segmento (a→b) o punta de punto + punto Base (punta − base); para retículas cizalladas / oblicuas / hexagonales; Vertical (0/1/2) evita que se incline.*

<p align="center"><a href="../images/es/diagrams/node-array-directed-effect.png"><img src="../images/es/diagrams/node-array-directed-effect.png" width="540" alt="Efecto de Matriz: dirigida: una forma en L teselada a lo largo de dos vectores de dirección (Vector 1 y Vector 2) en una cuadrícula cizallada."></a></p>

<p align="center"><a href="../images/es/diagrams/node-array-directed.png"><img src="../images/es/diagrams/node-array-directed.png" width="334" alt="Diagrama del nodo Matriz: dirigida"></a></p>

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ Matriz: dirigida


## Entradas

- **Geometría** (cualquiera) — la forma a teselar por la retícula.
- **Cantidad X** (número) — número de pasos a lo largo del Vector 1.
- **Cantidad Y** (número) — número de pasos a lo largo del Vector 2.
- **Enderezar** (desplegable) — mantiene el bloque rectangular a pesar de los vectores cizallados: **0** desactivado, **1** endereza el Vector 1 a través de las columnas, **2** endereza el Vector 2 a través de las filas. Se muestra como desplegable cuando no está conectado.
- **Vector 1** (cualquiera) — el primer paso base; un segmento (a→b), o una punta de punto emparejada con Base.
- **Vector 2** (cualquiera) — el segundo paso base; un segmento (a→b), o una punta de punto emparejada con Base.
- **Base** (punto) — el punto desde el que se mide un Vector dado como punta (punta − base).
- **Centrar** (activado/desactivado) — desactivado (por defecto) hace crecer la retícula en una dirección desde Base; activado la centra en Base.
- **Soldar** (activado/desactivado) — fusiona las copias que se tocan en regiones combinadas.
- **Tolerancia de soldadura** (número) — la tolerancia de distancia para soldar.

## Salidas

- **Geometría** (cualquiera) — la retícula de copias como una lista, cada celda su propio grupo.

## Vector 1 y Vector 2 — un segmento, o un punto + Base

Cada vector base es de tipo *cualquiera* y se puede dar de dos formas nativas de geometría:

- **Un segmento** — su desplazamiento a→b es el vector (dirección y longitud incorporadas).
- **Un punto, emparejado con el punto Base del nodo** — el vector es *punta − base*. Un punto por sí solo es una *ubicación*, no un vector, así que sin un punto Base no produce nada (no hay una suposición desde el origen).
