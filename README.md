# Tactile — clavier et pavé tactile Bluetooth

Tactile transforme un téléphone Android compatible en clavier AZERTY et pavé tactile Bluetooth pour un ordinateur. L’application permet de choisir un ordinateur jumelé et de lancer la connexion depuis le téléphone.

## Fichiers

- `index.html` : page de présentation et bouton de téléchargement.
- `ClavierBluetooth.apk` : application Android à installer sur le téléphone.
- `Site-Tactile.zip` : page et APK réunis pour partager le site.
- `Sources-Tactile.zip` : projet Android Gradle complet.

La page et l’APK doivent rester dans le même dossier pour que le bouton de téléchargement fonctionne. Ouvrez `index.html` pour la prévisualiser localement, ou publiez ensemble les deux fichiers sur un hébergement statique.

## Installer et connecter

1. Sur Android, téléchargez puis ouvrez `ClavierBluetooth.apk`.
2. Autorisez l’installation si Android le demande.
3. Si l’ancienne version de Tactile est installée, désinstallez-la avant d’installer cette compilation; sa clé de débogage a changé.
4. Ouvrez Tactile et touchez **Jumeler depuis ce téléphone**. Android ouvre les réglages Bluetooth du téléphone; mettez l’ordinateur en mode jumelage, sélectionnez-le sur le téléphone et revenez dans Tactile.
5. Sélectionnez l’ordinateur dans **Appareil cible**, puis touchez **Connecter**. Tactile lance la connexion clavier/souris Bluetooth.
6. Gardez l’application ouverte pendant l’utilisation. Choisissez **Clavier**, **Pavé** ou **Clavier + pavé**.

Dans le mode clavier, touchez le champ **Clavier intégré du téléphone**, saisissez votre texte avec le clavier habituel d’Android, puis touchez **Envoyer le texte à l’ordinateur**. Cette saisie utilise la disposition AZERTY français sur l’ordinateur.

## Compatibilité et limites

- Android 9 ou plus récent et un téléphone dont le fabricant active le profil Bluetooth HID Device.
- L’ordinateur doit avoir Bluetooth. Aucun réseau Wi-Fi n’est utilisé.
- Le téléphone doit d’abord jumeler l’ordinateur depuis ses propres réglages Bluetooth. L’ordinateur doit donc être en mode jumelage et accepter les périphériques clavier Bluetooth.
- La saisie par le clavier intégré envoie les lettres, chiffres, accents français usuels et signes simples avec une disposition AZERTY français; réglez aussi l’ordinateur sur AZERTY.
- L’APK est signé avec la clé de débogage Gradle pour l’installation directe; il n’est pas publié sur Google Play. Android déploie une vérification des développeurs par région; certains appareils peuvent demander le parcours avancé ou ADB pour installer une application non enregistrée.
- L’APK a été compilé, mais n’a pas été essayé sur un téléphone physique dans cet environnement.

## Projet Android

Le projet source se trouve dans `Sources-Tactile.zip`. Il utilise l’API publique Android `BluetoothHidDevice` et ne dépend d’aucun service réseau.
