<!-- breadcrumb -->
[Accueil](Home) › Entrée

‹ Précédent : [Vue d'ensemble](node-library) | Suivant : [Curseur](node-slider) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-input.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Nœuds Entrée</h1>

*La catégorie Entrée de la palette de nœuds.*

<p align="center"><a href="../images/fr/diagrams/nodes-input-family.png"><img src="../images/fr/diagrams/nodes-input-family.png" width="100%" alt="Un graphe de nœuds. À gauche, trois nœuds source empilés de haut en bas : un Curseur nommé Rayon (poignée à 60) avec une sortie de nombre, un Interrupteur activé (vrai) avec une sortie booléenne, et un Bouton avec un contrôle de pression et une sortie de déclenchement. Le câble de nombre du Curseur alimente l'entrée Rayon d'un nœud Cercle : centre + rayon ; la sortie région du Cercle alimente la Géométrie de Rotation ; le câble booléen de l'Interrupteur alimente l'entrée Conserver l'original de Rotation ; la sortie de Rotation alimente un Aperçu et un Recensement des croisements ; le câble de déclenchement du Bouton alimente l'entrée Calculer du Recensement des croisements."></a></p>

*Les nœuds d'entrée sont là où les valeurs entrent dans un graphe de nœuds. Chacun produit un type de valeur — un Curseur ou un Nombre donne un **nombre**, un Interrupteur donne un **vrai/faux**, un Bouton donne un **déclencheur** — que vous connectez à une entrée correspondante en aval. Ci-dessus : un Curseur pilote le rayon d'un cercle, un Interrupteur bascule Conserver l'original de Rotation, et un Bouton déclenche Calculer du Recensement des croisements.*

Les ajouter depuis **Entrée** dans le menu des nœuds. Chacun renvoie à sa propre page.

<img src="../images/icons/node-slider.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Curseur](node-slider)** — une source de nombre que vous pouvez brancher dans de nombreuses entrées.

<img src="../images/icons/node-number.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Nombre](node-number)** — une constante numérique ; cliquer sur sa valeur pour en taper une nouvelle.

<img src="../images/icons/node-text.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Texte](node-text)** — une source de chaîne de texte ; double-cliquer pour taper. Alimente les entrées de chaîne comme le Motif de Garder par motif.

<img src="../images/icons/node-toggle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Interrupteur](node-toggle)** — une source vrai/faux ; la connecter à une entrée booléenne comme Conserver l'original.

<img src="../images/icons/node-color.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Couleur](node-color)** — une source de couleur RGBA ; sort la couleur en vecteur.

<img src="../images/icons/node-random.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Aléatoire](node-random)** — un nombre aléatoire à graine, le cousin aléatoire du Curseur.

<img src="../images/icons/node-button.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Bouton](node-button)** — émet une impulsion à la pression ; le connecter à une entrée de déclenchement pour exécuter ce nœud.
