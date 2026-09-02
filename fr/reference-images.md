<!-- breadcrumb -->
[Accueil](Home) › Images de référence

‹ Précédent : [Repères](guides) | Suivant : [Le panneau Calques](layers-panel) ›

# Annotation

<!-- /breadcrumb -->

# Images de référence

*Déposer une image matricielle derrière votre travail comme toile de fond à tracer ou sur laquelle aligner.*

Une image de référence est une image qu'on place sur le canevas pour travailler par-dessus — un croquis, une photo, un scan, un motif existant — pour pouvoir la tracer ou aligner sa construction dessus. Elle se trouve derrière tout le reste, purement comme quelque chose à regarder. Ce n'est pas de la géométrie : rien ne s'y aimante, rien n'en dépend, et elle ne s'exporte pas.

### Placer une image

Utiliser Fichier ▸ Importer une image et choisir une image. Elle se dépose sur le canevas centrée sur l'origine, à sa propre taille en pixels.

L'image est épinglée par **deux points de coin** en bas à gauche et en bas à droite. Ces deux points fixent où elle se trouve, sa taille, et sa rotation — et son ratio d'aspect reste verrouillé, donc elle ne s'étire jamais hors de proportion. Glisser l'un ou l'autre coin pour déplacer, redimensionner ou faire pivoter toute l'image.

### L'ajuster

- **Déplacer / mettre à l'échelle / pivoter :** glisser les deux points de coin.
- **L'estomper :** sélectionner l'image et changer sa transparence dans la bande de style de Calques. Baisser l'alpha permet à votre construction de se lire clairement par-dessus une toile de fond estompée — pratique pour tracer.

L'image est enregistrée à l'intérieur de votre fichier de design, donc un design avec une image de référence reste autonome et voyage avec elle.

### Ce n'est qu'une référence

Une image de référence est une toile de fond et rien de plus :

- Votre construction ne s'y attache jamais — il n'y a rien sur l'image à quoi s'aimanter.
- Elle se trouve toujours tout en bas de la pile, sous toute votre géométrie.
- Elle est exclue de l'export SVG. Ce que vous dessinez par-dessus s'exporte ; la toile de fond ne s'exporte pas.

### Différent d'un champ piloté par image

Déposer une image comme toile de fond est différent d'utiliser une image pour **piloter** un design. Côté graphe de nœuds, on peut échantillonner une image pour que ses valeurs claires et sombres orientent des paramètres à travers l'espace — par exemple, transformer une photo en un champ de points qui grandissent et rétrécissent avec sa luminosité (une demi-teinte). C'est un usage en direct, paramétrique, d'une image qui produit une vraie géométrie, pas une toile de fond passive.

Si vous voulez que l'image façonne votre motif plutôt que de simplement guider votre main, voir [le pipeline de champs](pipeline).

> [!NOTE]
> Règle de base : importer une image de référence quand vous voulez *tracer ou aligner à l'œil* ; utiliser un champ piloté par image quand vous voulez que l'image elle-même *génère* la géométrie.
