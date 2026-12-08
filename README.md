# Pharma Quiz — Projet APK (Capacitor)

Ce projet transforme l’application Pharma Quiz en APK Android, compilé automatiquement par GitHub Actions. Vous n’avez rien à installer sur votre ordinateur.

## Contenu

- `www/index.html` : l’application (identique à la version approuvée)
- `capacitor.config.json` et `package.json` : configuration Capacitor
- `resources/icon.png` : icône de l’application
- `.github/workflows/build-apk.yml` : compilation automatique de l’APK

Le dossier `android/` est créé automatiquement par GitHub pendant la compilation.

## Obtenir l’APK

1. Créez un dépôt sur https://github.com (bouton **New repository**), par exemple `pharma-quiz-apk`.
2. Décompressez le ZIP. Envoyez **tout le contenu** dans le dépôt, y compris le dossier caché `.github`. Le plus fiable est d’utiliser GitHub Desktop ou la commande `git`. L’envoi par glisser-déposer dans le navigateur ignore parfois les dossiers cachés : vérifiez que `.github/workflows/build-apk.yml` apparaît bien dans le dépôt.
3. Ouvrez l’onglet **Actions** du dépôt. Si GitHub demande d’activer les workflows, acceptez.
4. La compilation démarre à chaque envoi sur la branche `main`. Vous pouvez aussi la lancer à la main : **Actions → Build Android APK → Run workflow**.
5. Attendez 5 à 10 minutes que la coche verte apparaisse.
6. Ouvrez l’exécution terminée, puis, en bas, dans **Artifacts**, téléchargez **PharmaQuiz-APK**. C’est un ZIP qui contient `app-debug.apk`.

## Installer sur Android

1. Copiez `app-debug.apk` sur le téléphone.
2. Ouvrez-le. Android demandera d’autoriser l’installation depuis cette source : acceptez.
3. Lancez **Pharma Quiz**.

## Remarques

- C’est un APK de test (debug). Il s’installe directement, mais il n’est pas prévu pour le Play Store.
- Les données sont enregistrées dans IndexedDB, dans l’application. Désinstaller l’application ou effacer ses données supprime la bibliothèque.
- Pour modifier l’application, remplacez `www/index.html` et envoyez le changement : un nouvel APK sera compilé.
- Si la compilation échoue, ouvrez l’exécution en rouge dans **Actions**, puis copiez le message de l’étape en erreur pour obtenir de l’aide.
