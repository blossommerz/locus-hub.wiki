<!-- breadcrumb -->
[Accueil](Home) › Langue et i18n

‹ Précédent : [Thèmes](themes) | Suivant : [Raccourcis clavier](shortcuts) ›

# Préférences et langue

<!-- /breadcrumb -->

# Langue et internationalisation

*Comment changer la langue de l'interface de Locus, et ce qu'il faut attendre de sa couverture de traduction.*

Locus peut afficher son interface en plus d'une langue. Les menus, la palette de commandes, les info-bulles, le panneau Calques et la fenêtre d'Aide intégrée tirent tous leur texte de catalogues traduits plutôt que d'être codés en dur, de sorte que toute l'application peut changer de langue d'un bloc.

Locus propose **cinq langues** :

- English (anglais)
- Español (espagnol)
- Deutsch (allemand)
- Français
- Türkçe (turc)

Il existe aussi un « pseudo-langage » d'assurance qualité que l'équipe Locus utilise pour les tests — il n'est pas proposé dans le sélecteur, n'étant pas destiné à un usage courant.

## Choisir votre langue

1. Ouvrez **Réglages…** depuis le menu de l'application (ou appuyez sur **⌘,** — **Ctrl+,** sous Windows).
2. Repérez la ligne **Langue**, dans la section **Général**, et ouvrez le menu déroulant.
3. Choisissez l'une des cinq langues.

Il n'y a pas d'entrée séparée « Par défaut du système » dans la liste — le menu déroulant affiche toujours la langue réellement active, qui est la langue de votre système au premier lancement (voir ci-dessous).

Quand vous changez de langue, Locus recharge — **les deux fenêtres**, si vous exécutez Modélisation et Nœuds séparément — pour que chaque menu, étiquette et info-bulle se reconstruise ensemble dans la nouvelle langue. C'est un rafraîchissement volontaire, ponctuel — pas une erreur.

## Comment la langue par défaut est choisie

Si vous n'avez pas choisi de langue vous-même, Locus suit la langue de votre système au premier lancement. S'il n'a pas de traduction pour cette langue, il retombe sur l'anglais. Une fois que vous avez fait un choix explicite dans les Réglages, ce choix reste actif jusqu'à ce que vous le changiez.

## Ce qui est traduit

Quand vous changez de langue, le changement atteint les surfaces avec lesquelles vous interagissez le plus :

- La barre de menus et ses éléments
- La palette de commandes
- Les info-bulles de la barre d'outils
- Les étiquettes de type d'objet dans le panneau Calques
- Les boîtes de dialogue et les messages d'état
- La fenêtre d'**Aide** intégrée elle-même (voir ci-dessous)

Comme tout cela puise dans les mêmes catalogues traduits, ces éléments changent ensemble plutôt qu'un par un.

## L'Aide aussi est localisée

La fenêtre d'**Aide** (**F1**, ou clic droit sur un nœud/outil ▸ Aide) suit votre choix de langue. Ouvrez-la après être passé à Español, Deutsch, Français ou Türkçe, et ses pages, la navigation de la barre latérale, et la recherche apparaissent toutes dans cette langue — y compris un petit sélecteur de langue à l'intérieur même de la fenêtre d'Aide.

Si une page d'Aide donnée n'a pas encore été traduite, cette page retombe sur l'original anglais plutôt que d'afficher une erreur ou une page vide — les liens profonds depuis un clic droit restent indépendants de la langue et résolvent vers quelle que soit la page existant dans votre langue.

> [!NOTE]
> Ajouter une nouvelle langue est une tâche purement liée au contenu pour l'équipe Locus — aucune recompilation de l'application n'est nécessaire — donc la liste des langues disponibles peut s'allonger avec le temps.

> [!CAUTION]
> **Vérifier avec la build**
> L'internationalisation est un système en évolution, et toutes les chaînes de l'application ne sont pas encore traduites. Certains textes plus récents ou moins courants peuvent encore apparaître en anglais quel que soit votre choix de langue. Vérifiez la couverture par rapport à la version que vous utilisez.
