<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › RotateMirrorVariant

‹ Précédent : [MirrorVariant](node-mirrorvariant) | Suivant : [Déformation polaire](node-polar-warp) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotatemirrorvariant.png" width="60" alt="Icône du nœud RotateMirrorVariant">&nbsp;&nbsp;&nbsp;RotateMirrorVariant (nœud)</h1>

*Le jumeau diédral : à chaque site, une rosace rotationnelle réfléchie (kaléidoscope) dont chaque copie est un membre indépendant d'une Collection — chaque emplacement de rotation reçoit la tuile ET sa réflexion.*

<p align="center"><a href="../images/fr/diagrams/node-rotatemirrorvariant.png"><img src="../images/fr/diagrams/node-rotatemirrorvariant.png" width="334" alt="Diagramme du nœud RotateMirrorVariant"></a></p>

Connecter un champ Aléatoire Par point à Index pour un tirage frais par copie. Répéter 1/2/3/5 donne les groupes D2/D3/D4/D6 (pmm…cmm / p3m / p4m / p6m)

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ RotateMirrorVariant


## Entrées

- **Collection** (any) — l'ensemble des membres parmi lesquels choisir.
- **Points** (point) — les sites ; une rosace réfléchie est apposée sur chacun.
- **Point de base** (point) — l'endroit où chaque membre se réfléchit, pivote et atterrit ; par défaut son centroïde.
- **Angle°** (any) — degrés par emplacement de rotation ; la copie k se place à k × Angle° (un angle positif tourne dans le sens horaire).
- **Répéter** (number) — emplacements de rotation par rosace ; 1/2/3/5 donne D2/D3/D4/D6.
- **Conserver l'original** (on/off) — inclut aussi l'emplacement non pivoté à 0.
- **Axe A** (point) — premier point définissant l'axe de réflexion ; le garder à la base.
- **Axe B** (point) — second point définissant l'axe de réflexion.
- **Index** (any) — quel membre chaque copie utilise (base 0, cyclique) ; un nombre, un champ par copie, ou une **liste** (un index par copie).

## Sorties

- **Géométrie** (any) — les copies de la rosace réfléchie sous forme de liste, chacune son propre groupe.

## L'entrée Index — un membre ou un tirage par copie

**Index** (typé *any*) choisit quel membre de la **Collection** est utilisé à chaque copie de la rosace kaléidoscopique :

- **Un nombre** — chaque copie utilise ce même membre (base 0, cyclique).
- **Un champ Aléatoire « Par point »** — chaque copie tire son propre membre indépendamment.

## Voir aussi

- [PlaceVariant](node-placevariant) · [RotateVariant](node-rotatevariant) · [MirrorVariant](node-mirrorvariant) — les variantes plus simples ; celle-ci combine rotation et réflexion en une rosace diédrale.
- [Rassembler](node-collect) — construire la Collection · [Aléatoire](node-random) — un membre différent par copie via **Index** · [Listes et collections](lists-collections)
