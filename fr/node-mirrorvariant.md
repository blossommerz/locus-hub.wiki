<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › MirrorVariant

‹ Précédent : [RotateVariant](node-rotatevariant) | Suivant : [RotateMirrorVariant](node-rotatemirrorvariant) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-mirrorvariant.png" width="60" alt="Icône du nœud MirrorVariant">&nbsp;&nbsp;&nbsp;MirrorVariant (nœud)</h1>

*Le jumeau de réflexion de PlaceVariant : à chaque site une paire réfléchie dont l'original et la réflexion sont chacun un membre indépendant d'une Collection, par rapport à un Axe (Axe A→Axe B).*

<p align="center"><a href="../images/fr/diagrams/node-mirrorvariant.png"><img src="../images/fr/diagrams/node-mirrorvariant.png" width="334" alt="Diagramme du nœud MirrorVariant"></a></p>

Connecter un champ Aléatoire Par point à Index pour un tirage frais par copie ; Conserver l'original garde l'original non réfléchi. Couvre les groupes de réflexion pure (pm/pg/cm)

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ MirrorVariant


## Entrées

- **Collection** (any) — l'ensemble des membres parmi lesquels choisir.
- **Points** (point) — les sites cibles ; une paire réfléchie atterrit sur chacun.
- **Point de base** (point) — l'endroit sur chaque membre qui atterrit sur le site ; par défaut son centroïde.
- **Axe A** (point) — premier point définissant l'axe de réflexion ; le garder par le point de base.
- **Axe B** (point) — second point définissant l'axe de réflexion.
- **Conserver l'original** (on/off) — garde aussi l'original non réfléchi à côté du reflet.
- **Index** (any) — quel membre chaque copie tire (base 0, cyclique) ; un nombre, un champ par copie, ou une **liste** (un index par copie).

## Sorties

- **Géométrie** (any) — les paires reflétées en liste, chaque copie dans son propre groupe.

## L'entrée Index — un membre ou un tirage par copie

**Index** (typé *any*) choisit quel membre de la **Collection** est utilisé pour chacune des deux moitiés de la paire reflétée :

- **Un nombre** — les deux utilisent ce même membre (base 0, cyclique).
- **Un champ Aléatoire « Par point »** — chaque copie tire son propre membre indépendamment.

## Voir aussi

- [Symétrie](node-mirror) — la version à forme unique · [PlaceVariant](node-placevariant) · [RotateVariant](node-rotatevariant) · [RotateMirrorVariant](node-rotatemirrorvariant) — la même idée placée, pivotée, ou les deux.
- [Rassembler](node-collect) — construit la Collection · [Aléatoire](node-random) — un membre différent par copie via **Index** · [Listes et collections](lists-collections)
