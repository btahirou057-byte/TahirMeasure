# TahirMeasure — Mètre ruban

Application Android qui mesure des distances et des ouvertures (portes, fenêtres) en **réalité augmentée**, avec la caméra du téléphone.

## Fonctions

- **Distance** : touchez deux points, l'application affiche la distance en cm et en m.
- **Porte / fenêtre** : touchez le coin bas gauche, le coin haut gauche puis le coin haut droit ; l'application affiche la largeur, la hauteur et la surface (m²).
- Les lignes et les cotes s'affichent directement sur l'image de la caméra.
- **Annuler** retire le dernier point, **Tout effacer** supprime toutes les mesures.

## Téléphone compatible

- Android 7.0 (API 24) ou plus récent.
- Appareil compatible ARCore, avec **Google Play Services for AR** installé (proposé automatiquement par le Play Store).
- Autoriser l'accès à la caméra au premier lancement.

Conseil : bougez lentement le téléphone au début pour que les surfaces (sol, murs) soient détectées ; elles apparaissent en pointillés.

## Télécharger l'APK

Chaque push lance un build automatique (GitHub Actions) :

1. Onglet **Actions** du dépôt, puis le build le plus récent marqué ✅.
2. Section **Artifacts** en bas de page : télécharger **MetreRuban-apk** (fichier .zip).
3. Décompresser, copier le `.apk` sur le téléphone et l'ouvrir pour l'installer.

Les fichiers sont conservés 90 jours. Pour en générer un nouveau : **Actions → Build APK → Run workflow**.

## Compiler soi-même

Prérequis : JDK 17, Gradle 8.7 et le SDK Android (API 34).

```bash
gradle assembleDebug
# APK : app/build/outputs/apk/debug/
```

## Technique

- Kotlin + Jetpack Compose (Material 3)
- [SceneView / ARSceneView](https://github.com/SceneView/sceneview-android) (ARCore + Filament)
- Identifiant de l'application : `com.tahir.measure`
