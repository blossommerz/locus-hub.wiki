<!-- breadcrumb -->
[Accueil](Home) › Le pipeline de demi-teintes

‹ Précédent : [Phyllotaxie](phyllotaxis) | Suivant : [Nœuds conscients des champs](field-nodes) ›

# Champs pilotés par l'image

<!-- /breadcrumb -->

# Le pipeline de demi-teintes

*Piloter la géométrie à partir d'une image — Image → Échantillon d'image → Mappeur de courbe → un nœud conscient des champs → Réaliser.*

Locus peut piloter la géométrie à partir d'une **image**, si bien qu'une photo ou un dégradé
devient un champ de points, de lignes ou de tuiles de taille variable — une demi-teinte. C'est
un petit pipeline de nœuds composable.

## La chaîne

1. **Image** — charger une image matricielle dans le graphe de nœuds.
2. **Échantillon d'image** — lire la luminosité de l'image (ou un canal spécifique) en un
   **champ de valeurs** : une fonction qui renvoie un nombre pour n'importe quel point de
   l'espace, basé sur le pixel à cet endroit. Il gère la façon dont l'image se répète en
   mosaïque ou s'étire sur votre design.
3. **Mappeur de courbe** — remappe ces valeurs à travers une courbe modifiable (façon Courbes
   de Photoshop), avec un min/max de sortie — pour contrôler comment la luminosité se mappe sur
   votre effet. Il a un interrupteur d'aperçu pour le fantôme de champ à l'écran.
4. **Un nœud conscient des champs** — alimenter le champ dans un nœud qui en accepte un
   (Échelle, Décalage, Rayon de cercle, Angle de rotation, Placer, …). Le nœud échantillonne le
   champ **par élément**, donnant à chaque forme une valeur selon sa position.
5. **[Réaliser](realize)** — rendre réel le champ de géométrie résultant.

## L'exemple canonique

<p align="center"><a href="../images/fr/diagrams/pipeline-placement.png"><img src="../images/fr/diagrams/pipeline-placement.png" width="70%" alt="Canevas de modélisation : une image de dégradé radial doux placée par ses deux points du coin inférieur étiquetés LL et LR, avec un seul petit contour de carré à l'origine"></a></p>

<p align="center"><a href="../images/fr/diagrams/pipeline-array.png"><img src="../images/fr/diagrams/pipeline-array.png" width="70%" alt="Le carré unique réparti en une grille de 21 par 21 carrés couvrant l'emprise de l'image, points de coin LL et LR marqués"></a></p>

<p align="center"><a href="../images/fr/diagrams/pipeline-graph.png"><img src="../images/fr/diagrams/pipeline-graph.png" width="100%" alt="Le graphe de nœuds : les points référencés LL et LR vers un nœud Image montrant la vignette du dégradé, vers Échantillon d'image ; une Région carrée référencée vers Réseau ; Réseau vers la géométrie d'Échelle et le champ image vers l'entrée échelle d'Échelle ; Échelle vers un Aperçu, avec des aperçus aussi sur l'image et le réseau"></a></p>

<p align="center"><a href="../images/fr/diagrams/pipeline-result.png"><img src="../images/fr/diagrams/pipeline-result.png" width="70%" alt="Le résultat en demi-teinte : un champ de carrés noirs, grands au centre lumineux et se réduisant en petits points vers les bords sombres, points de coin LL et LR marqués"></a></p>

Une grille de petites formes → **Échelle** pilotée par un champ image → chaque forme dimensionnée par
la luminosité locale = une demi-teinte classique. Remplacer Échelle par Rotation ou Décalage et la même
image pilote un effet différent. Voici le processus de bout en bout.

**1 — Placer l'image et dessiner le motif.** Référencer deux points comme les coins inférieurs de l'image (LL, LR), puis dessiner un petit carré à l'origine — la forme à répéter.

**2 — Répartir le carré sur l'image.** Un nœud **Réseau** remplit l'emprise de l'image de copies — ici une grille 21×21 à un espacement de 11 mm.

**3 — Le graphe de nœuds.** La **Région carrée** référencée alimente **Réseau** ; la luminosité de l'image (**Image → Échantillon d'image**) alimente l'entrée *Échelle* d'**Échelle** ; **Réseau** alimente la *Géométrie* d'**Échelle**. Échelle échantillonne le champ par copie. (Cet exemple minimal prévisualise chaque étape et saute le Mappeur de courbe optionnel.)

**4 — Le résultat.** Chaque copie est mise à l'échelle selon la luminosité qui se trouve dessous — grande là où l'image est claire, se réduisant à rien là où elle est sombre. Une demi-teinte.

## Suite

Voir [Nœuds conscients des champs](field-nodes) pour savoir quelles entrées lisent un champ.
