### Introduction

Le projet `Ia-Python` héberge l'intelligence artificielle (IA) développée en Python par l'équipe EsialRobotik pour la Coupe de France de Robotique. Conçue pour s'exécuter sur un Raspberry Pi embarqué, cette IA a pour mission de piloter l'intégralité du robot pendant un match, de la prise de décision stratégique à l'exécution des mouvements et actions.

Grâce à son système de configuration, cette même base de code est capable de piloter aussi bien le robot principal que les robots secondaires (les "Pamis"), chacun ayant ses propres spécificités matérielles et stratégiques.

#### Philosophie du Projet

L'architecture du projet repose sur trois principes fondamentaux pour assurer sa flexibilité, sa robustesse et sa maintenabilité au fil des années :

*   **Approche Modulaire** : Le code est structuré en modules indépendants et spécialisés (managers, actions, API matérielle, etc.). Cette séparation claire des responsabilités simplifie le développement, le débogage et les tests de chaque composant. Elle permet surtout d'étendre facilement les capacités du robot en ajoutant de nouvelles fonctionnalités sans risquer de perturber le système existant.

*   **Pilotage par la Configuration** : Le comportement du robot (séquences d'actions, stratégies, paramètres techniques) n'est pas inscrit dans le code, mais défini dans des fichiers de configuration au format JSON. Cette externalisation permet d'adapter ou de modifier une stratégie, d'ajuster un paramètre ou de configurer un nouveau robot en modifiant simplement un fichier texte, sans toucher au code source de l'IA.

*   **Orientation Tests** : Le projet intègre un puissant script de test (`ia/test.py`) qui permet de valider chaque module de manière unitaire et indépendante. De la communication avec un servomoteur à la validation d'une stratégie complète, ces tests sont essentiels pour garantir la fiabilité de chaque brique logicielle avant de l'intégrer sur le robot.
