# LAB-8---Threads-AsyncTask-et-Handler
# TP : Programmation Asynchrone dans Android

## Introduction
Ce travail pratique vise à comprendre comment exécuter des traitements longs dans une application Android sans bloquer l’interface utilisateur. Dans les applications mobiles, certaines opérations comme les calculs complexes ou le chargement de ressources peuvent ralentir l’application si elles sont exécutées sur le thread principal. La programmation asynchrone permet d’éviter ce problème en exécutant ces tâches en arrière-plan.

## Objectifs du TP
L’objectif principal de ce TP est de se familiariser avec la gestion des tâches asynchrones dans Android. Il permet également de comprendre le fonctionnement du thread principal, d’apprendre à exécuter des tâches longues dans des threads secondaires et de maintenir une interface utilisateur fluide pendant l’exécution de ces opérations.

## Contexte : UI Thread et Worker Thread
Dans Android, l’interface utilisateur est gérée par un thread principal appelé **UI Thread**. Toutes les interactions avec les composants visuels doivent être effectuées sur ce thread. Les traitements lourds doivent être exécutés dans des **Worker Threads** afin d’éviter de bloquer l’interface et garantir une bonne expérience utilisateur.

## Interface de l’application
L’application développée dans ce TP possède plusieurs boutons permettant de lancer différentes actions. Certains boutons déclenchent des traitements longs tandis que d’autres effectuent des actions rapides afin de vérifier que l’interface reste réactive pendant l’exécution des tâches en arrière-plan.

## Chargement d’une image en arrière-plan
Une des fonctionnalités de l’application consiste à charger une image après un certain délai afin de simuler un traitement long. Ce chargement est réalisé en arrière-plan pour éviter tout blocage de l’interface utilisateur.

## Test de la réactivité de l’interface
Un bouton permet d’afficher un message Toast instantanément. Ce test permet de vérifier que l’interface reste fluide même lorsqu’un traitement long est en cours d’exécution.

## Simulation d’un calcul lourd
L’application inclut également une fonctionnalité simulant un calcul intensif. Ce type d’opération permet d’illustrer l’importance d’exécuter les tâches lourdes en arrière-plan afin de préserver la performance de l’application.

## Suivi de la progression
Pour visualiser l’avancement d’un traitement long, une barre de progression est utilisée. Elle permet à l’utilisateur de voir l’état d’avancement de la tâche et améliore l’expérience utilisateur pendant l’attente.

## Résultats obtenus
Les tests réalisés montrent que l’application reste réactive pendant l’exécution des traitements longs. Les actions rapides continuent de fonctionner normalement, ce qui confirme que les tâches lourdes sont correctement exécutées en arrière-plan.
![](https://github.com/user-attachments/assets/2f95d06f-2b59-402e-8fd9-e7efab098eca)
![](https://github.com/user-attachments/assets/2a1b97d1-183a-4a00-ac0a-5e12b72deed5)
![](https://github.com/user-attachments/assets/cbeefda2-0e1e-4f02-9de6-7ddda3e3c7fb)
![](https://github.com/user-attachments/assets/e4579169-a2fe-4b81-84a3-d1205c328077)

## Conclusion
Ce travail pratique met en évidence l’importance de la programmation asynchrone dans le développement d’applications Android. L’utilisation de threads secondaires et de mécanismes de mise à jour de l’interface permet de maintenir des applications fluides, performantes et agréables à utiliser.
