<!-- breadcrumb -->
[Home](Home) › Exportation DXF

‹ Précédent : [Exportation SVG](export-svg) | Suivant : [Importer des visuels](import) ›

# Enregistrement, exportation et fichiers

<!-- /breadcrumb -->

# Exportation DXF

*Exporter le design en DXF pour la CAO, la FAO et l'échange entre machines.*

DXF est le format d'échange courant pour les outils de CAO et de FAO, et pour de nombreux contrôleurs de machine. Locus peut exporter la sélection en DXF selon deux variantes, pour qu'on puisse s'adapter au logiciel ou à la machine de l'autre côté.

## Comment exporter

Sélectionner ce qu'on veut, puis choisir **Fichier ▸ Exporter ▸ DXF** et choisir une variante. Comme pour le SVG, seuls les objets sélectionnés sont exportés, et le fichier est écrit directement sur le disque — un panneau d'enregistrement natif dans l'application de bureau (Finder sur macOS, Explorateur de fichiers sous Windows), ou un téléchargement direct dans le navigateur. L'export est en millimètres.

## Les deux variantes

- **R12** — la variante la plus ancienne et la plus largement compatible. La choisir pour une compatibilité maximale avec les logiciels de CAO/FAO et les contrôleurs de machine plus anciens. Les tracés courbes (ellipses et courbes de Bézier) traversent sous forme de contours multi-points fins plutôt que de vraies courbes.
- **R2000** — une variante plus récente qui garde les courbes **exactes** : les ellipses restent des ellipses et les courbes de Bézier restent de vraies splines. La choisir quand l'outil en aval comprend le DXF moderne et qu'on veut la géométrie la plus lisse possible.

> [!TIP]
> En cas de doute sur ce qu'accepte la machine réceptrice, commencer par **R12** — c'est le choix sûr et universel. Passer à **R2000** quand il faut que les courbes restent mathématiquement exactes et qu'on sait que l'autre côté le prend en charge.

## Les calques traversent

Le nom du groupe de niveau supérieur de chaque objet devient son **calque** dans le fichier DXF. Organiser le travail en groupes nommés avant l'export donne un fichier propre et calqué du côté CAO/FAO — aucune étape supplémentaire nécessaire.

## Groupes, couleur et couverture

Les groupes s'exportent en **blocs** DXF à l'intérieur de leur calque, donc le fichier garde la hiérarchie construite. Chaque entité porte sa propre **couleur**, et les valeurs angulaires utilisent un vrai glyphe de degré. Comme pour le SVG, les **points** et les **cotes** traversent aussi — pas seulement les formes fermées.

**Les cotes** s'exportent en géométrie cuite — lignes de rappel, ligne de cote, texte de valeur et têtes de flèche remplies — le tout placé sur un calque dédié **`Annotations`**, pour que la machine puisse ignorer ce calque pendant la découpe. Les têtes de flèche sont de vraies formes remplies (pas des marqueurs), à l'image de l'export SVG ; une ligne de cote en pointillés s'aplatit en trait plein dans le DXF (la forme que lisent LightBurn et Illustrator), donc garder les pointillés pour le SVG si besoin.

## Quand choisir DXF plutôt que SVG

- Le logiciel de CAO ou de FAO attend du DXF (beaucoup le font).
- La machine ou l'outil de CAO lit le DXF mais pas le SVG.
- On veut la géométrie organisée sur des calques nommés pour une chaîne d'outils en aval.

Pour la plupart des usages et pour remettre l'œuvre à des outils d'illustration, [SVG](export-svg) est généralement plus simple. Les deux sortent exacts et en millimètres — le choix dépend de ce que préfère l'autre programme.

> [!NOTE]
> On peut aussi exporter directement la géométrie d'un seul nœud : clic droit sur un nœud et choisir **Exporter comme… ▸ DXF (polyligne)** ou **DXF (spline)**, sans d'abord le réaliser sur le dessin.

## Export SVG/DXF noir en trait fin

Le réglage **Export SVG/DXF noir en trait fin** dans les Réglages s'applique au DXF comme au SVG : activé, chaque entité exportée sort en une seule ligne noire fine sans remplissage ni épaisseur — la forme qu'attend une découpeuse ou un traceur. Voir [Export SVG/DXF noir en trait fin](export-svg#hairline-black-export).

## Voir aussi

- [Exportation SVG](export-svg)
- [Importer des visuels](import)
