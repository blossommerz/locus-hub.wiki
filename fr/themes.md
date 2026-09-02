<!-- breadcrumb -->
[Accueil](Home) › Thèmes

‹ Précédent : [Préférences](preferences) | Suivant : [Langue et i18n](internationalization) ›

# Préférences et langue

<!-- /breadcrumb -->

# Thèmes

*Recolorer l'accent de l'application — en-têtes de nœuds, ports et câbles, points, contours de région et surlignages de l'interface — depuis une palette prédéfinie ou un échantillon à la fois.*

Locus dessine une seule **couleur d'accent** dans toute l'interface : le remplissage des en-têtes de nœuds, les ports et câbles du graphe de nœuds, le marqueur de point par défaut et les contours de région dans le modèle, le curseur de règle, et les anneaux de focus et boutons principaux du chrome. La boîte de dialogue **Thèmes** permet de changer cet accent — soit en basculant vers une palette prête à l'emploi, soit en éditant chaque pièce à la main.

Le thème par défaut est **Blueprint**, un bleu cyanotype. La palette que Locus utilisait avant est conservée sous le nom **Harbor**.

> [!NOTE]
> **Les thèmes sont cosmétiques.** Changer un thème n'affecte que les couleurs à l'écran — cela ne change jamais votre géométrie, votre fichier, ni rien qui s'exporte. Le **surlignage de sélection doré** vif est délibérément *hors* du thème : les objets sélectionnés restent dorés sous toutes les palettes pour que la sélection se lise toujours clairement.

## Ouvrir la boîte de dialogue Thèmes

Choisir **Thèmes…** dans le **menu de l'application** (le menu « Locus Studio » tout à gauche de la barre de menus) — il se trouve juste sous **Réglages…**.

> [!TIP]
> Dans la version navigateur, qui n'a pas de barre de menus native, presser **⌘⇧,** (Cmd-Maj-virgule ; Ctrl-Maj-virgule sous Windows) pour ouvrir Thèmes.

## Choisir un préréglage

En haut de la boîte de dialogue se trouve un menu déroulant **Préréglage**. Choisir un préréglage recolore **toutes** les parties de l'accent à la fois — le changement s'applique au moment où vous le sélectionnez. Chaque bande ci-dessous montre les quatre couleurs déterminantes de cette palette, dans l'ordre : **En-tête de nœud · En-tête sélectionné · Ports et câbles · Ligne de courbe de valeur**.

| Préréglage | Couleurs |
| --- | --- |
| **Blueprint** | <a href="../images/themes/blueprint.png"><img src="../images/themes/blueprint.png" width="380" alt="Échantillons du thème Blueprint"></a> |
| **Harbor** | <a href="../images/themes/harbor.png"><img src="../images/themes/harbor.png" width="380" alt="Échantillons du thème Harbor"></a> |
| **Graphite** | <a href="../images/themes/graphite.png"><img src="../images/themes/graphite.png" width="380" alt="Échantillons du thème Graphite"></a> |
| **Sage** | <a href="../images/themes/sage.png"><img src="../images/themes/sage.png" width="380" alt="Échantillons du thème Sage"></a> |
| **Lavender** | <a href="../images/themes/lavender.png"><img src="../images/themes/lavender.png" width="380" alt="Échantillons du thème Lavender"></a> |
| **Terracotta** | <a href="../images/themes/terracotta.png"><img src="../images/themes/terracotta.png" width="380" alt="Échantillons du thème Terracotta"></a> |
| **Sandstone** | <a href="../images/themes/sandstone.png"><img src="../images/themes/sandstone.png" width="380" alt="Échantillons du thème Sandstone"></a> |
| **Merlot** | <a href="../images/themes/merlot.png"><img src="../images/themes/merlot.png" width="380" alt="Échantillons du thème Merlot"></a> |
| **Royal** | <a href="../images/themes/royal.png"><img src="../images/themes/royal.png" width="380" alt="Échantillons du thème Royal"></a> |
| **Magenta** | <a href="../images/themes/magenta.png"><img src="../images/themes/magenta.png" width="380" alt="Échantillons du thème Magenta"></a> |
| **Synthwave** | <a href="../images/themes/synthwave.png"><img src="../images/themes/synthwave.png" width="380" alt="Échantillons du thème Synthwave"></a> |
| **Toxic** | <a href="../images/themes/toxic.png"><img src="../images/themes/toxic.png" width="380" alt="Échantillons du thème Toxic"></a> |
| **Fire&Ice** | <a href="../images/themes/fireice.png"><img src="../images/themes/fireice.png" width="380" alt="Échantillons du thème Fire&Ice"></a> |
| **Ultraviolet** | <a href="../images/themes/ultraviolet.png"><img src="../images/themes/ultraviolet.png" width="380" alt="Échantillons du thème Ultraviolet"></a> |
| **Circuit** | <a href="../images/themes/circuit.png"><img src="../images/themes/circuit.png" width="380" alt="Échantillons du thème Circuit"></a> |

## Éditer des couleurs individuelles

Sous le menu déroulant des préréglages, l'accent est décomposé en échantillons nommés, groupés par zone de l'application qu'ils affectent. Cliquer sur n'importe quel échantillon pour ouvrir le sélecteur de couleur et régler cette pièce seule :

- **Nœuds** — *En-tête de nœud*, *En-tête sélectionné*, *Ports et câbles*, *Ligne de courbe de valeur*
- **Modélisation** — *Points*, *Contour de région*, *Curseur de règle*
- **Interface** — *Accent / focus*, *Accent profond*, *Boutons*

Éditer un seul échantillon fait basculer le menu déroulant Préréglage sur **Personnalisé** — vous vous êtes écarté du préréglage et avez fait la palette vôtre. Pour revenir à une palette nommée, il suffit de la choisir à nouveau dans le menu déroulant ; cela réinitialise tous les échantillons à ses valeurs.

> [!TIP]
> Il n'y a pas de bouton **Enregistrer**, et vous n'en avez pas besoin. Chaque changement — un échange de préréglage ou un seul échantillon — s'applique **en direct** : les canevas se repeignent et l'interface se met à jour au fur et à mesure. Presser **Échap**, cliquer sur **Fermer**, ou cliquer en dehors du panneau une fois terminé.

## Ce qui reste, et où

Votre thème est mémorisé **par machine** (il est stocké dans les réglages locaux de l'application sur cet ordinateur), donc il revient comme vous l'avez laissé au prochain lancement de Locus. Comme il vit avec l'application et non le document, un fichier `.locus` ne porte rien de votre thème — ouvrir le même fichier sur une autre machine montre le thème de cette machine, et envoyer un fichier à quelqu'un d'autre ne change jamais ses couleurs.

> [!CAUTION]
> **À confirmer avec la version.** Le système de Thèmes est nouveau (ajouté en v0.1.238). L'ensemble des préréglages et échantillons devrait s'étoffer, donc vérifier les options exactes avec la version que vous utilisez.
