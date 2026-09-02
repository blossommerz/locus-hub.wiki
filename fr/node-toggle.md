<!-- breadcrumb -->
[Accueil](Home) › [Entrée](nodes-input) › Interrupteur

‹ Précédent : [Texte](node-text) | Suivant : [Couleur](node-color) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-toggle.png" width="60" alt="Icône du nœud Interrupteur">&nbsp;&nbsp;&nbsp;Interrupteur (nœud)</h1>

*Une source vrai/faux pour les entrées booléennes du graphe de nœuds.*

<p align="center"><a href="../images/fr/diagrams/node-toggle.png"><img src="../images/fr/diagrams/node-toggle.png" width="282" alt="Diagramme du nœud Interrupteur"></a></p>

L'**Interrupteur** sort une seule valeur activé/désactivé. Le connecter à n'importe quelle entrée booléenne — par exemple une entrée **Conserver l'original** sur un nœud de transformation — pour activer ou désactiver ce comportement sans reconstruire le graphe de nœuds.

**Catégorie :** Entrée · **Menu Ajouter :** Entrée ▸ Interrupteur

## Sorties

- **Valeur** (boolean) — `true` ou `false`, selon l'état de l'interrupteur.

> [!NOTE]
> Interrupteur alimente spécifiquement les entrées booléennes. Pour un nombre qui bascule entre des valeurs discrètes, utiliser plutôt un [Curseur](node-slider) ou un [Nombre](node-number).
