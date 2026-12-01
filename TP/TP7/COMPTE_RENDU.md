# Compte rendu du TP7 · Intégrer, surveiller et déployer MaintAI

Vérification locale du 1er décembre 2026. Groupe et membres à renseigner par les participants.

## 1. Mise en place

Le projet Python se trouve dans `TP/TP7`. Le workflow est à la racine du dépôt, dans [ci.yml](../../.github/workflows/ci.yml). Le générateur a produit 5 000 relevés. L'entraînement en a utilisé 4 000 et l'évaluation 1 000. Sur ce jeu de test, le modèle atteint un rappel de 0,750 au seuil de 0,3. Le classifieur majoritaire a un rappel nul.

Ruff a validé le code. Résultat de pytest sous Windows avec Python 3.11 : `51 passed, 4 warnings in 31.68s`. Les 50 tests du TP et un test de régression sur les commandes et les chemins de la CI ont réussi.

## 2. Sprint 1 · Intégration continue

Le job `test` installe les dépendances et le paquet, lance Ruff, génère les données, entraîne le modèle, exécute pytest et conserve le modèle et le CSV. Le job `image` dépend de sa réussite. Il construit l'image et la publie uniquement pour les tags de version `v*`. Le YAML exact des deux jobs figure dans le [workflow](../../.github/workflows/ci.yml).

Le dernier run disponible sur `main` avant correction a échoué sur `pip install -r requirements.txt`. Le job de test a duré cinq secondes. Les commandes suivantes, pytest, l'envoi de l'artefact et le job image ont été ignorés. Aucun test Python n'a été exécuté dans ce run. [Journal GitHub Actions](https://github.com/firdaousmoufti/TPs_dev_dep_app_intelligente/actions/runs/46709846694)

Le workflow cherchait les dépendances à la racine et appelait le module inexistant `maintai.generate`. La correction utilise `TP/TP7` pour les commandes, des chemins relatifs à la racine pour le cache et l'artefact, et le module `maintai.dataset` pour produire le CSV.

GitHub découvre les workflows dans `.github/workflows/` à la racine du dépôt. Fusionner une PR rouge ferait entrer sur `main` une version qui a échoué à une vérification ou dont les étapes suivantes restent à valider.

## 3. Sprint 2 · Surveillance

Essai local avec Docker Compose, un journal initialement vide et le CSV d'entraînement de 5 000 relevés. Les deux simulations ont utilisé la clé de l'environnement du conteneur.

| Commande dans le conteneur API | Prédictions | Alertes | Écart de température, en écarts-types | Sortie de drift |
|---|---:|---:|---:|---|
| `python -m maintai.simulate` | 50 | 10 | 0,02 | 0, aucune dérive |
| `python -m maintai.simulate --hotter 15 --seed 2` | 50 de plus | 19 | 0,76 sur les 100 relevés | 1, dérive de température uniquement |

Réponse de `GET /stats` après un appel à `/health` et 100 prédictions.

```json
{"requests":101,"errors":0,"mean_latency_ms":6.0,"by_status":{"200":101}}
```

Extrait du journal du conteneur API.

```text
2026-12-01 18:08:43,670 INFO POST /v1/predict 200 4.5 ms
2026-12-01 18:08:43,676 INFO POST /v1/predict 200 5.2 ms
2026-12-01 18:08:45,711 INFO GET /stats 200 1.3 ms
```

## 4. Sprint 3 · Déploiement

L'image locale `maintai:0.5.0` a été construite. Docker Compose a démarré les services `api` et `ui`. Depuis le poste hôte, `http://127.0.0.1:8000/health` a renvoyé `{"status":"ok","model_loaded":true}`. La sonde Streamlit `http://127.0.0.1:8502/_stcore/health` a répondu `ok`. Le port hôte 8501 était occupé.

Le poste de déploiement a besoin de Docker avec Compose, de la configuration locale et de l'artefact du tag. L'image fournit Python, les bibliothèques et l'application. Un journal neuf contenant uniquement des relevés chauds devrait produire un écart supérieur à 0,76 car les 50 relevés normaux du premier essai diluent le décalage moyen.

| Preuve attendue en conditions de déploiement | État |
|---|---|
| Image publique GHCR issue du run du tag | Publication à confirmer |
| Accès à l'API et à l'interface depuis un second PC | Essai réseau à réaliser |
| Dérive sur le poste distant | Mesure à relever sur ce poste |
| Passage à v0.5.1, retour à v0.5.0 et durée | Manipulation à réaliser et à chronométrer |

## 5. Comparaison des plateformes

| Critère | Chaîne du TP | Kubeflow | Azure Machine Learning |
|---|---|---|---|
| Exécution | Runner GitHub et poste Docker | Cluster Kubernetes | Espace de travail Azure et ressources de calcul |
| Installation et coûts | Docker, dépendances d'entraînement, stockage et minutes CI | Installer les composants et exploiter le cluster | Abonnement, calcul, stockage et services utilisés |
| Suivi | Runs et métriques MLflow | Expériences et exécutions dans Kubeflow Pipelines | Expériences, métriques et intégration MLflow |
| Planification | Workflow déclenché par Git, planification à ajouter | Exécutions récurrentes de pipelines | Jobs et pipelines planifiables |
| Mise en service | Image GHCR et Docker Compose | Service d'inférence sur le cluster, par exemple KServe | Points de terminaison en ligne ou par lots |
| Surveillance | Journaux HTTP, compteurs, contrôle des moyennes | Métriques de services et contrôle de dérive à configurer | Surveillance de modèles et alertes configurables |
| Quand la choisir | Un modèle, un poste, une petite équipe | Plusieurs pipelines et capacité d'exploitation Kubernetes | Besoin de calcul géré, d'accès partagés et de gouvernance Azure |

Pour MaintAI, conserver la chaîne du TP facilite la reproduction sur un poste et suffit au volume testé. Réévaluer ce choix lorsque les entraînements concurrents, la disponibilité attendue ou l'administration de plusieurs équipes dépassent les capacités du poste. [Documentation Kubeflow](https://www.kubeflow.org/docs/components/) · [Documentation Azure ML](https://learn.microsoft.com/en-us/azure/machine-learning/overview-what-is-azure-machine-learning?view=azureml-api-2)

## 6. Décision d'architecture

Le déploiement associe l'image d'un tag à l'artefact du même run. Le retour arrière restaure le tag, le modèle et les données de référence de la version précédente. [ADR 006](../../docs/adr/006-deploiement.md)

## 7. Questions de compréhension

1. La CI vérifie les contrôles programmés sur la révision testée. La disponibilité sur le réseau cible et la qualité des prédictions futures exigent des mesures en exploitation.
2. Le tag désigne explicitement une version à distribuer et permet de retrouver la version précédente.
3. GitHub Actions génère le jeton temporaire `GITHUB_TOKEN`. Le job de publication reçoit la permission `packages: write`.
4. La surveillance du modèle peut signaler une dérive des entrées. Pour établir que les prédictions sont fausses, il faut comparer les alertes aux pannes réellement observées et mesurer, par exemple, le rappel.

## 8. État du rendu Git

Au moment de la consultation, l'API publique du dépôt renvoyait quatre runs en échec sur `main`, aucune pull request et aucun tag. La validation distante des corrections reste à obtenir. Git ignore désormais le CSV imbriqué du projet, les modèles, les logs et le fichier `.env`.

## 9. Points à compléter par le groupe

Renseigner les participants, puis joindre les preuves de la PR, du déploiement sur un autre poste et du retour arrière mesuré.
