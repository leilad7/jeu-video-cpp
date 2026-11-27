# jeu-video-cpp
Développement from scratch d’un moteur orienté objet : gestion des  collisions, intégration d’une bibliothèque de sprites
## Fonctionnalités

Avec CineBox, il est possible de :

- Consulter des films et des séries

- Noter les médias et consulter leur moyenne

- Rédiger des critiques

- Créer ses propres listes et y ajouter ou supprimer des médias

- Suivre d'autres utilisateurs et consulter leurs listes

 Sauvegarder ses données

## Organisation du projet

Le code est réparti en plusieurs packages :

- modeles : les classes qui représentent les données de l'application

- vues : les différentes interfaces graphiques réalisées avec Java Swing

- controleurs : les classes qui gèrent les actions de l'utilisateur

Nous avons notamment utilisé le patron Observer pour mettre à jour certaines parties de l'interface lorsque les données changent

Technologies utilisées

Visual Paradigm

Java

Java Swing

Git / GitLab


## Tests

Des tests unitaires permettent de vérifier le fonctionnement de plusieurs fonctionnalités, notamment la gestion des films, des séries, des listes et des abonnements

## Lancer le projet

- Cloner le dépôt Git

- Ouvrir le projet dans un IDE compatible avec Java.

- Configurer le JDK nécessaire.

- Lancer la classe principale.

## Lancer tests unitaires

- Vérifier que le dossier test est bien ajouté au projet. Si ce n'est pas le cas, l'ajouter

- Activer les assertions Java : aller dans Run > Run Configurations > Arguments

- Dans VM Arguments, ajouter : -ea

- Lancer les tests en ouvrant une classe de test(ex : MediaTest.java) puis Run

## Projet réalisé en équipe dans le cadre d'une SAE 
