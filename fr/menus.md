<!-- breadcrumb -->
[Accueil](Home) › Référence des menus

‹ Précédent : [Raccourcis clavier](shortcuts) | Suivant : [Référence des types de données](data-types) ›

# Référence

<!-- /breadcrumb -->

# Référence des menus

*Un guide de la barre de menus native, qui change selon que la fenêtre de Modélisation ou des Nœuds a le focus.*

Locus utilise une **barre de menus native** standard — en haut de l'écran sur macOS, ou en haut de la fenêtre sur Windows — et elle est **contextuelle** : les menus suivent la fenêtre qui a le focus. Cliquez dans la fenêtre de Modélisation et vous obtenez les menus de modélisation ; cliquez dans la fenêtre des Nœuds et la barre bascule vers les menus de nœuds.

## Menus de modélisation

Quand la fenêtre de Modélisation a le focus, la barre de menus affiche :

**App · Fichier · Édition · Affichage · Dessiner · Construire · Combiner · Transformer · Sélectionner · Fenêtre**

Quelques points à connaître :

- **Fichier ne vit que du côté Modélisation.** Enregistrer, ouvrir et exporter se font tous depuis ici — la fenêtre des Nœuds n'a pas de menu Fichier.
- **Le menu App** (le menu « Locus Studio ») contient **Réglages…** et, juste en dessous, **Thèmes…** — le sélecteur de couleur d'accent. Voir [Préférences](preferences) et [Thèmes](themes).
- **Ouvrir récent** sous Fichier vous permet de revenir directement aux designs sur lesquels vous avez travaillé récemment.
- **Dessiner, Construire et Combiner** contiennent les outils de dessin et de géométrie (points, lignes, cercles, arcs, rectangles ; perpendiculaires, milieux, intersections ; régions, remplissages et booléens). Dessiner contient aussi les outils de construction [compas et règle](compass-straightedge).
- **Sélectionner** rassemble les commandes de sélection — Tout sélectionner, Désélectionner, Sélection inverse, et le sous-menu « Même » pour choisir tout ce qui partage un type, une couleur, une source ou un rayon.

## Menus des Nœuds

Quand la fenêtre des Nœuds a le focus, la barre est plus courte. Elle commence par le menu **Affichage**, suivi de huit menus **Ajouter** qui regroupent les nœuds disponibles par catégorie — la palette de blocs de construction que vous déposez dans le graphe de nœuds. Chaque menu Ajouter rassemble une famille de nœuds apparentés, pour que vous puissiez parcourir par ce que fait un nœud plutôt que de chercher dans une longue liste.

Comme il n'y a pas de menu Fichier de ce côté, l'enregistrement et l'export restent l'affaire de la fenêtre de Modélisation même pendant que vous construisez un graphe de nœuds — cliquez simplement de retour dans Modélisation quand vous en avez besoin.

## Annuler et rétablir

Le **menu Édition** des deux fenêtres affiche Annuler et Rétablir, et chaque élément nomme l'étape exacte qu'il va affecter — par exemple **Annuler Grouper**, **Annuler Déplacer**, ou **Rétablir Ajouter un nœud**. Le nom se met à jour au fil du travail, si bien que vous savez toujours ce qui va être annulé avant de valider.

Comme les deux fenêtres gardent des historiques séparés, le menu Édition reflète celle qui a le focus. Annulez quelque chose sur le canevas et cela annule le travail du canevas ; annulez dans le graphe de nœuds et cela annule le travail du graphe de nœuds — les deux ne se croisent jamais.

Un élément de menu grisé signifie qu'il n'y a plus rien à annuler ou à rétablir de ce côté-là — une commande indisponible est un signal, pas un bug.

> [!NOTE]
> Comme la barre de menus suit la fenêtre qui a le focus, le même raccourci clavier peut faire des choses différentes selon l'endroit où vous travaillez. En cas de doute, jetez un œil à la barre de menus pour confirmer quelle fenêtre est active.

> [!TIP]
> Les raccourcis clavier affichés à côté de chaque commande de menu sont ceux, actuels et faisant foi, de votre version — un moyen pratique d'apprendre ou de vérifier un raccourci.

## Menu Aide

Chaque fenêtre porte un menu **Aide**, toujours le plus à droite. **Aide ▸ Ouvrir** (ou **F1**, ou **⌘?** — ⌘⇧/ — la touche d'aide standard de macOS) ouvre le **visualiseur de documentation hors ligne** intégré — une copie consultable de ce wiki, directement dans l'application, pour que vous puissiez chercher quelque chose sans navigateur ni connexion. Les liens qui pointent hors de la documentation s'ouvrent dans votre navigateur système ou votre client de messagerie. Vous pouvez aussi **faire un clic droit sur n'importe quel bouton d'outil** pour accéder directement à la page d'aide de cet outil.

## Référence par menu

Chaque menu de Modélisation a sa propre page listant chaque commande avec son icône et un lien vers le guide qui la couvre :

[Fichier](menu-file) · [Édition](menu-edit) · [Affichage](menu-view) · [Dessiner](menu-draw) · [Construire](menu-construct) · [Combiner](menu-combine) · [Transformer](menu-transform) · [Sélectionner](menu-select) · [Fenêtre](menu-window)
