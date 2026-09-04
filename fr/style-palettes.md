<!-- breadcrumb -->
[Accueil](Home) › Palettes de style et Réencrer

‹ Précédent : [Souder et coutures](weld-seams) | Suivant : [Cotes](dimensions) ›

# Modélisation — Édition

<!-- /breadcrumb -->

# Palettes de style et Réencrer

*Huit traits prêts à l'emploi par palette — mines de crayon, plumes de stylo technique, standards de dessin technique — choisis depuis le panneau Calques et appliqués à tout un dessin en une étape.*

Chaque objet dessiné porte un **trait** : une couleur, une largeur, et un pointillé optionnel. Plutôt que de les régler à la main, Locus offre des **palettes de style** — des ensembles nommés de huit traits prêts à l'emploi avec lesquels on encre depuis la bande de style du **[panneau Calques](layers-panel)**. Choisir une palette, cliquer sur un échantillon, et la géométrie sélectionnée prend ce trait.

## L'épaisseur du trait est en vrais millimètres

L'épaisseur d'un trait se mesure en **millimètres**, pas en pixels d'écran — les mêmes poids qu'un dessinateur technique utilise (la série ISO 128 va de 0,13, 0,18, 0,25, 0,35, 0,50, 0,70, 1,00, 1,40 mm). Les épaisseurs s'échelonnent avec le zoom, donc un trait fin de 0,13 mm et un trait lourd de 1,4 mm gardent leur vrai rapport en zoomant, et ils s'exportent à ces tailles réelles.

## Les échantillons peuvent être translucides

La couleur d'un échantillon peut porter sa propre opacité — les huit pigments de la palette **Crayon de couleur** sont tous encrés à opacité partielle, ce qui explique pourquoi ils se lisent comme translucides plutôt que plats. Remplissez ou tracez un contour avec un échantillon dont l'opacité est inférieure à 100 % et la géométrie à laquelle il s'applique se rend transparente d'autant, comme l'Alpha d'un nœud Couleur.

## Les huit palettes

<p align="center"><a href="../images/fr/diagrams/style-palettes.png"><img src="../images/fr/diagrams/style-palettes.png" width="100%" alt="Les huit palettes de style en grille — chaque palette une rangée de ses huit emplacements de trait ordonnés (Graphite 4H à 6B, plumes ISO Rapidograph, cercle chromatique Crayon de couleur, Sépia, ISO 128 codé par pointillés, Blueprint, AutoCAD, Fusion), les emplacements alignés en colonnes à travers toutes les palettes"></a></p>

Chaque palette est huit échantillons partageant une idée. Un échantillon trait-seul réencre une forme sans toucher son remplissage.

*Les huit palettes de trait à l'encre de dessin. Appliquer un échantillon pour réencrer une forme ; **Réencrer** mappe chaque objet sur le même emplacement d'une nouvelle palette. Les traits sont montrés à leurs vrais poids en millimètres, donc les rampes de largeur et les emplacements codés par pointillés ISO / Blueprint se lisent fidèlement.*

- **Graphite** — mines de crayon 4H → 6B ; le trait s'assombrit et s'épaissit ensemble. *(Sur un fond sombre, cette palette devient **Craie** — la même rampe exécutée en pâle.)*
- **Rapidograph** — une encre noire, huit plumes à travers la série de largeurs ISO 128.
- **Crayon de couleur** — huit pigments translucides à un seul poids, également espacés autour du cercle chromatique (OKLCh, luminosité et chroma constants) — pour distinguer les parties, pas pour la hiérarchie. Le gris appartient à Graphite.
- **Sépia** — bistre et gall de fer, le registre manuscrit, exécuté en dilutions d'un lavis fin à une encre pleine puissance.
- **ISO 128** — le standard de dessin technique, où le **motif de pointillés porte le sens** : visible, caché, axe, fantôme, plan de coupe, cote, hachure.
- **Blueprint** — bleu cyanotype : sur papier l'inversion diazo, sur un fond sombre l'impression elle-même.
- **AutoCAD** — les couleurs d'index (rouge / jaune / vert / cyan / bleu / magenta / …) sur noir, avec l'épaisseur de trait codée par couleur — espace modèle, pas un tracé.
- **Fusion** — l'état de contrainte comme couleur : noir est résolu, bleu a encore de la liberté, orange est construction.

## Le clair et le sombre sont des ensembles séparés

Les palettes sont conçues **deux fois** — une fois pour un fond clair, une fois pour un fond sombre — parce qu'un trait n'est pas indépendant du fond : le 6B presque noir de Graphite disparaît sur un canevas sombre, donc sa forme sombre (**Craie**) exécute la rampe dans l'autre sens en traits pâles pour signifier la même chose. Basculer l'application entre clair et sombre vous garde sur la même palette — les emplacements correspondent entre les deux ensembles — et les échantillons se recréent simplement pour le nouveau fond.

## Appliquer un style, et ce qu'hérite une nouvelle géométrie

Cliquer sur un échantillon pour encrer la sélection actuelle. Avec **rien** de stylable sélectionné, l'échantillon choisi devient **collant** — la nouvelle géométrie le prend. Mais quand vous *avez* quelque chose de sélectionné et que ses objets s'accordent sur un style, la nouvelle géométrie hérite de **celui-là** à la place, donc ce que vous dessinez correspond à ce qui existe déjà. Vider la sélection revient à l'échantillon collant.

## Copier le style — la pipette

Pour faire ressembler un objet à un autre, utiliser **Copier le style** (la pipette — depuis la palette de commandes). Sélectionner d'abord l'objet ou les objets à changer, lancer Copier le style, puis cliquer sur l'objet dont on veut l'apparence : tout son style — **remplissage, couleur de contour, largeur et pointillés** — est donné à votre sélection en une étape. Un champ que la source ne porte pas (disons qu'elle n'a pas de remplissage) est *effacé* sur les cibles plutôt que laissé tel quel, pour que le résultat corresponde vraiment à la source. Cela forme une seule étape d'annulation, et **Échap** annule le choix.

## Réencrer — restyler tout un dessin

**Réencrer** fait passer tout un dessin dans la palette sélectionnée en un seul geste. Le style actuel de chaque objet est comparé aux échantillons de chaque palette et réencré au **même emplacement** de la cible — le *HB* de Graphite devient le *moyen* de Sépia, le *caché* d'ISO 128 devient le *caché* de Blueprint, et ainsi de suite. C'est une seule étape d'annulation, et elle traverse un basculement clair↔sombre : elle cherche dans les deux ensembles conçus, donc un objet encré en mode clair se réencre toujours correctement après un passage au sombre.

Le pointillé est aussi mis en correspondance : un objet en pointillés ne s'effondre jamais sur un échantillon plein (sinon le *caché* d'ISO 128 se lirait comme *visible fin*, qui ne diffère que par son pointillé), et encrer dans un emplacement plein efface un pointillé que l'emplacement précédent avait fixé.

> [!TIP]
> Les palettes changent **comment** un dessin se lit — son encre — pas la géométrie. Réencrer est le moyen le plus rapide de voir une construction comme un crayon, comme un bleu de dessin, ou dans le registre de dessin technique ISO sans rien redessiner.

## Voir aussi

- [Le panneau Calques](layers-panel) — où vit la bande de style
- [Thèmes](themes) — les propres couleurs d'interface de l'application, une chose différente de ces encres de dessin
- [Exporter en SVG](export-svg) · [Exporter en DXF](export-dxf)
