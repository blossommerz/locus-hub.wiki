<!-- breadcrumb -->
[Home](Home) › Ajouter et connecter des nœuds

‹ Précédent : [Connecteurs et câbles](sockets-and-wires) | Suivant : [Curseurs et entrées numériques](sliders) ›

# La fenêtre de Nœuds

<!-- /breadcrumb -->

# Ajouter et connecter des nœuds

*Ajoutez des nœuds depuis le menu ou la palette de commandes et câblez-les rapidement.*

Il y a deux façons de placer un nœud, et une poignée de petits gestes qui rendent le câblage rapide une fois le graphe de nœuds chargé.

## Le menu Ajouter

Le menu Ajouter regroupe les nœuds en huit catégories pour que les blocs apparentés restent ensemble :

- **Entrée** — sources de valeurs (curseurs, nombres, interrupteurs, aléatoire)
- **Données** — outils de listes et de collections
- **Point** — positions et travail sur les points
- **Courbe** — lignes et contours
- **Région** — zones remplies
- **Transformer** — déplacer, pivoter, mettre à l'échelle, refléter
- **Cluster** — les nœuds d'entrée et de sortie pour construire des clusters réutilisables
- **Pont** — les nœuds qui font entrer et sortir la géométrie du graphe de nœuds

Parcourez une catégorie quand vous savez à peu près quel genre de chose vous voulez, mais pas son nom exact.

## La palette de commandes

Pour aller vite, ouvrez la palette de commandes et commencez à taper. Elle cherche dans **tout** — chaque nœud et chaque commande — et affiche une courte description à côté de chaque résultat pour distinguer des nœuds similaires avant d'en placer un. La palette **apprend aussi votre ordre** : les nœuds que vous utilisez le plus remontent en haut avec le temps, pour que vos choix habituels arrivent en premier.

> [!TIP]
> Taper trois nombres séparés par des virgules dans la palette crée un curseur au lieu de lancer une recherche. Voir [Curseurs et entrées numériques](sliders).

> [!TIP]
> **Saisie rapide pour les sources de valeurs.** Tapez un nombre nu et appuyez sur Entrée pour déposer un nœud **Nombre** qui le contient. Vous pouvez aussi taper une **constante nommée** — elles sont trouvées par correspondance approximative, donc quelques lettres suffisent — pour déposer un Nombre avec cette valeur :
>
> - **Maths :** `pi`, `tau`, `e`, `phi`, `sqrt 2` / `sqrt 3` / `sqrt 5`, `silver`, et `goldenAngle` (137,5°, dans les mêmes degrés qu'utilise Rotation).
> - **Conversions d'unités :** comme [les nombres des nœuds sont toujours en millimètres](preferences#the-node-graph-is-always-millimeters), ces constantes convertissent vers et depuis votre unité de travail. `intomm` (25,4) et `mmtoin`, plus `fttomm` / `mmtoft` et `mtomm` / `mmtom` — ainsi que les versions **aire** `sqintosqmm` / `sqmmtosqin` (et les équivalents pied/mètre). Multiplier par l'une d'elles fait passer une valeur d'une unité à l'autre : un nœud Calcul faisant `valeur × mmtoin` lit une longueur en mm et la sort en pouces, `aire × sqmmtosqin` transforme des mm² en in². Les nouvelles unités ajoutées à l'application obtiennent automatiquement leurs quatre constantes.
>
> La liste complète, avec des exemples travaillés, se trouve sur la page [Constantes et conversions d'unités](constants).

## Connecter des nœuds

Pour câbler deux nœuds, faites glisser d'un connecteur de **sortie** vers un connecteur d'**entrée**. La connexion ne prend que si les deux extrémités sont de types compatibles — un type correspondant, ou un connecteur *quelconque* qui accepte n'importe quoi.

### Déposer un nœud sur un câble

Vous n'avez pas besoin de déconnecter puis reconnecter pour insérer un nœud en plein milieu d'un flux. Faites glisser un nœud sur un câble existant et, s'il a une entrée et une sortie compatibles avec ce que ce câble transporte, le câble s'illumine d'un halo en pointillés pour prévisualiser la greffe. Déposez-le là et Locus recâble la connexion pour qu'elle passe **à travers** votre nouveau nœud — le lien d'origine est remplacé par deux, un vers le nœud et un depuis le nœud.

C'est la façon rapide de déposer une Rotation ou un Style au milieu d'une chaîne déjà terminée.

## Petits gains de temps

- **Tab** valide le champ en cours d'édition et saute à la **prochaine valeur modifiable** du nœud, avec son texte pré-sélectionné. Maj+Tab recule d'un cran. Un nœud à plusieurs champs — le X et le Y d'un point, par exemple — se remplit sans toucher la souris.
- **Double-cliquer sur l'en-tête d'un nœud** le renomme. Votre nom personnalisé se place à gauche ; le type sous-jacent du nœud reste à droite, en texte plus petit et plus clair, pour ne jamais perdre de vue ce qu'il est. Effacer le nom revient au nom par défaut.
- **Clic droit sur un nœud ▸ Aide** ouvre la page wiki de ce nœud dans le visualiseur de documentation intégré à l'application — le chemin le plus rapide d'un nœud vers sa référence.

> [!NOTE]
> Renommer un nœud n'est qu'une étiquette — cela ne change ni ce que fait le nœud ni comment il se connecte.
