<!-- breadcrumb -->
[Home](Home) › [Affichage](nodes-display) › Inspecter

‹ Précédent : [Réaliser](node-realize) | Suivant : [Travailler avec les clusters](clusters) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-data-box.png" width="60" alt="Icône du nœud Inspecter">&nbsp;&nbsp;&nbsp;Inspecter (nœud)</h1>

*Affiche une lecture texte de toute donnée qui entre — chaque type de donnée reçoit une description propre, spécifique à son type, et cliquer sur une ligne surligne cet élément dans la fenêtre de modélisation.*

<p align="center"><a href="../images/fr/diagrams/node-data-box.png"><img src="../images/fr/diagrams/node-data-box.png" width="334" alt="Diagramme du nœud Inspecter"></a></p>

**Catégorie :** [Affichage](nodes-display) · **Menu Ajouter :** Affichage ▸ Inspecter


## Entrées

- **Données** (any) — la valeur à afficher sous forme de texte.

## Ce qu'il affiche

Inspecter adapte sa lecture au type de valeur qui arrive, valeur unique ou liste :

- **Nombre** — la valeur, formatée simplement.
- **Booléen** — `true` ou `false`.
- **Chaîne** — le texte entre guillemets, ou `(chaîne vide)`.
- **Point** — les coordonnées `(x, y)` de chaque point, une par ligne. Une valeur à points multiples reçoit aussi une ligne de résumé de boîte englobante.
- **Courbe** — chaque contour comme `closed`/`open` (fermé/ouvert) · nombre de segments · longueur, et chaque demi-droite comme son point de départ. Une ligne de construction infinie se lit `infinite line` (ligne infinie) et est exclue de la longueur totale du résumé. Le résumé totalise le nombre de contours, le nombre de segments et la longueur totale.
- **Région** — chaque contour comme `fill`/`hole` (remplissage/trou) · aire · nombre de courbes. Le résumé totalise les groupes, l'aire nette, l'aire brute et le nombre de trous.
- **Couleur** — hex plus `rgb(...)`, avec un pourcentage **α** ajouté chaque fois que la couleur n'est pas entièrement opaque.
- **Image** — dimensions en pixels et pourcentage d'opacité ; le résumé donne ses limites en espace monde.
- **Cote** — le type et la valeur mesurée de chaque cote (une longueur, un angle en degrés, ou un rayon/diamètre). Une valeur à cotes multiples reçoit un décompte dans son résumé.
- **Champ** (ce que produit [Échantillonner l'image](node-image-sample)) — sa résolution d'échantillonnage ; le résumé donne ses limites en espace monde quand un aperçu est disponible.
- **Vide** (rien de connecté, ou un résultat vide) — un tiret.

## Listes

Connectez une liste et Inspecter numérote chaque élément sur sa propre ligne. Quand tous les éléments partagent un même type, un bloc de résumé en dessous les totalise — les nombres reçoivent min/max/somme/moyenne, les booléens reçoivent une répartition vrai/faux, les autres types reçoivent un décompte. Une liste qui mélange les types est marquée `mixed` (mixte), et chaque ligne est étiquetée avec le type de son propre élément.

## Cliquer pour surligner

Cliquez sur une ligne dans le corps du nœud Inspecter pour surligner cet élément précis de géométrie dans la fenêtre de modélisation — un point d'une liste, un seul contour d'une courbe à contours multiples, une région, une cote parmi plusieurs, ou tout un élément de liste. Cela ne fait apparaître en fantôme que les données porteuses de géométrie (points, courbes, régions, cotes, images) ; une ligne scalaire, de couleur ou de champ n'a rien à surligner.

## Sorties

_Voir la description ci-dessus._
