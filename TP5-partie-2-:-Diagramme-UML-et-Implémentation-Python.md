# But du travail
Ce tp est basé sur la modélisation UML et l'implémentation en Python, voici ce qu'il faut faire :
1. Créer des diagrammes UML sur 3 situation spécifiques.
2. implémentation des diagrammes UML en Python.
3. Tester les codes Python
4. Faire une vidéo démonstration et explicative du code

# les diagramme UML des différentes situations

1. **Animaux** : 

Les animaux sont soit des herbivores, soit des carnivores. On trouve par exemple des
lapins, des moutons, des lions, ...
Un animal est composé dʼune tête, dʼun corps, et de membres.
Chaque animal possède un habitat.

![Untitled diagram-2025-01-02-113933](https://github.com/user-attachments/assets/63f37f52-27c6-4e77-b3a2-67a79b87ec86)


le code qui a permit de créer le diagramme UML se trouve [ici](https://github.com/seignif/TP5/blob/main/animalUML.py)

2. **Classe** : 

Une classe est définie par un professeur et ses élèves (max. 30). Le professeur et ses
élèves ont tous un dossier personnel dans lʼécole reprenant leur état civil et leurs
coordonnées

![classe](https://github.com/user-attachments/assets/8e9a3436-6d3a-41cf-bde6-d8a8473c3763)


le code qui a permit de créer le diagramme UML se trouve [ici](https://github.com/seignif/TP5/blob/main/classeUML.py)

3. **Email** : 

Un email est composé dʼun titre (facultatif), dʼun texte (facultatif), dʼun expéditeur (adresse
email), dʼune destination (adresse email), et éventuellement, dʼun ou plusieurs fichiers
joints

![Email](https://github.com/user-attachments/assets/3316985c-4bf6-4125-bfc6-4084c70a8e78)


le code qui a permit de créer le diagramme UML se trouve [ici](https://github.com/seignif/TP5/blob/main/EmailUML.py)

# Implémentation Python
1. [animal.py](https://github.com/seignif/TP5/blob/main/animal.py) : Represente la structure des animaux avec leur relations

2. [classe.py](https://github.com/seignif/TP5/blob/main/classe.py) : modéliser une classe avec ses élèves et son professeur et chaque élève et professeur ont un dossiers respectifs.

3. [Email.py](https://github.com/seignif/TP5/blob/main/Email.py) : Représente un email avec ses fichiers joints

# Test
Chaque fichier contient des tests permettant de valider les relations et comportements implémentés.
Tests des différents situations :

* Création d'instances pour les classes principales.
* Validation des relations entre les classes (composition, association, héritage, agrégation).
* Gestion des cas particuliers, tels que l'ajout ou la suppression d'éléments.

# Vidéo explicative

Vous pouvez retrouver la vidéo explicative [ici](https://github.com/seignif/TP5/blob/main/videotp5.mkv)

# Conclusion
Ce projet a permis de consolider la maîtrise des concepts de modélisation UML et leur implémentation en Python. Les tests ont validé la cohérence des implémentations avec les diagrammes UML.