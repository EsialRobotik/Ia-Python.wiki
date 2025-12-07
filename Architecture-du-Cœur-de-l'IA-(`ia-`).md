# Architecture du Cœur de l'IA (`ia/`)

Le répertoire `ia/` est le véritable cerveau du robot. Il contient toute la logique qui s'exécute sur le Raspberry Pi embarqué et qui est responsable de l'autonomie du robot pendant un match. Son architecture est conçue pour être modulaire, chaque sous-répertoire ayant une responsabilité claire.

## Les `Managers` (`ia/manager/`)**
Les managers sont les chefs d'orchestre de l'IA. Chaque manager est spécialisé dans une tâche de haut niveau :
    *   `StrategyManager` : Interprète la stratégie en cours et décide du prochain objectif à atteindre.
    *   `MovementManager` : Gère les déplacements du robot en faisant appel à l'asservissement et au pathfinding.
    *   `ActionManager` : Exécute les séquences d'actions complexes (manipulation d'objets, activation d'actuateurs).
    *   `DetectionManager` : Gère les informations provenant des capteurs de détection d'obstacles.

## Les `Actions` (`ia/actions/`)**
Ce répertoire définit toutes les actions atomiques que le robot peut réaliser. Une action peut être aussi simple que "attendre une seconde" (`action_wait.py`) ou plus complexe comme "actionner un servomoteur". Ces actions sont ensuite assemblées par le `ActionManager` pour réaliser les objectifs définis dans la stratégie.

## L'`API` Matérielle (`ia/api/`)**
    L'API est la couche de communication de bas niveau qui fait le pont entre le code de l'IA et les composants matériels du robot. Chaque module de ce répertoire est dédié à un périphérique spécifique : communication avec les servomoteurs AX-12, lecture de la tirette de démarrage, gestion de l'afficheur, etc. Cette abstraction permet au reste du code de manipuler le matériel sans se soucier des détails d'implémentation du protocole de communication.

## L'Asservissement et le `Pathfinding` (`ia/asservissement/` et `ia/pathfinding/`)**
Ces deux répertoires sont au cœur du contrôle des mouvements du robot.
    *   `asservissement` : Contient la logique de contrôle en boucle fermée de la position et de l'orientation du robot. Il reçoit des consignes de déplacement (avancer, tourner) et les traduit en commandes pour les moteurs des roues.
    *   `pathfinding` : Calcule la trajectoire optimale pour que le robot atteigne une destination en évitant les obstacles (autres robots, éléments de jeu). Le projet utilise notamment un algorithme A* pour cette tâche.
