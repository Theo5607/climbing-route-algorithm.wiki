17 nov :
test du backtracking sur une voie du cov, l'algo fait des trop gros mouvements
![Screenshot from 2023-11-17 11-22-51](https://github.com/Theo5607/climbing-route-algorithm/assets/34627421/2e261b95-7a57-4985-bdf8-6ba99538e225)
pistes d'amelioration : pondérer + la distance


8 dec :
on essaie de generer des murs / voies avec un algo génétique : 
problème, la fonction qui permet de trouver le chemin optimal en backtracking est en complexité exponentielle et elle est appelée a répétition durant l'algo génétique.
solutions : 

-on ameliore la fonction chemin_optimal en backtracking pour qu'elle ait un complexité polynomiale (graph pour limiter les branches a explorer)

-on utilise les versions précédentes, peut etre moins justes mais plus rapides (dijkstra, glouton) pour générer le mur mais on garde le backtracking pour trouver un chemin une fois que la voie final est générée.

-on trouve une autre manière de trouver le chemin optimal

-on utilise une autre fonction d'évaluation d'un mur sans forcement calculer la difficulté du chemin optimal


8 decembre apres midi:
abandon du backtracking original trop raciste a reparer -> theo se lance sur le backtracking avec le graph:
 backtracking avec les 2 mains (et les pieds...) plus optimisé car on ne cherche pas les branches de prises inateniables
matthias cook la generation de voie avec l'algo genetique

15 decembre :
la partie fusion de l'algo genetique pose probleme
pour generer des voies implementatition d'une fonction qui cree une voie ou les prises sont ni trop eloignées ni trop proches.
Autre idée a implementer plus tard : on crée une "courbe" qui défini la direction générale de la voie, ensuite on place des prises le long de cette courbe.
Il ne reste que la partie backtracking pour les graphes à faire, la génération du graphe est terminée. Reste à améliorer l'heuristique en fonction de l'angle afin de distinguer les poids en fonction de la main droite ou de la main gauche.


12/01
idée : on modélise une position sur le mur par un 4 uplet contenant les prises sur lesquels sont chaque membre (None si le membre est dans le vide), on crée un graphe (n⁴ sommets où n es le nb de prises) de ces positions et on applique dijsktra entre la position de départ et celle d'arrivée. entre chaque position l'arete est pondéré par la difficulté du mouvement.
pour diminuer la complexité : émonder le graphe(enlever des sommets et des aretes infaisables), appliquer a*, calculer la diff d'un move si possible en O(1), définir de prises que de pieds/ que de mains.
la difficulté finale correspond à la moyenne/mediane des difficultés des mouvements ou la diff maximale
voir MODEL-BASED ROUTE PLANNING AND DIFFICULTY ESTIMATION OF
INDOOR BOULDERING PROBLEMS
