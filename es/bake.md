<!-- breadcrumb -->
[Home](Home) › Consolidar

‹ Anterior: [Referenciar](reference) | Siguiente: [Convertir a nodos](convert-to-nodes) ›

# Uniendo Modelado y Nodos

<!-- /breadcrumb -->

# Consolidar — liberar la geometría

*Convierte un objeto hecho por nodos en geometría de construcción libre y editable.*

<p align="center"><a href="../images/es/diagrams/bake-vs-detach.png"><img src="../images/es/diagrams/bake-vs-detach.png" width="100%" alt="Dos operaciones de 'cortar y liberar' comparadas. Arriba: desde una ficha de grafo de nodos, un lazo conecta con un objeto; unas tijeras etiquetadas Consolidar lo cortan (el lazo se vuelve discontinuo tras el corte), liberando el objeto como construcción libre (consolidada) — cortada del grafo de nodos. Abajo: desde una ficha de Construcción, el mismo lazo se corta con unas tijeras etiquetadas Separar, liberando el objeto — cortado de la construcción."></a></p>

**Consolidar** toma un objeto que creó el grafo de nodos (mediante [Realizar](realize)) y lo
convierte en **geometría de construcción libre y editable** — separada del grafo de nodos que lo
creó. Es la respuesta a "me gusta esta salida del nodo; ahora déjame editarla a mano".

## Cómo funciona

Selecciona un objeto realizado (gestionado) en el modelo y ejecuta **Consolidar** (menú Editar, paleta,
o la barra de herramientas del modelo, junto a Separar). Lo que selecciones controla cuánto se consolida: selecciona
el **grupo entero** de un nodo para consolidar el nodo completo, o selecciona **objetos individuales** para consolidar
solo esos — una *consolidación selectiva* que deja el resto del nodo en vivo. Locus:

- **clona** la geometría del nodo en nuevos objetos libres,
- guarda los puntos que la definen en un subgrupo anidado **"Andamiaje"** para que nada quede
  suelto (arrastrar el grupo exterior mueve todo el conjunto),
- lo envuelve en un grupo llamado **"&lt;salida&gt; (consolidado)"**, y
- **oculta** la salida original del nodo (reaparece si cambias las entradas del grafo de nodos).

La consolidación se puede deshacer por completo.

## Consolidar frente a Separar

Son dos operaciones distintas de "cortar y liberar", y la distinción importa:

- **[Separar](duplicate-detach)** desliga un objeto de su linaje de
  **construcción**. Es solo de construcción — deliberadamente omite los
  objetos propiedad de un nodo (gestionados).
- **Consolidar** desliga un objeto **hecho por un nodo** del **grafo de nodos**.

La regla general: **Separar corta desde la construcción; Consolidar corta desde el grafo de nodos.**
