<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Garder par aire

‹ Précédent : [Séparer par type](node-separate-by-type) | Suivant : [Garder un sur N](node-filter-by-index) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1>Garder par aire (nœud)</h1>
<!-- icon pending: ../images/icons/node-filter-by-area.png — Blossom to design + upload -->

*Garde ou rejette les régions fermées selon leur aire. Les points et les courbes ouvertes passent toujours dans Gardés.*

<p align="center"><a href="../images/fr/diagrams/node-filter-by-area-effect.png"><img src="../images/fr/diagrams/node-filter-by-area-effect.png" width="500" alt="Quatre régions de tailles différentes ; les deux de taille moyenne sont gardées en accent, celles trop petites et trop grandes sont grisées."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-filter-by-area.png"><img src="../images/fr/diagrams/node-filter-by-area.png" width="334" alt="Diagramme du nœud Garder par aire"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Garder par aire


Achemine chaque région fermée vers **Gardés** ou **Rejetés** selon son aire. Régler un **Min** pour rejeter les éclats, un **Max** pour rejeter les grosses pièces, ou les deux pour garder une bande. **Aire max à 0** signifie pas de limite supérieure. Les points isolés et les courbes ouvertes ne sont pas des aires, ils tombent donc toujours dans Gardés.

Min et Max sont modifiables directement sur la face du nœud — double-cliquer et saisir, aucune connexion nécessaire.

## Entrées

- **Géométrie** (any) — la géométrie à filtrer par aire de région.
- **Aire min** (number, modifiable — par défaut 0) — la plus petite aire à garder, en **mm²**.
- **Aire max** (number, modifiable — par défaut 0 ; 0 = pas de limite supérieure) — la plus grande aire à garder, en **mm²**.

## Sorties

- **Gardés** (any) — les régions dans la plage, plus tous les points et courbes ouvertes
- **Rejetés** (region) — les régions hors plage
