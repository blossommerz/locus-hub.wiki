<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › Réseau : dirigé

‹ Précédent : [Réseau](node-array) | Suivant : [Placer](node-place) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-array-directed.png" width="60" alt="Icône du nœud Réseau : dirigé">&nbsp;&nbsp;&nbsp;Réseau : dirigé (nœud)</h1>

*Réseau maillé le long de deux vecteurs de base ; Vecteur 1/2 comme segment (a→b) ou pointe de point + point de Base (pointe − base) ; pour les réseaux cisaillés / obliques / hexagonaux ; Redresser (0/1/2) l'empêche de pencher.*

<p align="center"><a href="../images/fr/diagrams/node-array-directed-effect.png"><img src="../images/fr/diagrams/node-array-directed-effect.png" width="540" alt="Effet de Réseau : dirigé : une forme en L pavée le long de deux vecteurs de direction (Vecteur 1 et Vecteur 2) en une grille cisaillée."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-array-directed.png"><img src="../images/fr/diagrams/node-array-directed.png" width="334" alt="Diagramme du nœud Réseau : dirigé"></a></p>

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ Réseau : dirigé


## Entrées

- **Géométrie** (any) — la forme à paver sur le réseau.
- **Nombre X** (number) — nombre de pas le long du Vecteur 1.
- **Nombre Y** (number) — nombre de pas le long du Vecteur 2.
- **Redresser** (pulldown) — garde le bloc rectangulaire malgré des vecteurs cisaillés : **0** désactivé, **1** redresse le Vecteur 1 à travers les colonnes, **2** redresse le Vecteur 2 à travers les rangées. Affiché comme menu déroulant quand non connecté.
- **Vecteur 1** (any) — le premier pas de base ; un segment (a→b), ou une pointe de point associée à Base.
- **Vecteur 2** (any) — le second pas de base ; un segment (a→b), ou une pointe de point associée à Base.
- **Base** (point) — le point depuis lequel un Vecteur donné comme pointe est mesuré (pointe − base).
- **Centre** (on/off) — désactivé (par défaut) fait croître le réseau dans une direction depuis Base ; activé le centre sur Base.
- **Souder** (on/off) — fusionne les copies qui se touchent en régions combinées.
- **Tolérance de soudure** (number) — la tolérance de distance pour la soudure.

## Sorties

- **Géométrie** (any) — le réseau de copies en tant que liste, chaque cellule son propre groupe.

## Vecteur 1 et Vecteur 2 — un segment, ou un point + Base

Chaque vecteur de base est typé *any* et peut être fourni de deux façons natives à la géométrie :

- **Un segment** — son déplacement a→b est le vecteur (direction et longueur intégrées).
- **Un point, associé au point Base du nœud** — le vecteur est *pointe − base*. Un point seul est un *emplacement*, pas un vecteur, donc sans point Base il ne produit rien (il n'y a pas de supposition depuis l'origine).
