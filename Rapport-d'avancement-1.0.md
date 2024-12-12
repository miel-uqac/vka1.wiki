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
- **Résolution du bug de clavier qui disparait**
- **Libellé d'aide à la compréhension**
- **Refactoring, optimisation du code** : 
  - Respect des conventions de nommage Java / Kotlin
  - Retrait des TODO inutiles et divers codes en commentaires
  - Migration technique (prise en charge des anciennes et dernières version Android, màj libraries et gradle)
- Tests d'utilisabilité
- Tests unitaires manuels (à chaque ajout)


## Ce qui reste à faire :
- Tests Unitaires à automatiser (avec un coverage à estimer)
- Documentation utilisateur plus avancée (pour faciliter l'installation, obtenir des retours pour les bugs etc.)
- Améliorer la gestion des erreurs pour les rendre plus accessibles dans l'interface utilisateur.
- Améliorer la DA pour un rendu graphique mieux pour l'utilisateur :
  - Pouvoir  arranger et personnaliser l'endroit du clavier ou des macros pour plus d'ergonomie.
- Sauvegarder les macros localement pour une utilisation future.