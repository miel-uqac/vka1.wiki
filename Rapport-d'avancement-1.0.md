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

## Branche Finale et release (main est aussi à jour sur la dernière version stable)
**Étapes d'installation** :
- Télécharger le code source dans Release / Version Stable (1.0)
- Créer un apk de débug sur Android Studio Build -> Build APK(s) (pour éviter les histoires de certification etc.)
- Transférer le fichier sur un appareil compatible
- À l'installation, possibilité d'analyser l'apk avec Play Protect (pas indispensable mais cela peut rassurer...)
- Lancer sur un appareil compatible
- Brancher la carte par l'usb c
- Connecter au bluetooth de Windows (Windows complique les choses parfois, faut relancer le bluetooth du PC et déconnecter reconnecter l'appareil)
- L'application affichera le clavier et les boutons lorsque la carte est connectée, mais aucun texte ne sera reçu en cas de souci au niveau du Bluetooth (voir pilotes bluetooth)
(à préciser, le module est compatible avec les claviers AZERTY et QWERTY, mais certains caractères spéciaux et émojis peuvent mettre en erreur la carte, elle clignotera rouge, alors il suffira de débrancher et rebrancher l'appareil)
- En cas de problème plus avancé, n'hésitez pas à envoyer un message, nous ferons notre possible

## Tests d'utilisabilité
![image](https://github.com/user-attachments/assets/f573d56e-80a9-48d0-b81c-4b40ffe039f6)

- Les participants ont relevé des problèmes avec le clavier lors de la beta, nous avons trouvé une solution dans la version finale
- Les participants ont trouvé des problèmes dans l'envoi d'émojis et certains caractères spéciaux, il s'agit d'un problème encore existant aujourd'hui
- Les participants ont trouvé l'application simple à l'utilisation

Pour terminer, on peut relever que les notes restent entre 2 et 4, ce que nous pourrions attribuer à un intérêt de l'application seule peut-être trop léger. L'ajout de la souris, de macros et autres éléments rendrait l'application plus intéressantes pour les utilisateurs.