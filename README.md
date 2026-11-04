# Vaultwarden pour Windows (compilation automatique)

Ce dépôt compile chaque nouvelle version **officielle** de [dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden)
pour Windows (x64), avec GitHub Actions, et la publie dans les *Releases* avec son empreinte SHA-256.

- La compilation se lance seule chaque jour ; elle ne fait rien s'il n'y a pas de nouvelle version.
- Pour forcer une version : *Actions* > *Compiler Vaultwarden pour Windows* > *Run workflow*.
- Le Lanceur Vaultwarden télécharge ce build et vérifie son empreinte avant de l'installer.

Ce dépôt ne contient aucun secret.
