# Rebonnte

Rebonte est une application iOS développée en Swift permettant de gérer des médicaments et leur historique.  
Le projet suit une architecture MVVM et inclut une pipeline CI/CD pour automatiser les tests unitaires et le build.

## Installation

Ce projet nécessite un compte Firebase pour fonctionner. Comme le fichier `GoogleInfoService.plist` n'est pas inclus dans ce dépôt pour des raisons de sécurité, voici comment configurer le projet :

1. Crée un compte sur [Firebase](https://firebase.google.com/).
2. Crée un nouveau projet et configure une application iOS dans Firebase.
3. Télécharge le fichier `GoogleInfoService.plist` fourni par Firebase.
4. Place ce fichier à la racine de ton projet Xcode.
5. Installe les dépendances du projet (Swift Package Manager).
6. Ouvre le projet dans Xcode et compile-le.

```bash
git clone https://github.com/ton-utilisateur/ton-projet.git
cd ton-projet
# installer les dépendances ici 
```

## Usage

L'application permet de gérer des médicaments.

## Fonctionnalités

* Créer un médicament avec nom, aisle et stock
* Modifier ou supprimer un médicament existant
* Filtrer la liste par nom et/ou trier par nom ou stock

## Architecture

Le projet utilise le pattern **MVVM (Model - View - ViewModel)** afin de garantir :

- une séparation claire des responsabilités
- un code testable
- une meilleure maintenabilité

- 
---

## Tests unitaires

Le projet inclut des **tests unitaires** pour vérifier la logique métier.

Les tests permettent de valider :

- la logique des ViewModels
- le bon fonctionnement des services
- la fiabilité du code lors des modifications

Les tests sont exécutés automatiquement via la pipeline CI/CD.

## CI/CD

Une pipeline CI/CD est configurée avec **GitHub Actions**.

Elle permet automatiquement :

- l'exécution des tests unitaires
- la vérification de la validité du build
- la détection des erreurs avant intégration

La pipeline se déclenche :

- à chaque push
- à chaque pull request

Fichier de configuration :
.github/workflows/ci.yml

## Contribuer

Si quelqu’un veut contribuer :

1. Fork le projet
2. Crée une branche
3. Propose une pull request

