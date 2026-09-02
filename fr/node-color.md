<!-- breadcrumb -->
[Home](Home) › [Entrée](nodes-input) › Couleur

‹ Précédent : [Interrupteur](node-toggle) | Suivant : [Aléatoire](node-random) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-color.png" width="60" alt="Icône du nœud Couleur">&nbsp;&nbsp;&nbsp;Couleur (nœud)</h1>

*Une source de couleur RGBA qui sort la couleur en vecteur.*

<p align="center"><a href="../images/fr/diagrams/node-color.png"><img src="../images/fr/diagrams/node-color.png" width="560" alt="Diagramme du nœud Couleur"></a></p>

Le nœud **Couleur** contient une couleur et la transmet au graphe de nœuds. Son rôle le plus courant est de teinter la géométrie : le connecter à l'entrée **Remplissage** ou **Contour** d'un nœud [Style](node-style), et la géométrie qui passe par là — y compris tout ce qu'un [Aperçu](nodes-display) en aval montre dans la fenêtre de Modélisation — prend cette couleur.

## Le sélecteur de couleur

Double-cliquer sur l'échantillon du nœud pour ouvrir le sélecteur de couleur complet. Chaque commande est liée à la même couleur — déplacer l'une d'elles met les autres à jour pour correspondre.

<p align="center"><a href="../images/fr/diagrams/color-picker.png"><img src="../images/fr/diagrams/color-picker.png" width="380" alt="Le sélecteur du nœud Couleur : une roue teinte-saturation avec un repère, un curseur vertical de luminosité, et un échantillon d'aperçu en direct en haut ; puis les lignes T, S, L, R, V, B et A, chacune avec un curseur de dégradé et un champ numérique ; et un champ Hex avec un bouton Terminé en bas."></a></p>

- **Roue teinte-saturation** — cliquer ou glisser le repère pour définir la couleur. L'**angle** autour de la roue est la **teinte** ; la **distance au centre** est la **saturation** (centre = gris, bord = pleinement saturé).
- **Curseur de luminosité** (la barre verticale à côté de la roue) — sombre en bas, clair en haut. La roue se repeint pour montrer cette tranche de luminosité.
- **Échantillon d'aperçu** — le grand panneau à droite montre la couleur actuelle, transparence comprise.
- **T · S · L** — **Teinte** (0–360°), **Saturation** (0–100 %), **Luminosité** (0–100 %). Chacune a un curseur et un champ numérique où l'on peut saisir une valeur.
- **R · V · B** — les canaux **Rouge**, **Vert** et **Bleu** (0–255) — la même couleur exprimée en primaires écran.
- **A** — l'**Alpha**, l'opacité de 0 (totalement transparent) à 100 % (totalement opaque).
- **Hex** — le code hexadécimal à six chiffres. Le lire, ou en saisir un pour aller directement à une couleur.
- **Terminé** — ferme le sélecteur ; le nœud garde la couleur sur laquelle on l'a laissé.

**Catégorie :** Entrée · **Menu Ajouter :** Entrée ▸ Couleur

## Sorties

- **Couleur** — la couleur choisie, portée comme un vecteur (RGBA) que d'autres nœuds peuvent lire.

> [!TIP]
> Un nœud Couleur ne fait que *contenir* une couleur — c'est le nœud [Style](node-style) qui l'applique à la géométrie. Ajouter un Style avant de Réaliser pour que la couleur soit cuite dans le modèle.
