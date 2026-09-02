<!-- breadcrumb -->
[Inicio](Home) › Realizar

‹ Anterior: [Salida](node-cluster-output) | Siguiente: [Referencia](reference) ›

# Puente entre modelado y nodos

<!-- /breadcrumb -->

# Realizar — del grafo de nodos al modelo

*El nodo Realizar hace real la geometría del grafo de nodos en la ventana de Modelado.*

<p align="center"><a href="../images/es/diagrams/realize-reference-bridge.png"><img src="../images/es/diagrams/realize-reference-bridge.png" width="100%" alt="Flujo de datos a través de la división Modelado | Nodos: un objeto dibujado en la ventana de Modelado se trae al grafo de nodos mediante un nodo Referencia (un puntero en vivo, modelo → grafo de nodos), fluye a través de operaciones de nodos, y llega a un nodo Realizar cuya salida se envía de vuelta al modelo como geometría realizada que gestiona el grafo de nodos (grafo de nodos → modelo). Referencia y Realizar son los dos puentes en direcciones opuestas entre las ventanas."></a></p>

**Realizar** es uno de los dos nodos puente. Toma cualquier geometría que produzca una rama del
grafo de nodos y la **materializa como objetos reales** en la ventana de Modelado — una salida
en vivo que puedes ver, dar estilo y exportar.

## Cómo funciona

Conecta la geometría que quieres a un nodo **Realizar**. Su resultado aparece en el modelo como
objetos gestionados — "gestionados" significa que el grafo de nodos los posee: se actualizan cuando el grafo de nodos
se actualiza, y quitar el nodo Realizar quita los objetos que creó.

Dale un nombre al nodo (doble clic en su encabezado); los objetos que crea toman ese nombre
en el panel de Capas, así que un Realizar bien nombrado mantiene ordenado el lado del modelo.

## Realizar es el punto final habitual

La mayoría de los grafos de nodos terminan en un nodo Realizar — así es como una red paramétrica se convierte en algo
que de verdad puedes exportar y usar. Puedes tener varios, cada uno realizando una parte distinta de un
diseño.

## Cuando quieres editar el resultado a mano

Un objeto realizado está gobernado por el grafo de nodos, así que no puedes editarlo libremente en el modelo. Para
soltarlo como geometría libre y editable, usa **[Consolidar](bake)**.

## La dirección complementaria

El homólogo de Realizar es **[Referencia](reference)** — donde Realizar hace
real el grafo de nodos, Referencia apunta el grafo de nodos *hacia* algo que ya es real.
