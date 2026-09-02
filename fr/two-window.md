<!-- breadcrumb -->
[Accueil](Home) › Mode deux fenêtres

‹ Précédent : [Convertir en nœuds](convert-to-nodes) | Suivant : [Les 17 groupes de papier peint](wallpaper-groups) ›

# Relier Modélisation et Nœuds

<!-- /breadcrumb -->

# Mode deux fenêtres

*Ouvrir les fenêtres de Modélisation et de Nœuds comme des fenêtres séparées qui restent synchronisées.*

<p align="center"><a href="../images/fr/diagrams/two-window.png"><img src="../images/fr/diagrams/two-window.png" width="100%" alt="Deux fenêtres de l'application côte à côte. La fenêtre de Modélisation contient la construction dessinée à la main (un hexagone avec ses points de définition) et possède la construction ; la fenêtre de Nœuds contient le graphe de nœuds (Curseur → Réseau → Aperçu) et possède le graphe de nœuds. Un lien en pointillés bidirectionnel étiqueté synchronisé relie les deux — seules les entrées voyagent d'un côté à l'autre, et chaque fenêtre régénère sa géométrie localement."></a></p>

Par défaut, les panneaux Modélisation et Nœuds partagent une seule fenêtre, séparés par un diviseur. On peut
aussi les ouvrir comme **deux fenêtres séparées** — utile sur un petit écran (une grande fenêtre de
modèle plus une petite fenêtre de nœuds pour ajuster les curseurs) ou sur deux écrans.

## Ouvrir une deuxième fenêtre

Depuis le menu **Fenêtre**, choisir **Ouvrir l'éditeur de nœuds dans une nouvelle fenêtre**. L'éditeur de nœuds
s'ouvre dans sa propre fenêtre et la fenêtre principale bascule pour ne montrer que le modèle — les deux
restant synchronisés.

La disposition classique à fenêtre unique reste inchangée ; le mode deux fenêtres est purement additif.

## Recombiner en une seule fenêtre

Une fois terminé, choisir **Combiner les fenêtres** depuis le menu **Fenêtre** pour ancrer l'éditeur de nœuds
de retour dans la fenêtre principale et revenir à la disposition à panneau divisé unique. Les deux vues
se refusionnent en une seule fenêtre avec le diviseur entre elles, exactement où vous les avez laissées
— rien dans le graphe ou la construction n'est perdu dans l'aller-retour. (Si les fenêtres sont
déjà combinées, la commande le signale simplement.)

## Comment les deux fenêtres restent synchronisées

Chaque fenêtre exécute l'application complète et calcule sa propre géométrie ; seules les compactes
**entrées** voyagent entre elles — le graphe de nœuds et la construction dessinée à la main. La
géométrie générée (comme un champ de demi-teintes) est régénérée localement dans chaque fenêtre, pas
envoyée sur le fil.

L'appartenance est répartie pour que les modifications ne s'écrasent jamais l'une l'autre : la **fenêtre de nœuds possède le
graphe de nœuds**, la **fenêtre de modèle possède la construction**, et chacune ne diffuse que son propre
côté. Ajouter un curseur dans la fenêtre de nœuds et regarder le modèle réagir ; dessiner un point dans le
modèle et le graphe de nœuds le voit.

## Bon à savoir

- Le menu **Fichier** ne vit que sur la fenêtre du modèle — elle possède le document, donc il n'y a
  qu'un seul propriétaire de l'enregistrement.
- **⌘S fonctionne toujours depuis la fenêtre de nœuds.** Même si seule la fenêtre de modèle porte le
  menu Fichier, presser Enregistrer dans la fenêtre de nœuds passe par cet unique propriétaire de l'enregistrement et
  écrit le document — pas besoin de recliquer d'abord sur la fenêtre de modèle.
- La barre de menus native suit la fenêtre qui a le focus.

> [!CAUTION]
> **Fonctionnalité de bureau, encore en maturation**
> Le mode deux fenêtres est une fonctionnalité de l'application de bureau (un deuxième onglet de navigateur en est
> l'équivalent en mode développement). Quelques raffinements — l'annulation entre fenêtres, le glisser-déposer entre fenêtres — sont
> encore en cours. Confirmer le comportement actuel avec la version.
