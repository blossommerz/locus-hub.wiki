<!-- breadcrumb -->
[Inicio](Home) › Referencia

‹ Anterior: [Realizar](realize) | Siguiente: [Consolidar](bake) ›

# Puente entre modelado y nodos

<!-- /breadcrumb -->

# Referencia — del modelo al grafo de nodos

*El nodo Referencia lleva un objeto del modelo al grafo de nodos como un puntero en vivo.*

**Referencia** es el otro nodo puente. Es un **puntero en vivo a un objeto del modelo**,
que alimenta la geometría de ese objeto hacia el grafo de nodos. Dibuja un motivo a mano, referéncialo, y
el grafo de nodos puede disponerlo en matriz, transformarlo y variarlo.

## Crear una Referencia

Referencia no tiene botón en el menú Añadir: creas una a partir de una selección:

1. Selecciona uno o más objetos en la ventana de Modelado (lienzo o panel de Capas).
2. Ejecuta **Referenciar en nodos** (menú Editar o paleta de comandos).

Aparece un nodo Referencia en el grafo de nodos para tu selección, etiquetado con el nombre
del objeto.

## Seleccionar un grupo referencia el conjunto entero

Referenciar un **grupo** te da un solo nodo Referencia que resuelve a la geometría
combinada del grupo — no un nodo por miembro. Un miembro seleccionado directamente sigue
referenciándose por su cuenta. Así que eliges el nivel de detalle según lo que selecciones.

## Es un enlace en vivo

Como una Referencia es un puntero, editar el objeto del modelo actualiza lo que fluye hacia el
grafo de nodos. Y el enlace se rastrea en ambos sentidos: **borrar el objeto del modelo también quita el
nodo Referencia** que apuntaba a él (un puntero colgante no resolvería a nada).
Borrar el nodo Referencia, en cambio, nunca borra el objeto — es solo un
puntero.

## La dirección complementaria

El homólogo de Referencia es **[Realizar](realize)**: Referencia apunta el grafo de nodos
hacia geometría real; Realizar hace real la geometría del grafo de nodos.
