# Étude de cas : Product Owner

Ce projet présente une étude de cas que j'ai réalisée sur le pilotage d'un projet logiciel industriel : un système connecté de contrôle optique de composants horlogers. Elle porte sur l'architecture de la solution, l'organisation du développement et la gestion de situations problématiques en cours de projet. Elle met en avant mes compétences dans le product ownership et la gestion de projet.

La consigne de départ est reprise ci-dessous.

## Contexte

Un groupe horloger développe pour les manufactures de ce groupe un système connecté de contrôle optique de composants horlogers combinant matériel et logiciel.

**L'architecture du système comprend :**

- **Hardware :** Posage ergonomique équipé de moteurs de positionnement, capteurs de position et caméra.
- **Couche Basse (Firmware C++) :** Contrôleur temps réel pilotant les actionneurs et la synchronisation optique.
- **Couche Métier (Python) :** API locale exécutant les algorithmes de vérification et le traitement d'image. Cette API expose un modèle de machine learning préalablement entraîné.
- **Interface Opérateur (IHM Web / Tactile) :** Application guidant pas-à-pas l'opérateur dans le contrôle.
- **Connectivité :** Synchronisation via APIs avec les systèmes centraux du Groupe pour les résultats de mesure.

L'intégration mécanique et hardware ainsi que le développement front/back sont sous-traités.

Le modèle de machine learning et le firmware sont réalisés en interne.

## Missions

### 1. Vous devez piloter le développement de l'interface opérateur

- **a.** Proposer une architecture complète de la solution.
- **b.** Comment organisez-vous ce développement ? Quels sont les points d'attention ?

### 2. 5 situations problématiques se présentent

- **a.** Chaque livraison de code par le sous-traitant corrige un bug mais en génère deux autres.
- **b.** Au bout de 3 essais en production, on remarque que l'IHM tactile a une latence de 3 à 4 secondes à chaque contrôle. Le partenaire logiciel rejette la faute sur l'API centrale du Groupe.
- **c.** Un directeur d'une manufacture refuse de valider la solution tant que le temps de cycle n'est pas divisé par deux et exige des fonctionnalités supplémentaires non prévues au périmètre initial.
- **d.** Une maison souhaite utiliser son propre modèle pour le contrôle.
- **e.** Nous n'avons plus la compétence firmware au sein de l'équipe, celui-ci doit être sous-traité rapidement.

**Que faites-vous dans ces 5 cas ?**