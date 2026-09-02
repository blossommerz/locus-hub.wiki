<!-- breadcrumb -->
[Accueil](Home) › [Affichage](nodes-display) › Aperçu

‹ Précédent : [Style](node-style) | Suivant : [Réaliser](node-realize) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-preview.png" width="60" alt="Icône du nœud Aperçu">&nbsp;&nbsp;&nbsp;Aperçu (nœud)</h1>

*Montre un fantôme en direct de l'entrée dans la fenêtre de Modélisation sans le réaliser (transparent).*

<p align="center"><a href="../images/fr/diagrams/node-preview.png"><img src="../images/fr/diagrams/node-preview.png" width="334" alt="Diagramme du nœud Aperçu"></a></p>

**Catégorie :** [Affichage](nodes-display) · **Menu Ajouter :** Affichage ▸ Aperçu


## Entrées

- **Géométrie** (any) — la forme à afficher en fantôme.
- **Visible** (on/off) — active le fantôme ; désactivé ne dessine rien (l'entrée continue tout de même de passer).
- **Nombres** (on/off) — affiche les badges numérotés par élément.

Pour teinter le fantôme, styler la géométrie *avant* qu'elle n'atteigne Aperçu avec un nœud [Style](node-style) — Aperçu ne porte plus lui-même d'entrées Remplissage / Contour.

## Sorties

- **Géométrie** (any) — l'entrée transmise telle quelle.
