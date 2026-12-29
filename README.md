# Classification des événements météorologiques associés à des dommages matériels élevés

## Présentation du projet

Ce projet est réalisé dans le cadre du cours de Python du Master 1 ISADS.

Il vise à étudier l'utilisation de méthodes de machine learning pour identifier les événements météorologiques associés à des dommages matériels déclarés élevés.

**Problématique :**

Parmi les événements recensés par la NOAA, peut-on identifier ceux associés à des dommages matériels déclarés élevés ?

## Membres du groupe

- Adèle
- Vincent
- Valentine

## Données utilisées

Les données proviennent de la NOAA Storm Events Database, accessible également sur Hugging Face.

- [NOAA Storm Events Database](https://www.ncei.noaa.gov/stormevents/)
- [Dataset Hugging Face](https://huggingface.co/datasets/hydros-ou/ncei-storm-events)

Notre étude porte sur :

- La période 2010-2025.
- Les événements de grêle (Hail).
- Les événements de vents orageux (Thunderstorm Wind).

Après filtrage du périmètre de l'étude, la base contient 435 030 événements météorologiques, avant le nettoyage et la préparation des données.

## Méthodologie

Le projet repose sur une démarche de classification supervisée binaire comprenant :

1. L'exploration et la compréhension des données.
2. Le nettoyage et la construction de la variable cible.
3. La préparation des données et la séparation chronologique des échantillons.
4. La modélisation et l'optimisation des hyperparamètres.
5. L'évaluation des performances et l'analyse des erreurs.
6. L'étude de l'apport prédictif de la magnitude.

Une attention particulière est portée au déséquilibre des classes, à la prévention des fuites d'information et à la séparation des épisodes météorologiques entre les échantillons.

## Organisation du projet

| Notebook | Description |
|---|---|
| 01 - Data Understanding | Exploration et compréhension des données |
| 02 - Data Cleaning | Nettoyage et construction de la variable cible |
| 03 - Data Preparation | Préparation et séparation des données |
| 04 - Modeling | Entraînement et optimisation des modèles |
| 05 - Evaluation | Évaluation sur le test et analyse des erreurs |
| 06 - Experiments | Étude de l'apport de la magnitude |
| 07 - Conclusion | Synthèse, limites et perspectives |

## Modèles étudiés

- Modèle de référence (baseline).
- Régression logistique.
- SVM linéaire.

## Principaux résultats

Les performances suivantes sont obtenues sur l'échantillon de test.

| Modèle | Accuracy | Précision | Rappel | F1-score | Average Precision |
|---|---:|---:|---:|---:|---:|
| Baseline | 0.9233 | 0.0000 | 0.0000 | 0.0000 | 0.0767 |
| Régression logistique | 0.7767 | 0.1149 | 0.2853 | 0.1638 | 0.1125 |
| SVM linéaire | 0.7600 | 0.1125 | 0.3092 | 0.1650 | 0.1123 |

Compte tenu du déséquilibre des classes, nous privilégions la précision, le rappel, le F1-score et l'Average Precision plutôt que l'accuracy seule.

Les deux modèles améliorent la détection des événements associés à des dommages matériels élevés par rapport à la baseline, mais leurs performances restent limitées.

## Expérimentation complémentaire

Une expérimentation réalisée sur l'échantillon de validation permet d'évaluer l'apport de la magnitude.

| Modèle | F1-score sans magnitude | F1-score avec magnitude |
|---|---:|---:|
| Régression logistique | 0.1723 | 0.3080 |
| SVM linéaire | 0.1709 | 0.3056 |

Les résultats montrent une amélioration des performances pour les deux algorithmes.

Toutefois, la disponibilité de la magnitude au début de l'événement n'étant pas garantie, cette expérimentation s'inscrit dans un cadre rétrospectif.

## Environnement technique

Le projet est réalisé en Python à l'aide de Google Colab.

Principales bibliothèques utilisées :

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Hugging Face Datasets
- Joblib
- PyArrow

## Installation et exécution

Les notebooks peuvent être ouverts et exécutés dans Google Colab.

Pour reproduire les résultats :

1. Récupérer les notebooks depuis le dépôt GitHub.
2. Ouvrir les notebooks dans Google Colab.
3. Configurer les chemins de stockage dans Google Drive.
4. Installer les dépendances nécessaires.
5. Exécuter les notebooks dans l'ordre, de 01 à 07.

Les données initiales sont téléchargées depuis Hugging Face. Les fichiers intermédiaires sont générés au cours de l'exécution des notebooks.

## Conclusion

Les résultats montrent qu'il est possible d'identifier une partie des événements météorologiques associés à des dommages matériels élevés.

Cependant, les performances obtenues restent insuffisantes pour une utilisation opérationnelle autonome.

L'enrichissement des données par des informations relatives à l'intensité des phénomènes météorologiques, à l'exposition des biens et à la vulnérabilité des zones touchées constitue une perspective d'amélioration intéressante.
