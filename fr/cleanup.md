<!-- breadcrumb -->
[Home](Home) › Nettoyer

‹ Précédent : [Régions et booléens](regions-booleans) | Suivant : [Souder et coutures](weld-seams) ›

# Modélisation — Édition

<!-- /breadcrumb -->

# Nettoyer

*Supprimez les aiguilles, pointes et éclats que les décalages et les découpes booléennes laissent le long d'un contour.*

Quand vous construisez un motif dense en décalant un motif puis en le découpant sur une bordure, le contour peut accumuler de minuscules défauts — des moustaches fines comme un cheveu, des pointes en aiguille et des éclats d'une aire quasi nulle. Nettoyer les efface pour que la forme se remplisse solidement et s'exporte proprement.

## D'où viennent ces artefacts

Ils ne sont pas dans votre dessin d'origine — ils naissent là où des opérations se rencontrent sous des angles maladroits.

- Un **Décalage arrondi** suivi d'une découpe booléenne presque tangente est le cas classique : à chaque pointe de bande, l'arête décalée dépasse un peu le coin et un court moignon revient sur lui-même. C'est une **aiguille en dépassement**.
- Une jonction où deux arêtes se rencontrent presque, mais pas tout à fait, laisse une **moustache** — un sommet qui dépasse d'un cheveu de la ligne sur laquelle il devrait se trouver.
- Une découpe qui rase une forme jusqu'à l'esquille laisse un **éclat** — un contour au tracé réel mais à l'aire quasi nulle.

Laissés en place, ces défauts créent des barbes visibles, et pire, ils peuvent laisser un contour qui n'est pas tout à fait fermé — ce qui fait qu'un remplissage abandonne complètement la forme au lieu de la remplir. Dans le résultat, cela apparaît comme des écailles ou des bandes qui, tout simplement, ne se remplissent pas — cela vaut donc la peine de nettoyer avant d'exporter.

## Ce que fait Nettoyer

Nettoyer exécute une série de passes sur chaque contour fermé. Vous pouvez activer ou désactiver chacune indépendamment et ajuster sa sensibilité.

- **Souder les points** aimante les sommets de jonction se trouvant dans votre tolérance sur un seul point partagé, en supprimant toute arête qui s'effondre à rien. Les extrémités d'arc sont réajustées autour de leur propre centre et rayon, donc un arc reste un véritable arc.
- **Supprimer les pointes** repère une jonction où les deux arêtes changent de sens — un vrai coin ne revient jamais sur lui-même. Une courte moustache devient un pont droit ; une aiguille en dépassement est recalée sur un coin partagé et le moignon est supprimé, ce qui équarrit le coin.
- **Aire minimale** supprime tout contour fermé dont l'aire réelle (mesurée en tenant compte de ses arcs, pas seulement de ses coins) tombe sous le seuil que vous fixez — c'est ce qui élimine les éclats sans toucher aux bandes fines légitimes.
- **Émousser les pointes** chanfreine une pointe véritablement aiguë en un plat. C'est **désactivé par défaut** et rarement nécessaire — laissez-le désactivé sauf si vous voulez spécifiquement plafonner les pointes aiguës.
- Une dernière passe **referme tout écart résiduel** avec un micro-segment, pour que chaque contour ressorte étanche — ce qui lui permet de se remplir solidement sous n'importe quelle règle de remplissage, pas seulement les simples.

Les passes s'exécutent dans cet ordre, donc une soudure range les jonctions avant que la suppression des pointes ne recale les coins et que Aire minimale n'élimine ce qui reste.

> [!TIP]
> Commencez avec les réglages par défaut — Souder les points, Supprimer les pointes et Aire minimale activés, Émousser les pointes désactivé. Cette combinaison gère le cas décalage-puis-découpe. Ne touchez à la tolérance et aux valeurs d'aire que si un défaut spécifique survit ou qu'un détail légitime est avalé.

> [!CAUTION]
> **À confirmer avec la version**
> Aire minimale supprime des contours entiers, minuscules, par aire — la régler trop haut et vous pouvez perdre de petits éléments de motif que vous vouliez garder. Augmentez-la progressivement et observez ce qui disparaît.

## Une commande apparentée : Fusionner les points coïncidents

Séparée du nettoyage d'artefacts, il existe une commande **Nettoyer : fusionner les points coïncidents** qui consolide en un seul les points superposés, redirigeant tout ce qui les référençait. Elle ignore toute fusion qui casserait une forme (effondrer un segment à longueur nulle, ou fusionner le centre d'un cercle dans le cercle), donc elle est sûre à exécuter sur une construction qui a accumulé des points dupliqués égarés.
