# Rapport d'avancement Bêta (19/11)

## Ce qui a été implémenté/réalisé :
- **Interface utilisateur** : 
  - Écran de démarrage (SplashScreen) avec navigation vers l'écran principal (HomeScreen).
  - Interface principale construite en **Jetpack Compose**.
- **Gestion USB** :
  - Détection des périphériques USB avec `UsbManager` et gestion des drivers via `UsbSerialDriver`.
  - Demande d'autorisation USB automatisée si nécessaire.
  - Gestion des événements de branchement et débranchement des périphériques USB.
- **Communication avec le périphérique** :
  - Envoi de commandes via l'USB.
- **Fonctionnalités principales** :
  - Système de macros personnalisables pour l'envoi rapide de commandes.
  - Clavier virtuel 
  - Système de logs complets sur les interactions USB/Bluetooth


## Ce qui reste à faire :
- Résoudre le problème de demande d'autorisation USB dans certains cas spécifiques.
- Tester et valider la navigation conditionnelle entre les écrans en fonction de l'état USB et des permissions.
- Améliorer la gestion des erreurs pour les rendre plus accessibles dans l'interface utilisateur.
- Améliorer la DA pour un rendu graphique mieux pour l'utilisateur :
  - Personnaliser l'apparence de l'accueil.
  - Pouvoir  arranger et personnaliser l'endroit du clavier ou des macros pour plus d'ergonomie.
- Sauvegarder les macros localement pour une utilisation future.
- Finaliser le design de l'application pour une meilleure expérience utilisateur.

---

## Modifications

### Changements majeurs :
- Enfin la communication et l'envoie de données
- Transition vers une interface utilisateur entièrement en **Jetpack Compose**, permettant une expérience moderne et fluide.
- Intégration d'une gestion des permissions USB en conformité avec les exigences des dernières versions d'Android.
- Ajout d'un système de macros personnalisables pour enrichir l'expérience utilisateur.

### Changements mineurs :
- Amélioration des messages d'état affichés sur l'écran de démarrage.
- Personnalisation de l'icône de l'appli

---

## Scénario et questions

### Scénario d'évaluation :
1. L'utilisateur lance l'application et arrive sur l'écran de démarrage (SplashScreen).
2. Il connecte un périphérique USB. L'application détecte automatiquement l'appareil.
3. Si nécessaire, l'utilisateur autorise l'accès au périphérique USB.
4. Une fois connecté, l'utilisateur est redirigé vers l'écran principal (HomeScreen).
5. Sur l'écran principal, l'utilisateur teste :
   - Le clavier virtuel pour envoyer du texte.
   - Les macros pour envoyer des commandes préconfigurées.
6. L'utilisateur débranche et rebranche le périphérique pour vérifier la gestion des événements.

**Durée estimée** : 8 minutes (+/- 1 minute).

---

### Questions pour les testeurs :
1. L'écran de démarrage est-il clair et compréhensible ? Les messages d'état sont-ils utiles ?
2. La demande d'autorisation USB s'affiche-t-elle correctement et sans confusion ?
3. L'écran principal est-il intuitif ? Les fonctionnalités sont-elles faciles à comprendre et à utiliser ?
4. Avez-vous observé des bugs ou des comportements inattendus lors de l'utilisation des fonctionnalités ?
5. Quelles améliorations ou nouvelles fonctionnalités proposeriez-vous ?


