# examen_manager

Application mobile Flutter pour les enseignants : créer des examens QCM, corriger une copie en la photographiant et suivre les notes et les moyennes.

![Écran d'accueil](docs/screenshots/accueil.png)

## Fonctionnalités

- Création et organisation des examens QCM
- Scan et correction automatique d'une copie à partir d'une photo
- Gestion de la liste des étudiants
- Historique des corrections et calcul des moyennes
- Stockage local des données, utilisable sans connexion internet

## Technologies

- [Flutter](https://flutter.dev) / Dart
- Base de données locale : [SQLite / Hive / autre, à préciser]
- [Bibliothèque de reconnaissance ou de traitement d'image utilisée, si applicable]

## Installation

### Prérequis

- Flutter SDK [version]
- Dart SDK [version]
- Android Studio ou VS Code avec les extensions Flutter
- Un émulateur ou un appareil Android / iOS

### Étapes

```bash
# 1. Cloner le dépôt
git clone https://github.com/[votre-pseudo]/examen_manager.git
cd examen_manager

# 2. Installer les dépendances
flutter pub get

# 3. Lancer l'application
flutter run
```

## Utilisation

1. Créez un examen depuis l'écran **Examens**.
2. Ajoutez les étudiants dans **Étudiants**.
3. Dans **Correction**, prenez en photo la copie d'un étudiant.
4. Vérifiez la note calculée et enregistrez-la.
5. Consultez les résultats dans **Historique**.

## Structure du projet

```
lib/
├── main.dart          # Point d'entrée
├── models/            # Modèles de données (examen, étudiant, copie)
├── screens/           # Écrans de l'application
├── services/          # Base de données et logique de correction
└── widgets/           # Composants réutilisables
```

*Adaptez cette structure à l'organisation réelle de votre dossier `lib/`.*

## Feuille QCM

[Décrivez ici le format attendu : nombre de questions, nombre de choix par question, repères à placer sur la feuille pour que la lecture fonctionne.]

## Limites connues

- [Par exemple : la lecture dépend de la qualité de la photo et de l'éclairage.]
- Le projet est en cours d'amélioration.

## Feuille de route

- [ ] Export des notes en CSV ou PDF
- [ ] Synchronisation entre appareils
- [ ] [Autre amélioration]

## Contribution

Les contributions sont les bienvenues. Ouvrez une *issue* pour signaler un bug ou proposer une idée, puis une *pull request* depuis une branche dédiée.

## Auteur

**Mouhamed Amine Ben Brahim**, étudiant en 3e année Systèmes Embarqués et Mobiles, ISET Charguia

## Licence

[MIT, à choisir selon votre souhait]
