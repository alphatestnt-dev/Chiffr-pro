# ChiffrecoPro Android

Projet Android Studio (wrapper WebView) pour ChiffrecoPro.

- Package Android : `fr.chiffreco.pro`
- Namespace : `fr.chiffrecopro.app`
- SDK compile/target : 36
- Java : 17
- Android Gradle Plugin : 8.13.0
- Gradle : 8.13
- URL chargée par l'application : https://chiffreco-pro.fr/

## Ouvrir dans Android Studio

1. Télécharger l'archive de la branche `catalogue-etendu-vegetaux-fournitures` depuis GitHub et la décompresser.
2. Dans Android Studio, choisir **Open** et sélectionner le dossier `android` (pas le dossier parent du dépôt).
3. Installer les composants SDK 36 si Android Studio le demande.
4. Utiliser un JDK 17 (Settings > Build Tools > Gradle > Gradle JDK).
5. Lancer la synchronisation Gradle.
6. Pour tester : **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Construction automatique

Le workflow GitHub Actions `.github/workflows/android-build.yml` se lance lors d'une modification Android sur `main` ou sur `catalogue-etendu-vegetaux-fournitures`, ou manuellement depuis l'onglet Actions.

Il produit un APK debug et un AAB release non signé, disponibles dans les artefacts du workflow. L'AAB doit être signé avec la clé de publication avant envoi sur Google Play.

## Important : catalogue web

Cette application Android est un wrapper WebView : elle charge l'adresse publique indiquée plus haut. Les changements de catalogue dans les fichiers web de cette branche ne seront visibles dans l'application qu'après déploiement des fichiers web correspondants sur le site. Construire l'APK seul ne publie pas ces changements.
