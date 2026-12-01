# ADR 006 · Déployer et restaurer une version de MaintAI

## Contexte

Le poste de déploiement dispose de Docker avec Compose. L’API a besoin du modèle entraîné et le contrôle de dérive utilise le CSV de référence.

## Options étudiées

Construire et entraîner sur le poste exige d’y installer la chaîne de développement. Distribuer une image testée et les fichiers issus du même run permet de préparer chaque version en CI.

## Décision

Pour un tag de version, GitHub Actions entraîne le modèle, exécute les tests et construit l’image. Le job de construction publie l’image dans GHCR. Le job de test fournit l’artefact `maintai-modele`, qui contient `models/` et `data/sensors.csv`.

Sur le poste cible, extraire l’artefact du tag à côté de `compose.yaml`. Renseigner `MAINTAI_IMAGE` et la clé locale dans `.env`, puis lancer `docker compose pull` et `docker compose up -d`. Vérifier la version dans `/docs`, le champ `model_loaded` dans `/health` et une prédiction authentifiée.

## Conséquences

Conserver le tag et l’artefact de chaque version utilisée. Pour revenir en arrière, arrêter les services, restaurer le modèle et le CSV correspondants, remettre le tag précédent dans `.env` et relancer Compose. Cette opération implique une brève interruption et un stockage local par version. Les journaux persistent dans `logs/`.
