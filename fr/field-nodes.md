<!-- breadcrumb -->
[Home](Home) › Nœuds sensibles aux champs

‹ Précédent : [Le pipeline de demi-teintes](pipeline) | Suivant : [Le fichier .locus](locus-format) ›

# Champs pilotés par image

<!-- /breadcrumb -->

# Nœuds sensibles aux champs

*Quelles entrées de nœud acceptent un champ de valeurs, pour qu'une image puisse les piloter par élément.*

<p align="center"><a href="../images/fr/diagrams/field-nodes-effects.png"><img src="../images/fr/diagrams/field-nodes-effects.png" width="100%" alt="Six panneaux, le même champ d'image radial pilotant un nœud sensible aux champs différent dans chacun : Échelle (carrés dimensionnés par la luminosité), Rayon de cercle (cercles), Rotation (carrés tournés), Largeur de rectangle (barres qui s'élargissent), Décalage (contours imbriqués), et Rotation et Échelle (marques qui grandissent et tournent à la fois) — plus grands vers le centre lumineux, se réduisant à rien vers les bords sombres"></a></p>

Un **champ de valeurs** est un nombre qui varie dans l'espace (voir
[Le pipeline de demi-teintes](pipeline)). Certaines entrées de nœud acceptent un champ à
la place d'un simple nombre — quand c'est le cas, le nœud échantillonne le champ **une fois par élément**,
pour que chaque forme d'une liste obtienne sa propre valeur selon sa position.

*Une image, six résultats — le même champ câblé dans un nœud différent dans chaque panneau. Chaque forme échantillonne le champ à sa propre position, donc l'effet enfle vers le centre lumineux et s'estompe aux bords sombres.*

## Entrées qui lisent un champ

- **Échelle** — facteur par élément (autour du centroïde de chaque élément). Le pilote canonique de demi-teintes.
- **Décalage** — distance de décalage par élément.
- **Cercle : centre + rayon** — rayon par élément.
- **Rotation** — angle (en degrés) par élément.
- **Rectangle : dirigé** — largeur dirigée par élément.
- **Placer** — la rotation et l'échelle appliquées à chaque tampon, échantillonnées à chaque point cible.

## Comment le reconnaître

Si une entrée numérique accepte un champ, câbler un champ dedans « fonctionne tout simplement » — la valeur
devient par élément plutôt qu'uniforme. Câbler un nombre simple à la place et l'entrée se comporte
normalement (la même valeur partout).

> [!CAUTION]
> **La liste s'allonge**
> D'autres entrées deviennent sensibles aux champs au fil du temps (rayon de congé/chanfrein, espacement de réseau, et
> d'autres ont été évoquées). Confirmer l'ensemble actuel par rapport à la version au moment de finaliser
> cette page.
