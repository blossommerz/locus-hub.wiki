<!-- breadcrumb -->
[Accueil](Home) › Enregistrement et ouverture

‹ Précédent : [Le fichier .locus](locus-format) | Suivant : [Exporter en SVG](export-svg) ›

# Enregistrement, export et fichiers

<!-- /breadcrumb -->

# Enregistrement et ouverture

*Créer, ouvrir, enregistrer et fusionner des designs Locus depuis le menu Fichier.*

Toutes les commandes de fichier se trouvent dans le **menu Fichier** côté Modélisation de la fenêtre. De là, vous démarrez de nouveaux designs, rouvrez d'anciens, enregistrez votre travail, et tirez un autre design dans celui que vous éditez.

## Les bases

- **Nouveau** (**⌘N**) — démarrer un design vide et frais.
- **Ouvrir** (**⌘O**) — charger un design `.locus` existant.
- **Enregistrer** (**⌘S**) — réécrire votre design actuel dans son fichier en place.
- **Enregistrer sous** (**⇧⌘S**) — écrire une copie sous un nouveau nom, en laissant l'original intact.

Dans l'application de bureau, ces commandes ouvrent les panneaux de fichiers natifs standard — le Finder sur macOS, l'Explorateur de fichiers sous Windows — donc enregistrer et ouvrir se ressent comme n'importe quel autre programme : vous choisissez vous-même le dossier et le nom, n'importe où sur votre disque.

## Garde-fou des modifications non enregistrées

Locus ne laisse jamais **Nouveau**, **Ouvrir**, la fermeture d'une fenêtre, ou quitter (**⌘Q**) jeter du travail non enregistré en silence — chacun s'arrête et demande d'abord si le design actuel a des modifications non enregistrées :

- **Nouveau** offre le choix complet **Enregistrer / Ignorer / Annuler** : **Enregistrer** écrit d'abord votre travail, **Ignorer** efface le design sans enregistrer, et **Annuler** fait marche arrière et laisse tout comme c'était.
- **Ouvrir** pose une question oui/non plus simple — continuer et ignorer les modifications non enregistrées, ou annuler et rester sur le design actuel — puisque vous êtes sur le point de charger un fichier différent par-dessus.
- Fermer une fenêtre ou quitter l'application déclenche aussi l'invite complète **Enregistrer / Ignorer / Annuler** décrite ci-dessus.

Dans la fenêtre Nœuds détachée (qui n'a pas de fichier propre à enregistrer), **Nouveau** retombe sur une simple confirmation d'abandon — l'option Enregistrer complète se trouve sur la fenêtre Modélisation/principale, qui possède le document.

## Les opérations de fichier n'encombrent pas la pile d'annulation

Démarrer un nouveau design ou en ouvrir un réinitialise l'historique d'annulation plutôt que de s'y ajouter — donc **Annuler** après un Ouvrir ou un Nouveau ne revient jamais partiellement dans le design *précédent*. Chaque fichier que vous ouvrez démarre avec une ardoise propre, à la fois dans les historiques d'annulation de Modélisation et de Nœuds.

## Enregistrement automatique et récupération

Locus garde un filet de sécurité en arrière-plan pour les fois où quelque chose tourne mal. De temps en temps, il écrit un **instantané de récupération** de votre travail actuel de côté. Cet instantané ne touche **pas** votre vrai fichier `.locus` — c'est une sauvegarde séparée, prise discrètement pendant que vous travaillez, donc votre fichier enregistré ne change jamais que quand *vous* l'enregistrez.

La fréquence à laquelle l'instantané est pris est fixée par la préférence **intervalle d'enregistrement automatique** dans les Réglages, **120 secondes par défaut**. Voir [Préférences](preferences). L'enregistrement automatique est une **fonctionnalité sous licence** — il fonctionne quand votre copie de Locus est sous licence.

Si l'application se ferme de façon inattendue ou plante, le **prochain lancement propose de restaurer** le travail récupéré, pour qu'une coupure de courant ou une session bloquée ne vous coûte pas les dernières minutes.

> [!IMPORTANT]
> La récupération est un filet de sécurité, pas un substitut à l'enregistrement. L'instantané n'aide qu'après un plantage, et seulement quand la fonctionnalité est sous licence et active — continuez à enregistrer votre travail avec **⌘S** au fil de l'eau.

## Ouvrir récent

Le menu Fichier garde une liste **Ouvrir récent** des designs que vous avez ouverts récemment, du plus récent au plus ancien. C'est le moyen le plus rapide de revenir à ce sur quoi vous travailliez, et il retrouve ces fichiers où qu'ils aient été enregistrés.

## Ajouter — fusionner un autre design

**Fichier ▸ Ajouter…** apporte le contenu d'un autre design `.locus` enregistré *dans* le document déjà ouvert, au lieu de le remplacer. Le design entrant arrive enveloppé dans son propre groupe, nommé d'après le fichier, pour qu'il reste bien rangé et facile à déplacer ou supprimer comme une unité.

Quelques points à connaître :

- La géométrie dessinée à la main, à base de points, arrive **en direct et modifiable** — vous pouvez continuer à l'ajuster.
- La géométrie générée par nœuds arrive **figée à sa forme actuelle** — le graphe de nœuds de l'autre design n'est pas importé, seulement la géométrie résultante (de la même façon qu'importer un SVG apporte des contours, pas une recette).
- Si des noms entrants entrent en collision avec des objets que vous avez déjà, tout le design ajouté reçoit un seul suffixe numérique pour que rien ne se percute — votre travail existant n'est jamais renommé ni perturbé.

Ajouter forme une seule étape d'annulation, et le nouveau groupe est sélectionné quand il atterrit, donc vous pouvez immédiatement le repositionner.

> [!TIP]
> Ajouter est le moyen de construire un composite à partir de parties — tirer un motif enregistré plus tôt et l'arranger à côté de votre construction actuelle. C'est le pendant `.locus` de [l'importation d'œuvres SVG](import).

## Dans la version de développement navigateur

Si vous exécutez Locus dans un navigateur plutôt que dans l'application de bureau, il n'y a pas de panneaux de fichiers natifs. L'application enregistre à la place dans un dossier de projet local et liste vos designs enregistrés par nom dans le menu Fichier, où Enregistrer, Nouveau et Ouvrir fonctionnent depuis cette liste. Ajouter fonctionne de la même façon, avec sa propre liste à côté d'Ouvrir.

## Voir aussi

- [Le fichier .locus](locus-format)
- [Importer des œuvres](import)
