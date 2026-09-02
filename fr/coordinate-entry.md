<!-- breadcrumb -->
[Home](Home) › Saisir des coordonnées

‹ Précédent : [Points](points) | Suivant : [Lignes, demi-droites et segments](lines) ›

# Modélisation — Dessiner

<!-- /breadcrumb -->

# Saisir des coordonnées

*Déposez un point à des coordonnées exactes en les tapant dans la palette de commandes — dans votre propre unité, absolues ou relatives.*

Parfois vous savez exactement où un point doit aller. Au lieu de cliquer puis de le corriger dans le panneau Calques, tapez les coordonnées directement dans la **palette de commandes** de modélisation.

## Placer un point par coordonnées

Avec la fenêtre de modélisation active, ouvrez la palette de commandes et tapez une paire de nombres séparés par une **virgule ou un espace** :

```
40, 25
```

Locus propose une commande **Nouveau point (40, 25)** ; appuyez sur **Entrée** et il dépose un point libre à cet endroit et le sélectionne — une seule étape d'annulation.

## Votre unité, pas les millimètres

Les nombres sont lus dans votre **unité d'affichage actuelle** (réglée dans les [Réglages](preferences)) et convertis pour vous. Locus stocke toute la géométrie en **millimètres** en interne, mais vous n'avez jamais à penser en mm sauf si c'est votre unité de travail — tapez `1, 0.5` en pouces et vous obtenez un point à un pouce à droite, un demi-pouce plus haut. L'aperçu affiche l'unité pour que vous puissiez confirmer.

## Relatif à un point sélectionné

Sélectionnez d'abord un seul point, puis faites précéder la saisie de **`+`** ou **`−`** et Locus lit la paire comme un **décalage** depuis ce point :

- Point sélectionné à (0,5, 0,5), tapez `+0.1, 0.5` → un nouveau point à (0,6, 1,0).

Sans point unique sélectionné, un signe en tête n'est qu'une coordonnée négative — `-5, 3` fait toujours un point absolu à (−5, 3).

> [!TIP]
> Comme le raccourci peut commencer par un signe ou un point décimal, la palette **s'ouvre sur `.`, `+` et `−`** en plus des lettres et des chiffres. Commencez simplement à taper la coordonnée — vous n'avez pas besoin d'ouvrir la palette d'abord.

## Déplacer un point déjà placé

Pour repositionner un point existant, dépliez sa ligne dans le panneau Calques et modifiez ses champs **X / Y** — ceux-ci acceptent de l'arithmétique, pas seulement un nombre simple : `+`, `−`, `*` et `/`, avec la priorité normale (donc `10*2+5` se lit comme 25). Les mêmes expressions fonctionnent dans les entrées numériques des nœuds. Voir [Points](points).

> [!NOTE]
> **Le millimètre est l'unité interne.** Tout ce que vous tapez dans un champ porteur d'unité — ici, les champs X/Y du panneau Calques, et les entrées numériques des nœuds — est converti en millimètres pour le stockage et reconverti dans votre unité d'affichage pour la lecture. Si un nombre semble décalé d'un facteur de conversion d'unité, vérifiez votre unité de travail dans les Réglages.

## Voir aussi

- [Points](points) · [Réglages](preferences)
