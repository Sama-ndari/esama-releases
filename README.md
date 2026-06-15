# Esama - Releases APK

Distribution directe des APK pour les utilisateurs hors Play Store.

## Comment publier une release

1. Build l'APK :
   ```bash
   cd /path/to/smart-boutique-manager
   flutter build apk --release
   ```

2. Creer une release sur ce repo :
   - Aller dans **Releases** > **Draft a new release**
   - Tag : `v1.0.X` (meme version que `pubspec.yaml`)
   - Titre : `Esama v1.0.X`
   - Joindre le fichier `build/app/outputs/flutter-apk/app-release.apk`
   - Publier

3. Mettre a jour le Gist `e_sama_config.json` :
   ```json
   {
     "latest_version": "1.0.X",
     "update_url": "https://github.com/Sama-ndari/esama-releases/releases/download/v1.0.X/app-release.apk",
     "forced_update": false
   }
   ```

## Lien avec l'app

L'app Esama verifie `e_sama_config.json` au demarrage. Si une nouvelle version existe, un dialog propose le telechargement via `update_url`.

## Structure du Gist

| Champ | Description |
|-------|-------------|
| `latest_version` | Version la plus recente disponible |
| `update_url` | Lien direct vers l'APK sur GitHub Releases |
| `forced_update` | `true` = ecran bloquant, `false` = dialog optionnel |
