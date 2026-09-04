<!-- breadcrumb -->
[Accueil](Home) › Raccourcis clavier

‹ Précédent : [Langue et i18n](internationalization) | Suivant : [Référence des menus](menus) ›

# Référence

<!-- /breadcrumb -->

# Raccourcis clavier

*Les raccourcis clavier pour les fenêtres Modélisation et Nœuds.*

Locus a deux fenêtres — Modélisation (le canevas de dessin) et Nœuds (l'éditeur de graphe de nœuds) — et de nombreux raccourcis sont propres à l'une des deux. Les lettres d'outil et la suppression s'appliquent au dernier panneau cliqué.

> [!NOTE]
> **Sous Windows**, utiliser **Ctrl** partout où les tableaux ci-dessous montrent **⌘**, et **Alt** partout où ils montrent **⌥**. Tout le reste est identique.

> [!CAUTION]
> **À confirmer avec la version**
> Les raccourcis évoluent entre les versions. Les menus de l'application montrent toujours les équivalents clavier actuels à côté de chaque commande — considérer les menus comme la source de vérité si un raccourci ici ne correspond pas.

## Fenêtre de Modélisation

| Raccourci | Action |
|---|---|
| `V` / `P` / `L` / `C` | Changer d'outil (sélectionner, point, ligne, cercle) |
| `Échap` | Annuler l'action en cours, ou désélectionner |
| `Retour` / `Entrée` | Répéter la dernière commande de dessin — survit à Échap. Un clic droit sur le canevas vide fait la même chose. Voir [Répéter la dernière commande](canvas#repeating-the-last-command) |
| `Suppr` / `Retour arrière` | Supprimer la sélection |
| `⌘A` | Tout sélectionner |
| `⌘I` | Sélection inverse |
| `⌘G` | Grouper les objets sélectionnés |
| `⌘⇧G` | Dégrouper le groupe sélectionné |
| `⌘Z` / `⌘⇧Z` | Annuler / Rétablir |
| `⌘N` / `⌘O` | Nouveau / Ouvrir un document |
| `⌘S` / `⌘⇧S` | Enregistrer (en place) / Enregistrer sous… |
| `⌘D` | Dupliquer la sélection en une copie propre et détachée |
| `⌘Y` | Basculer le [mode Schématique](canvas#schematic-mode) — remplissages gris de substitution + limites en trait fin |
| `⌘;` | Afficher / masquer tous les repères |
| `⌘⇧;` | Verrouiller / déverrouiller tous les repères |
| `⌘9` | Zoom pour ajuster — cadrer toute la géométrie dans la vue |
| `⌘0` | Réinitialiser le zoom à 100 % |
| `⌘8` | Zoom pour ajuster la sélection |
| `⌘=` / `⌘-` | Zoom avant / arrière |
| Touches fléchées | Déplacer finement les points libres sélectionnés |
| Maj + flèche | Déplacer dix fois plus loin |
| Maj (en dessinant) | Contraindre la forme en cours de dessin |

> [!NOTE]
> Tout sélectionner et sélection inverse sont suspendus pendant qu'on tape dans un champ de valeur, pour qu'ils ne se déclenchent pas en pleine édition.

> [!NOTE]
> **Remarque Windows :** le zoom pour ajuster se trouvait auparavant sur Ctrl+Maj+0, mais Windows réserve cette combinaison au niveau du système d'exploitation. Il se trouve maintenant sur **Ctrl+9** sur toutes les plateformes, donc il fonctionne toujours.

## Fenêtre de Nœuds

| Raccourci | Action |
|---|---|
| `⌘G` / `⌘⇧G` | Créer / dissoudre un cadre de groupe |
| `⌘U` / `⌘⇧U` | Sélectionner en amont / en aval le long des câbles |
| `⌘L` | Ranger la disposition (réarranger automatiquement le graphe de nœuds) |
| `⌘C` / `⌘V` | Copier / coller des nœuds |
| `⌘A` | Sélectionner tous les nœuds |
| `⌘D` | Dupliquer les nœuds sélectionnés |
| `⌘F` | Trouver un nœud (ouvre la palette de recherche) |
| `⌘Z` / `⌘⇧Z` | Annuler / Rétablir (un historique séparé de celui de Modélisation) |
| `⌘9` | Zoom pour ajuster — cadrer tout le graphe de nœuds |
| `⌘0` | Réinitialiser le zoom à 100 % |
| `⌘=` / `⌘-` | Zoom avant / arrière |
| `Tab` / `⇧Tab` | Avancer / reculer dans les champs de valeur modifiables |
| Alt-clic sur un câble | Ajouter un point de passage pour reformer le câble |

> [!TIP]
> La fenêtre de Nœuds garde son propre historique d'annulation, indépendant de la fenêtre de Modélisation. Annuler dans un panneau ne touche jamais l'autre.

## Puce de touche à l'écran (mode d'enregistrement vidéo)

Activez le **mode d'enregistrement vidéo** dans [Réglages…](preferences#video) et Locus affiche chaque raccourci avec modificateur que vous appuyez — capuchons de touche plus nom de la commande — sous forme de puce près du bas de la fenêtre, pour les captures d'écran vidéo et les tutoriels. C'est une pure superposition : elle n'intercepte jamais la frappe, donc tout ce qui précède fonctionne exactement de la même façon qu'elle soit activée ou non. Voir [Préférences](preferences#video) pour l'interrupteur et l'indicateur de bouton de souris associé.
