<!-- breadcrumb -->
[Accueil](Home) › Curseurs et entrées numériques

‹ Précédent : [Ajouter et connecter des nœuds](adding-nodes) | Suivant : [Garder le graphe de nœuds bien rangé](organizing) ›

# La fenêtre de Nœuds

<!-- /breadcrumb -->

# Curseurs et entrées numériques

*Alimenter le graphe de nœuds en nombres avec des curseurs, des constantes et un raccourci de plage.*

La plupart des motifs sont pilotés par des nombres — comptes, angles, décalages. Locus offre deux façons de les fournir, plus des raccourcis pour régler rapidement la plage d'un curseur.

## Le nœud Curseur

Un **Curseur** est une valeur glissable avec une plage configurable. Glisser sa poignée pour balayer un nombre, et tout ce qui est en aval se met à jour en direct — parfait pour ajuster un compte ou un décalage à l'œil. Sa sortie unique peut se ramifier vers autant d'entrées que voulu, donc un seul curseur peut piloter plusieurs nœuds à la fois.

Double-cliquer sur la valeur du curseur pour ouvrir un petit panneau où régler la **Valeur** exacte (le champ est ciblé en premier — taper un nombre et presser Retour), ainsi que son Min, Max et Pas.

## Le nœud Nombre

Un **Nombre** est la source la plus simple : une constante numérique fixe avec une sortie et sans plage ni pas. Double-cliquer sur son champ et taper la valeur. Utiliser ce nœud quand on veut un chiffre fixé qui ne bougera pas, plutôt que quelque chose à glisser.

> [!NOTE]
> De nombreuses entrées de nœud acceptent un nombre tapé directement dans le socket, sans nœud séparé nécessaire. Recourir à un nœud Curseur ou Nombre quand on veut *réutiliser* une valeur à travers le graphe de nœuds ou la glisser en direct.

## Une source se nomme elle-même

Câbler un Curseur, un Nombre ou une Couleur dans une entrée et il se renomme d'après ce qu'il pilote — un « Curseur » nu alimentant le **Nombre X** d'une Grille se relabellise **Grille Nombre X**, donc un graphe de nœuds plein de sources se lit comme ce qu'elles *font* plutôt que comme une rangée de boîtes « Curseur » identiques. Piloter plusieurs entrées d'un même nœud et il prend leur nom partagé : Nombre X et Nombre Y ensemble se lisent **Grille Nombre**. Le renommer soi-même et Locus laisse votre nom tranquille ; déconnecter ne le renomme jamais. (Les sources dont la sortie est de la géométrie restent telles quelles.)

## Raccourci de plage : min, défaut, max

Au lieu de placer un curseur et d'ouvrir sa configuration, taper trois nombres séparés par des virgules dans la recherche de nœuds — par exemple `0,0.05,1`. Locus les lit comme **min, défaut, max** et crée un curseur déjà réglé à cette plage. C'est le moyen le plus rapide de faire apparaître un curseur prêt à l'emploi.

Le nombre de décimales tapées dans la valeur **défaut** fixe le pas :

- `0.05` a deux décimales, donc le pas est `0.01`
- `5` n'en a aucune, donc le pas est `1`
- `0.050` en a trois, donc le pas est `0.001`

Si vous entrez la plage à l'envers (min plus grand que max), Locus les échange, et il fixe le défaut dans la plage.

## Aimantation au pas

Un curseur n'atterrit jamais que sur des valeurs de sa propre série — en commençant au minimum et en progressant par la taille du pas (min, min + pas, min + 2·pas, et ainsi de suite). Qu'on glisse, tape une valeur, ou la règle dans la boîte de dialogue de configuration, le résultat s'aimante à un vrai membre de la série.

Deux choses en découlent :

- Un curseur avec **min 1, pas 2** produit 1, 3, 5, 7, 9 — mesuré depuis *son* minimum, pas depuis zéro.
- Si le maximum n'est pas lui-même sur la série, le curseur s'arrête au plus grand pas en dessous. Avec min 1, pas 2, max 10, il plafonne à **9**, pas à 10.

> [!TIP]
> Parce qu'un défaut tapé avec N décimales s'aligne toujours avec un pas de cette taille, le raccourci `min,défaut,max` produit toujours un défaut déjà sur la série.
