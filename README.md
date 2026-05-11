# TD 7 - Corentin ALBERT IMAC1

Je n'ai fait aucun bonus.

## Exercice 2 - Lecture de code et compréhension

### Identifiez où sont définies les structures principales du graphe (WeightedGraph / PositionedGraph) et expliquez brièvement leur rôle et comment elles sont utilisées.

**WeightedGraph** est défini dans `dataStructure/weightedGraph.hpp`. Son rôle est de stocker les noeuds et les arêtes du graphe.

**PositionedGraph** est défini dans `osm/positionedGraph.hpp`. Son rôle est de gérer les positions des noeuds du graphe sur la carte. Il utilise les noeuds de WeightedGraph.

Ensemble, ils représentent le réseau de routes sous forme de graphe.

### Expliquez en quelques lignes le rôle des modules: - extraction OSM, - simplification, - visualisation.

**Extraction OSM** lit un fichier OSM et créé un graphe à partir de celui-ci (noeuds et arêtes).

**Simplification** retire les noeuds superflus du graphe, et regroupe ceux qui peuvent l'être.

**Visualisation** affiche le contenu du graphe sous forme de points et de lignes à partir du positionnedGraph sur un espace 2D. Des méthodes pour afficher le résultat de l'algorithme de Dijkstra sont déjà implémentées. Le module connaît aussi le noeud qu'on a sélectionné, celui sur lequel la souris est, est le plus proche d'un noeud donnée.

### Expliquez ce que vous comprenez des différentes étapes de simplification implémentées (fichier `src/simplification/simplify.cpp`) et les raisons pour lesquelles elles sont utilisées (leur impact sur la structure du graphe, les avantages/inconvénients, etc.).

**remove_degree_two_nodes_by_angle_threshold** récupère les noeuds qui ont plusieurs voisins, récupère le dégré de l'angle formé par les segments reliés par le noeud courant depuis ses voisins avec la fonction `get_degree_two_node_angle`. Si l'angle formé est suffisamment large, alors le noeud courant est supprimé et les deux voisins sont reliés par une ligne droite avec la fonction `replace_node_by_arc`. De cette manière, Les lignes légèrements courbées, donc qui contiennent beaucoup de noeuds pour former la courbe, sont remplacées par des lignes droites avec des noeuds seulement aux extrémités. En revanche, la carte affichée est moins représentative de la réalité.

**keep_only_largest_connected_component** cherche le réseau avec le plus de noeuds connectés, et supprime tous les noeuds qui ne sont pas dans ce réseau. Cela permet d'avoir uniquement des noeuds qui peuvent se rejoindre, ce qui évite à l'algorithme de recherche de chemin de parcourir toutes les routes d'un réseau quand la destination n'est pas atteignable, car pas connectée au même réseau que le départ. Mais cela supprime une partie des adresses d'une carte, cela peut par exemple supprimer toute une île (car pas reliée au continent).

**group_nodes_by_connection_depth_and_proximity** regroupe les noeuds très proches entre eux et qui sont reliés (voisins qu'il trouve grâce à la fonction `get_neigbors_withing_depth`, puis ça cherche la distance). Cela simplifie des endroits commes des ronds-points, en regroupant les intersections de chaque sortie en un seul point qui représente le rond-point. Mais si plusieurs routes / intersections sont très proches géographiquement, mais ne sont en réalité pas la même chose, l'algorithme peut quand même les relier alors que ce n'est pas logique.

**remove_small_ending_edge** supprime les toutes petites impasses. Si un noeud n'a qu'un voisin, et que ce voisin est très proche, alors le noeud est supprimé. De cette manière, certains chemins sans intérêts son supprimés (comme des entrées de chemin, de parking...). Mais il y a un risque de supprimer une adresse importante qui serait juste dans une petite impasse.
