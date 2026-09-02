<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Calcul

‹ Précédent : [Garder par motif](node-keep-by-pattern) | Suivant : [Séparer XY](node-separate-xy) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-math.png" width="60" alt="Icône du nœud Calcul">&nbsp;&nbsp;&nbsp;Calcul (nœud)</h1>

*Combine deux nombres (Additionner / Soustraire / Multiplier / Diviser / Modulo / Puissance) depuis un menu déroulant en ligne ; protège contre la division par zéro et les résultats non finis. Sensible aux listes.*

<p align="center"><a href="../images/fr/diagrams/node-math.png"><img src="../images/fr/diagrams/node-math.png" width="334" alt="Diagramme du nœud Calcul"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Calcul


## Entrées

- **A** (number) — le premier opérande.
- **B** (number) — le second opérande.

## Sorties

- **Résultat** (number) — A et B combinés par l'opération choisie.

> [!NOTE]
> **Modulo** renvoie le reste de A ÷ B et **enveloppe toujours vers le positif** (contrairement à un `%` brut), donc c'est sûr pour ramener un index ou un décalage négatif dans la plage — une valeur juste en dessous de 0 ressort juste en dessous de B, pas négative.
>
> **Puissance** élève A à la puissance B (`A^B`) — donc `A ^ 0,5` est une racine carrée, l'astuce qu'utilise la recette [Phyllotaxie](phyllotaxis) pour faire croître son rayon uniformément.

## Sensible aux listes

A et B n'ont pas besoin d'être des nombres uniques. Alimenter l'un ou l'autre avec une **liste** et Calcul applique l'opération à travers elle : une liste contre un scalaire **se diffuse** (le scalaire s'applique à chaque élément), et deux listes **s'apparient index par index** (à la plus courte). C'est ce qui transforme une [Série](node-series) d'index en toute une liste d'angles ou de rayons en un seul nœud. Voir [Listes et collections](lists-collections).
