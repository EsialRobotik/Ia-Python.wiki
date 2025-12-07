# Introduction

Le projet `Ia-Python` héberge l'intelligence artificielle (IA) développée en Python par l'équipe EsialRobotik pour la Coupe de France de Robotique. Conçue pour s'exécuter sur un Raspberry Pi embarqué, cette IA a pour mission de piloter l'intégralité du robot pendant un match, de la prise de décision stratégique à l'exécution des mouvements et actions.

Grâce à son système de configuration, cette même base de code est capable de piloter aussi bien le robot principal que les robots secondaires (les "Pamis"), chacun ayant ses propres spécificités matérielles et stratégiques.

# Philosophie du Projet

L'architecture du projet repose sur trois principes fondamentaux pour assurer sa flexibilité, sa robustesse et sa maintenabilité au fil des années :

*   **Approche Modulaire** : Le code est structuré en modules indépendants et spécialisés (managers, actions, API matérielle, etc.). Cette séparation claire des responsabilités simplifie le développement, le débogage et les tests de chaque composant. Elle permet surtout d'étendre facilement les capacités du robot en ajoutant de nouvelles fonctionnalités sans risquer de perturber le système existant.

*   **Pilotage par la Configuration** : Le comportement du robot (séquences d'actions, stratégies, paramètres techniques) n'est pas inscrit dans le code, mais défini dans des fichiers de configuration au format JSON. Cette externalisation permet d'adapter ou de modifier une stratégie, d'ajuster un paramètre ou de configurer un nouveau robot en modifiant simplement un fichier texte, sans toucher au code source de l'IA.

*   **Orientation Tests** : Le projet intègre un puissant script de test (`ia/test.py`) qui permet de valider chaque module de manière unitaire et indépendante. De la communication avec un servomoteur à la validation d'une stratégie complète, ces tests sont essentiels pour garantir la fiabilité de chaque brique logicielle avant de l'intégrer sur le robot.

# Architecture Générale

L'organisation du projet est pensée pour séparer clairement les différentes responsabilités logicielles. Chaque répertoire à la racine a un rôle bien défini.

*   **Le Cœur de l'IA (`ia/`)**
    Le répertoire `ia/` contient toute la logique de l'intelligence artificielle qui s'exécute sur le Raspberry Pi du robot. C'est le cerveau du robot, responsable de la prise de décision, de la gestion des mouvements et de l'exécution des actions pendant un match.

*   **La Configuration (`config/`)**
    Ce répertoire est la clé de la flexibilité du projet. Il contient des fichiers de configuration au format JSON qui décrivent le comportement du robot, ses actions, ses stratégies et ses paramètres techniques. L'arborescence suit une logique `config/ANNEE/ROBOT/` (par exemple, `config/2025/princess/`), ce qui permet d'adapter l'IA aux spécificités du règlement de l'année et aux caractéristiques matérielles de chaque robot, sans jamais modifier le code source.

*   **Le Serveur de Communication (`server/`)**
    Le répertoire `server/` contient un serveur dont le rôle est multiple : il permet aux différents robots d'échanger des informations entre eux, centralise les logs de chaque machine pour éviter les problèmes de synchronisation et permet à un simulateur de suivre en temps réel l'état des robots.

*   **La Définition de Stratégie (`strategy/`)**
    Ce répertoire contient le code qui permet de décrire de manière simple les objectifs du robot (positions à atteindre, séquences d'actions, calcul des points). Ce code abstrait ensuite cette logique pour générer les fichiers de stratégie au format JSON qui seront utilisés par l'IA.

*   **Les Tests (`ia/test.py`)**
    Le fichier `ia/test.py` est un script de test polyvalent qui permet de valider unitairement et indépendamment chaque composant matériel ou logiciel du robot. De la vérification d'un servomoteur au test d'une séquence d'actions complexe, ce script est fondamental pour assurer la fiabilité du robot avant un match.


