<!-- breadcrumb -->
[Accueil](Home) › Garder le graphe de nœuds bien rangé

‹ Précédent : [Curseurs et entrées numériques](sliders) | Suivant : [Listes et collections](lists-collections) ›

# La fenêtre des nœuds

<!-- /breadcrumb -->

# Garder le graphe de nœuds bien rangé

*Groupes, relais, disposition automatique, et autres outils pour un graphe de nœuds lisible.*

Une recette de motif grandit vite. Ces outils gardent un graphe de nœuds dense lisible — tous sont purement cosmétiques, donc aucun ne change ce que votre motif évalue.

## Groupes

Envelopper un ensemble de nœuds dans un **Groupe** : un cadre coloré et étiqueté dessiné derrière eux, qui s'ajuste autour de ses membres. Appuyer sur **⌘G** pour grouper votre sélection et **⌘⇧G** pour retirer un groupe (sur Windows, utiliser **Ctrl** partout où ces pages montrent **⌘**). Le recolorer ou le renommer depuis sa puce d'étiquette ou son menu contextuel. Les groupes sont enregistrés avec votre fichier, et déplacer un groupe emporte ses membres avec lui.

> [!NOTE]
> Un Groupe ici est purement un fond visuel pour organiser le canevas. C'est différent d'un cluster, qui replie des nœuds en un seul nœud réutilisable — voir [Clusters](clusters).

## Relais

Un **Relais** est une petite capsule de passage qui redirige et étiquette un câble sans changer sa valeur. Double-cliquer sur un câble pour en insérer un, puis clic droit dessus pour Insérer, Renommer, ou Supprimer. Utiliser les relais pour donner un nom à une longue connexion, ou pour la faire contourner proprement d'autres nœuds.

## Ranger la disposition

<p align="center"><a href="../images/fr/diagrams/asanoha-recipe.png"><img src="../images/fr/diagrams/asanoha-recipe.png" width="100%" alt="Cinq étapes, de gauche à droite : une construction au compas et au cercle tenant un petit triangle A–E–C ; ce triangle décalé vers l'intérieur en une fine nervure ; le triangle pivoté en une unité à trois branches ; pivoté encore en une rosace à six branches ; et la rosace pavée en un champ asanoha continu."></a></p>

<p align="center"><a href="../images/fr/diagrams/organizing-before.png"><img src="../images/fr/diagrams/organizing-before.png" width="100%" alt="Un graphe de nœuds emmêlé : des cartes qui se chevauchent et s'empilent les unes sur les autres, de courts câbles qui rebroussent chemin sur eux-mêmes, aucune direction de flux claire."></a></p>

<p align="center"><a href="../images/fr/diagrams/organizing-after.png"><img src="../images/fr/diagrams/organizing-after.png" width="100%" alt="Le même graphe de nœuds après Ranger : les mêmes cartes et câbles disposés en couches propres de gauche à droite, les nœuds source à gauche traversant Décalage, Rotation, Segment et Réseau : dirigé jusqu'à un Aperçu à droite, avec les câbles se routant proprement entre les couches."></a></p>

Appuyer sur **⌘L** pour disposer automatiquement tout le graphe de nœuds. Locus organise les nœuds en couches propres de gauche à droite avec un espacement généreux pour que les câbles aient de la place pour respirer et se contourner les uns les autres. C'est une seule étape, donc un simple **⌘Z** l'annule si le résultat ne vous plaît pas.

Voici ce que cela vaut sur une vraie recette. Le graphe de nœuds ci-dessous construit un motif *asanoha* (feuille de chanvre) — un triangle, décalé en une fine nervure, pivoté en une rosace à six branches, puis pavé sur le plan :

*Construction → décalage → rotation ×3 → rotation ×6 → réseau — une douzaine de nœuds environ.*

Aucune étape n'est difficile à câbler seule. Mais les nœuds posés sur le canevas au fur et à mesure que l'idée prend forme — un curseur ici, une référence là, partout où il y a de la place — s'accumulent vite. Construite dans la précipitation et laissée là où elle a poussé, cette même recette ressemble à ceci :

*Avant — la recette câblée dans la précipitation : cartes qui se chevauchent, câbles qui rebroussent chemin sur eux-mêmes.*

Un **⌘L**, et les mêmes nœuds et les mêmes câbles retombent en couches propres de gauche à droite :

*Après **⌘L** — les mêmes nœuds et les mêmes câbles, en couches propres de gauche à droite.*

## Points de passage des câbles

Vous pouvez façonner un câble à la main :

- **Alt-clic** sur un câble pour y déposer un point de passage.
- **Glisser** un point de passage pour reformer la courbe ; le câble s'y écoule sans à-coups.
- Sélectionner un point de passage et appuyer sur **Suppr** pour le retirer.

Déplacer un seul nœud et ses points de passage restent en place tandis que les extrémités suivent les connecteurs. Déplacer tout un groupe ou une sélection multiple et les câbles routés à la main à l'intérieur voyagent avec les nœuds.

## Sélectionner en amont et en aval

Pour saisir toute une branche, utiliser **⌘U** pour ajouter tout ce qui alimente *dans* votre sélection (en amont) et **⌘⇧U** pour ajouter tout ce qui *dépend d'elle* (en aval). Les deux sont aussi dans le menu contextuel d'un nœud. Pratique pour sélectionner une sous-recette avant de la grouper ou de la déplacer.

## Encadrer un lot de câbles

Glisser un cadre de sélection sur le graphe de nœuds balaie normalement des nœuds. Mais quand la boîte n'attrape **aucun nœud du tout**, elle sélectionne les **câbles** qu'elle croise à la place — pour pouvoir encadrer un paquet lâche de connexions et les supprimer en un seul geste, sans les traquer une par une. Commencer le glissement sur un canevas vide, tracer la boîte sur juste les câbles voulus, et appuyer sur **Suppr** pour les couper.

## Verrouiller un nœud

Clic droit sur un nœud et choisir **Verrouiller** pour le maintenir en place. Un nœud verrouillé ne peut pas être déplacé ni modifié, donc une partie du graphe que vous avez fixée reste en place pendant que vous travaillez autour.

Le verrouillage est **conscient des dépendances et s'étend jusque dans le modèle** : verrouiller un nœud verrouille aussi les objets du modèle que ce nœud pilote via une Référence. Tant que le nœud est verrouillé, ces objets ne peuvent pas être déplacés ni modifiés sous lui sur le canevas — la recette et la géométrie qu'elle produit restent synchronisées. Déverrouiller le nœud et ils redeviennent libres.

## Annuler pour le graphe de nœuds

L'éditeur de nœuds garde son **propre** historique d'annulation, séparé de celui du modèle — jusqu'à 100 étapes. Un glissement ou une modification entière compte comme une seule étape, et chaque type de changement est couvert : ajouter, supprimer, câbler, modifier une valeur, grouper, et reformer des points de passage. Utiliser **⌘Z** pour annuler et **⌘⇧Z** pour rétablir tant que le panneau Nœuds est actif.

## Désactiver un nœud

Clic droit sur un nœud et choisir **Désactiver** pour le contourner sans le supprimer. Un nœud désactivé grise avec un contour en pointillés et fait simplement passer son entrée directement à sa sortie, comme s'il n'était pas là — pratique pour comparer un motif avec et sans une étape. Clic droit à nouveau et choisir **Activer** pour le rallumer.

> [!TIP]
> Les nœuds qui prennent plusieurs entrées — comme les opérations booléennes — les font toutes passer quand ils sont désactivés, donc contourner l'un d'eux ne fait jamais silencieusement disparaître une partie de votre géométrie.

## Déconnecter un nœud

**Déconnecter** retire un nœud d'un câble sans le supprimer : tout ce qui alimente la première entrée du nœud est joint directement aux destinations de sa première sortie, si bien que le flux se referme comme si le nœud s'était écarté. C'est l'inverse exact de déposer un nœud sur un câble. Vous le trouverez dans le menu contextuel d'un nœud, à côté de Désactiver.

Déconnecter garde le nœud — cela le détache seulement du chemin de passage, en le laissant sur le canevas pour le glisser sur un autre câble plutôt que de tout reconstruire. Une source connectée à l'une de ses *autres* entrées (un Curseur sur la Distance d'un Décalage, disons) voyage avec lui. Et le rebranchement est vérifié par type comme un câble tracé à la main : si l'entrée et la sortie du nœud sont de types différents — Longueur prend une géométrie et donne un nombre —, ses voisins restent non connectés plutôt que mal câblés.
