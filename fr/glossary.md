<!-- breadcrumb -->
[Accueil](Home) › Glossaire

‹ Précédent : [Référence des types de données](data-types)

# Référence

<!-- /breadcrumb -->

# Glossaire

*Définitions en langage simple des termes clés que vous rencontrerez dans Locus.*

Les termes que vous croiserez le plus souvent sur le canevas de modélisation, dans le graphe de nœuds et parmi les outils de motif.

> [!CAUTION]
> **Vérifier avec la build**
> Locus évolue rapidement. Certains de ces termes décrivent des fonctionnalités encore en cours d'affinement — vérifiez le comportement exact par rapport à la version que vous utilisez.

## Termes

- **Associatif** — la façon dont la géométrie de Locus reste connectée à ce qui la définit. Déplacez un point définissant et tout ce qui est construit dessus se met à jour, car la relation est mémorisée plutôt que figée.

- **Cuire** — transformer une géométrie vivante et associative en formes simples et autonomes qui ne se mettent plus à jour quand leurs sources changent. Utile pour figer un résultat.

- **Pont** — le lien entre la fenêtre de Modélisation et la fenêtre des Nœuds. Il transporte les objets du canevas vers le graphe de nœuds, et les résultats matérialisés en sens inverse.

- **Cluster** — un nœud qui empaquette tout un sous-graphe de nœuds à l'intérieur d'un seul nœud, dessiné avec un aspect « pile de feuilles » pour se démarquer. Un moyen de ranger et de réutiliser une partie d'un graphe de nœuds.

- **Construction** — votre design en tant que toile vivante de géométrie liée : les points, courbes et régions sur le canevas, ainsi que les relations qui les rattachent entre eux.

- **Détacher** — séparer un morceau de géométrie de ce qui le définissait, pour qu'il devienne indépendant et cesse de suivre son ancienne source.

- **Champ** — une distribution de valeurs ou de directions dans l'espace à laquelle un motif peut réagir.

- **Domaine fondamental** — la tuile unique d'un motif répétitif. Copiez-la selon un groupe de papier peint et les copies remplissent le plan sans trou ni chevauchement.

- **Point mobile** — un point épinglé sur une courbe pour qu'il glisse le long de cet hôte plutôt que de se déplacer librement. Déposez un point sur un segment, un cercle ou un arc et il s'y attache.

- **Géométrie gérée** — des formes créées pour vous par le pont depuis le graphe de nœuds. Elles sont verrouillées sur le canevas et stylées par leur nœud, pas modifiées à la main.

- **Nœud** — un seul bloc dans le graphe de nœuds des Nœuds. Chaque nœud prend des entrées, fait un travail précis, et transmet des résultats via ses sockets. Voir la [référence des types de données](data-types) pour ce qui circule entre eux.

- **Réaliser** — matérialiser un résultat de nœud en géométrie réelle sur le canevas de modélisation.

- **Référence** — un pointeur vivant vers un objet existant, pour qu'un nœud ou un autre objet puisse l'utiliser sans le copier.

- **Région** — une zone remplie et fermée (par opposition à une courbe ouverte). Voir la [référence des types de données](data-types).

- **Couture** — la ligne où deux tuiles ou pièces d'un motif se rencontrent.

- **Souder** — fusionner des points superposés en un seul, pour que des pièces séparées se joignent proprement. Locus ignore toute fusion qui casserait votre construction.

- **`_rand`** — un marqueur de nom pour les motifs qui utilisent un hasard contrôlé. La variation est contrainte à l'intérieur d'un groupe de papier peint, si bien que le résultat global reste une symétrie répétitive stricte.

- **Groupe de papier peint** — l'une des 17 façons mathématiques dont un motif peut se répéter pour paver un plan. Chaque motif Locus correspond à l'un d'entre eux.
