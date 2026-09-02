<!-- breadcrumb -->
[Accueil](Home) › Référence

‹ Précédent : [Réaliser](realize) | Suivant : [Cuire](bake) ›

# Relier Modélisation et Nœuds

<!-- /breadcrumb -->

# Référence — du modèle vers le graphe de nœuds

*Le nœud Référence alimente le graphe de nœuds avec un objet du modèle comme pointeur en direct.*

**Référence** est l'autre nœud-pont. C'est un **pointeur en direct vers un objet du modèle**,
qui alimente le graphe de nœuds avec la géométrie de cet objet. Dessiner un motif à la main, le référencer, et
le graphe de nœuds peut le répartir en réseau, le transformer et le varier.

## Créer une Référence

Référence n'a pas de bouton dans le menu Ajouter : on en crée une à partir d'une sélection.

1. Sélectionner un ou plusieurs objets dans la fenêtre de Modélisation (canevas ou panneau Calques).
2. Lancer **Référencer dans les nœuds** (menu Édition ou palette de commandes).

Un nœud Référence apparaît dans le graphe de nœuds pour votre sélection, étiqueté avec le nom de
l'objet.

## Sélectionner un groupe référence le tout

Référencer un **groupe** donne un seul nœud Référence qui se résout à la géométrie combinée
du groupe — pas un nœud par membre. Un membre sélectionné directement se référence quand même de
lui-même. On choisit donc la granularité par ce qu'on sélectionne.

## C'est un lien en direct

Comme une Référence est un pointeur, éditer l'objet du modèle met à jour ce qui alimente le
graphe de nœuds. Et le lien est suivi dans les deux sens : **supprimer l'objet du modèle retire aussi le
nœud Référence** qui pointait vers lui (un pointeur pendant se résoudrait à rien).
Supprimer le nœud Référence, en revanche, ne supprime jamais l'objet — ce n'est qu'un
pointeur.

## La direction inverse

Le pendant de Référence est **[Réaliser](realize)** : Référence pointe le graphe de nœuds
vers une géométrie réelle ; Réaliser rend réelle la géométrie du graphe de nœuds.
