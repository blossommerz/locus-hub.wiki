<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › RotateVariant

‹ Précédent : [PlaceVariant](node-placevariant) | Suivant : [MirrorVariant](node-mirrorvariant) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotatevariant.png" width="60" alt="Icône du nœud RotateVariant">&nbsp;&nbsp;&nbsp;RotateVariant (nœud)</h1>

*Le jumeau rotationnel de PlaceVariant : à chaque site il appose une rosace rotationnelle dont chaque copie est un membre indépendant d'une Collection, pivotée autour de Base.*

<p align="center"><a href="../images/fr/diagrams/node-rotatevariant.png"><img src="../images/fr/diagrams/node-rotatevariant.png" width="334" alt="Diagramme du nœud RotateVariant"></a></p>

Connecter un champ Aléatoire Par point à Index et chaque pétale à chaque site est un tirage frais (p. ex. une planche p6 où chaque tuile est aléatoire). Angle/Répéter/Conserver l'original façonnent la rosace

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ RotateVariant


## Entrées

- **Collection** (any) — l'ensemble des membres parmi lesquels choisir.
- **Points** (point) — les sites ; une rosace est apposée sur chacun.
- **Point de base** (point) — l'endroit où chaque membre pivote et atterrit ; par défaut son centroïde.
- **Angle°** (any) — degrés par emplacement de rotation ; la copie k se place à k × Angle° (un angle positif tourne dans le sens horaire).
- **Répéter** (number) — combien de copies pivotées par rosace.
- **Conserver l'original** (on/off) — inclut aussi le choix non pivoté à l'emplacement 0.
- **Index** (any) — quel membre chaque emplacement utilise (base 0, cyclique) ; un nombre, un champ par copie, ou une **liste** (un index par copie).

## Sorties

- **Géométrie** (any) — les copies de la rosace sous forme de liste, chacune son propre groupe.

## L'entrée Index — un membre ou un tirage par copie

**Index** (typé *any*) choisit quel membre de la **Collection** est utilisé à chaque copie de la rosace :

- **Un nombre** — chaque copie utilise ce même membre (base 0, cyclique).
- **Un champ Aléatoire « Par point »** — chaque copie tire son propre membre indépendamment, une variante fraîche par site.

## Voir aussi

- [Rotation](node-rotate) — la version à une seule forme · [PlaceVariant](node-placevariant) · [MirrorVariant](node-mirrorvariant) · [RotateMirrorVariant](node-rotatemirrorvariant) — la même idée apposée, réfléchie, ou les deux.
- [Rassembler](node-collect) — construire la Collection · [Aléatoire](node-random) — un membre différent par copie via **Index** · [Listes et collections](lists-collections)
