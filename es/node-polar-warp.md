<!-- breadcrumb -->
[Inicio](Home) › [Transformar](nodes-transform) › Deformación polar

‹ Anterior: [RotateMirrorVariant](node-rotatemirrorvariant) | Siguiente: [Imagen y campos](nodes-image-fields) ›

# Biblioteca de nodos

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-polar-warp.png" width="60" alt="Icono del nodo Deformación polar">&nbsp;&nbsp;&nbsp;Deformación polar (nodo)</h1>

*Envuelve el dominio del cuadro delimitador de una geometría sobre un anillo (radio interior/exterior); su X se vuelve ángulo (las aristas se encuentran en +Y), su Y se vuelve radio.*

<p align="center"><a href="../images/es/diagrams/node-polar-warp-effect.png"><img src="../images/es/diagrams/node-polar-warp-effect.png" width="500" alt="Efecto de Deformación polar: una cuadrícula plana de formas en L doblada en un anillo alrededor de un Centro, entre el Radio interior y el Radio exterior, las L abriéndose en abanico y curvándose al deformarse."></a></p>

<p align="center"><a href="../images/es/diagrams/node-polar-warp.png"><img src="../images/es/diagrams/node-polar-warp.png" width="334" alt="Diagrama del nodo Deformación polar"></a></p>

Los extremos se mueven, las líneas se mantienen rectas. Potencia suaviza el espaciado radial; conecta un Mapeador de curva a Radial para modelarlo a mano

**Categoría:** [Transformar](nodes-transform) · **Menú Añadir:** Transformar ▸ Deformación polar


## Entradas

- **Geometría** (cualquiera) — la forma cuyo cuadro delimitador es el dominio plano a deformar.
- **Centro** (punto) — el centro alrededor del que se construye el anillo.
- **Radio interior** (número) — el radio en la arista inferior del dominio, en **mm**.
- **Radio exterior** (número) — el radio en la arista superior del dominio, en **mm**.
- **Potencia** (número) — suaviza el espaciado radial de las filas.
- **Ángulo de inicio°** (número) — el ángulo donde se fija la costura.
- **Vueltas** (número) — el rango angular de una copia, en revoluciones.
- **Repetir** (número) — cuántas copias envolver alrededor del anillo.
- **Sentido horario** (activado/desactivado) — barre en sentido horario cuando está activado.
- **Soldar costuras** (activado/desactivado) — disuelve las aristas compartidas entre copias.
- **Tolerancia de soldadura** (número) — la tolerancia de distancia para soldar costuras.
- **Radial** (cualquiera) — un campo de Mapeador de curva que da forma al espaciado radial.

## Salidas

- **Geometría** (cualquiera) — la geometría deformada sobre el anillo.

## Relacionado

- [Mapeador de curva](node-graph-mapper) — la curva que lee la entrada **Radial** para dar forma a la deformación.
- [Nodos compatibles con campos](field-nodes) — qué entradas pueden leer un campo
