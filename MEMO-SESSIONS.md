# 📌 Mémo sessions Vibe Code

> Dernière mise à jour : décembre 2026

Mémo persistant pour les sessions Vibe Code : ce fichier survit aux conversations et permet à une
nouvelle session de reprendre le travail en cours.

## 🔧 Repo `Ir-remote` — correctif appliqué ✅

**Problème (résolu)** : la branche `vibe/copy-workflows-9f5903` (PR #1) avait copié les 9 workflows de
`Calculator` sans les renommer. Les artefacts/releases portaient le nom « Calculator » au lieu de
« Ir-remote ».

**Correctif appliqué le 6 décembre 2026** (commit `39d5334` poussé dans la PR #1) :
build-apk.yml, release-apk.yml et backup-apk.yml utilisent désormais des noms d'artefacts, fichiers
de release et titre de release « Ir-remote ». Aucun workflow ne référence plus « Calculator ».

- `build-apk.yml` : artefacts `calculator-debug-apk` / `calculator-release-apk` → `ir-remote-debug-apk` / `ir-remote-release-apk`
- `release-apk.yml` : `Calculator-$TAG.apk/.zip/.tar.gz` → `Ir-remote-$TAG.*`, motif `Calculator-*` → `Ir-remote-*`, artefact `calculator-build-*` → `ir-remote-build-*`, titre de release `--title "Calculator $TAG"` → `--title "Ir-remote $TAG"`
- `backup-apk.yml` : `backups/Calculator-debug-$date_tag.apk` → `backups/Ir-remote-debug-$date_tag.apk`

Commande utilisée :
```bash
sed -i 's/Calculator-/Ir-remote-/g; s/calculator-/ir-remote-/g; s/--title "Calculator \$TAG"/--title "Ir-remote $TAG"/' \
  .github/workflows/build-apk.yml .github/workflows/release-apk.yml .github/workflows/backup-apk.yml
```

⚠️ Ne pas remplacer le lien `github.com/Marc-NUNES-FR/Calculator` s'il apparaît dans un commentaire.

Reste à faire côté PR #1 : merger après revue et vérifier le premier run des workflows renommés.

## 🔑 Secrets à créer (interface GitHub, par repo)

| Secret | Valeur | Repos concernés |
|---|---|---|
| `SIGNING_KEYSTORE_BASE64` | keystore `.jks` en base64 (`base64 -w0 keystore.jks`) | tous les repos avec build APK |
| `SIGNING_KEY_ALIAS` | alias de la clé dans le keystore (convention : nom de l'app) | idem |
| `SIGNING_KEYSTORE_PASSWORD` | mot de passe du keystore | idem |
| `SIGNING_KEY_PASSWORD` | même valeur que `SIGNING_KEYSTORE_PASSWORD` | idem |
| `CROWDIN_PERSONAL_TOKEN` | token API Crowdin | **Marc-Camera (manquant, confirmé)**, Games, Launcher |

Les 4 secrets `SIGNING_*` sont identiques d'un repo à l'autre (même clé) — envisager des
**Organization secrets** pour les hériter partout.

## 📂 Périmètre des sessions

Chaque session Vibe Code est figée sur la liste des repos configurés au démarrage du projet.
Les repos créés après (ex. `Ir-remote`, `Ir-remote_database`) ne sont pas accessibles en écriture
par les anciennes sessions : ajouter les repos à la config du projet puis relancer la conversation.
