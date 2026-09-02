<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › PlaceVariant

‹ Précédent : [Placer](node-place) | Suivant : [RotateVariant](node-rotatevariant) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-placevariant.png" width="60" alt="Icône du nœud PlaceVariant">&nbsp;&nbsp;&nbsp;PlaceVariant (nœud)</h1>

*Appose un membre d'une Collection sur chaque site, choisi par Index (base 0, cyclique).*

<p align="center"><a href="../images/fr/diagrams/node-placevariant-effect.png"><img src="../images/fr/diagrams/node-placevariant-effect.png" width="540" alt="Effet PlaceVariant : une collection de 3 membres (triangle, carré, pentagone, indexés 0-1-2) apposée un membre par site sur une grille de 3 par 2, l'index tournant pour que chaque site reçoive une variante différente."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-placevariant.png"><img src="../images/fr/diagrams/node-placevariant.png" width="334" alt="Diagramme du nœud PlaceVariant"></a></p>

Connecter un champ Aléatoire Par point à Index pour une variante différente par site (une tuile par cellule du réseau) ; un nombre simple donne à chaque site le même membre. Rotation/Échelle prennent chacun un nombre ou un champ de valeurs échantillonné là où la copie atterrit

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ PlaceVariant


## Entrées

- **Collection** (any) — l'ensemble des membres parmi lesquels choisir.
- **Points** (point) — les sites cibles ; un membre atterrit sur chacun.
- **Index** (any) — quel membre apposer (base 0, cyclique) ; un nombre, un champ pour un tirage par site, ou une **liste** (un index par site).
- **Point de base** (point) — l'endroit sur le membre choisi qui atterrit sur chaque site ; par défaut son centroïde.
- **Rotation°** (any) — pivote autour de la base avant le déplacement ; un nombre, un champ de valeurs échantillonné là où la copie atterrit, ou une **liste** (un par copie).
- **Échelle** (any) — redimensionne autour de la base avant le déplacement ; un nombre, un champ de valeurs échantillonné là où la copie atterrit, ou une **liste** (un par copie).

## Sorties

- **Géométrie** (any) — les copies apposées en liste, chacune dans son propre groupe.

## L'entrée Index — un membre ou un tirage par site

**Index** (typé *any*) choisit quel membre de la **Collection** câblée chaque site reçoit :

- **Un nombre** — chaque site appose ce même membre (base 0 ; cyclique, et les négatifs comptent depuis la fin).
- **Un champ Aléatoire « Par point »** — chaque site tire son propre index indépendamment, donc chaque cellule du réseau reçoit une variante différente.
- **Tout autre champ de valeurs** — échantillonné par site, donc un motif spatial choisit le membre.

**Rotation°** et **Échelle** se comportent comme celles de [Placer](node-place) : un nombre s'applique uniformément, un champ de valeurs échantillonne là où chaque copie atterrit.

## Voir aussi

- [Placer](node-place) — la version à forme unique · [RotateVariant](node-rotatevariant) · [MirrorVariant](node-mirrorvariant) · [RotateMirrorVariant](node-rotatemirrorvariant) — la même idée avec rotation et réflexion.
- [Rassembler](node-collect) — construit la Collection · [Aléatoire](node-random) — un membre différent par site via **Index** · [Listes et collections](lists-collections)
