# 🎵 Analyse de Données - Projet Chinook (Modern Data Stack)

Ce projet consiste en un pipeline complet de traitement de données (ETL) utilisant **PySpark**, **Pandas** et **SQLite** pour nettoyer, enrichir et analyser les données de la base de données musicale "Chinook".

## 🚀 Points Clés du Projet
* **Nettoyage Critique** : Identification et suppression d'une ligne corrompue (ID 412 - Delhi) injectée par erreur dans les données sources.
* **Normalisation** : Passage des noms/prénoms en `Initcap` pour une meilleure qualité de présentation.
* **Enrichissement** : Création de segments d'âge (Young, Adult, Senior) via des fonctions Spark.
* **Multi-Format** : Export des rapports finaux en **CSV** (lisibilité), **Parquet** (performance) et **SQL** (persistance).

## 📁 Structure des Fichiers
| Fichier | Description |
| :--- | :--- |
| `Analyse_Chinook.ipynb` | Notebook principal contenant tout le code de transformation. |
| `customers_cleaned.csv` | Liste des 59 clients après nettoyage et normalisation. |
| `final_customers_with_age.csv` | Données clients enrichies avec les tranches d'âge. |
| `chinook_analysis.db` | Base SQLite contenant les tables de rapports finalisées. |
| `revenue_report.parquet` | Rapport de revenus par pays au format optimisé Parquet. |
| `playlist_report.csv` | Détails des playlists avec MediaType et revenus. |

## 📊 Visualisations
Le projet inclut trois analyses graphiques clés :
1.  **Genres les plus populaires** par segment client.
2.  **Top 5 des pays** générant le plus de revenus (corrigé après suppression des données Delhi).
3.  **Top 10 des ventes de titres** (Track Analysis).

## 🛠️ Installation et Utilisation
Pour exécuter ce projet localement sur VS Code :
1. Cloner le dépôt : `git clone <ton-lien-git>`
2. Installer les dépendances : `pip install pyspark pandas matplotlib`
3. Ouvrir le notebook et exécuter les cellules.