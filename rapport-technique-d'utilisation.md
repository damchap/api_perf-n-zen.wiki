# rapport technique d'utilisation

## Table des matières

- [Introduction](#introduction)
- [Description de la Technologie](#description-de-la-technologie)
- [Présentation de l'application](#présentation-de-lapplication)
- [Utilisation de l'application](#utilisation-de-lapplication)
  - [Login](#login)
  - [Home](#home)
  - [Questionnaire](#questionnaire)
  - [Statistique](#statistique)
- [Conclusion](#conclusion)
- [Références](#références)


## Introduction

Ce document est un rapport technique d'utilisation du projet de perf'n zen. Il a pour but de présenter les différentes fonctionnalités de l'application et de décrire les différentes étapes de son utilisation.

## Description de la Technologie

le projet de perf'n zen est une application mobile développée en `react native`. React Native est un framework d'applications mobiles open source créé par Facebook. Il est utilisé pour développer des applications pour Android, iOS en permettant aux développeurs d'utiliser React avec les fonctionnalités natives de ces plateformes. 

Ce projet utilise également une `API REST` développée en `NodeJS`. Node.js est une plateforme logicielle libre et événementielle en JavaScript orientée vers les applications réseau qui doivent pouvoir monter en charge.

## Présentation de l'application

L'application est composée de plusieur parties principales :

- La partie "Login" qui permet de se connecter à l'application.
- La partie "Home" qui permet de visualiser les questionnaires disponibles et de les lancer.
- La partie "Questionnaire" qui permet de répondre aux questions du questionnaire.
- La partie "Statistique" qui permet de visualiser les statistiques des questionnaires.

## Utilisation de l'application

### Login

La partie "Login" permet de se connecter à l'application. Pour cela, il faut renseigner son identifiant et son mot de passe puis cliquer sur le bouton "Se connecter".

![Login](./images/Connexion.png)

### Home

> partie accessible uniquement pour les utilisateurs connectés

Cette partie permet de visualiser les questionnaires disponibles et de les lancer. Pour cela, il faut cliquer sur le bouton "Lancer" du questionnaire
ci il y a un questionnaire de disponible.

![Home](./images/Accueil.png)

### Questionnaire

> partie accessible uniquement pour les utilisateurs connectés

Cette partie permet de répondre aux questions du questionnaire. Pour cela, vous pouvez sectionner votre reponse et cliquer sur le bouton "Valider". Vous pouvez également cliquer sur le bouton "Precedent" pour revenir à la question précédente.

![Questionnaire](./images/Questionnaire.png)

### Statistique

> partie accessible uniquement pour les utilisateurs connectés et administrateurs

Cette partie permet de visualiser les statistiques des questionnaires. Pour cela, il faut cliquer sur le bouton "Statistique" du questionnaire

![Statistique](./images/Analyse-cercle.png)

## Conclusion

Ce document a permis de présenter les différentes fonctionnalités de l'application et de décrire les différentes étapes de son utilisation.

## Références

- [React Native](https://reactnative.dev/)
- [NodeJS](https://nodejs.org/en/)
