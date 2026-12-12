# projet_3_melange_2_files
# 🔗 Projet 3 : Fusion et Nettoyage Multi-Sources (Google Ads & Facebook Ads)

## 1. 🎯 Objectif du projet
Ce projet a pour objectif d'apprendre à **combiner plusieurs tableaux** issus de différents fichiers et de plusieurs feuilles (*feuilles Excel*), tout en appliquant des méthodes de nettoyage adaptées à un environnement multi-fichiers.

> **Remarque :** Ce projet utilise deux fichiers :
> - Le premier (`data_googl_clean.xlsx`) est déjà nettoyé depuis le **Projet 1** ; il ne nécessite pas de nouveau nettoyage, mais permet d'apprendre à importer une **feuille spécifique** d'un classeur Excel.
> - Le second (`facebook_ads_data.csv`) nécessite un nettoyage complet avant la fusion.

## 2. 📂 Structure des fichiers
- **Fichiers sources utilisés :** `data_googl_clean.xlsx` et `facebook_ads_data.csv`
- **Fichier à nettoyer :** `facebook_ads_data.csv`
- **Code utilisé pour le nettoyage et la fusion :** `d_analyse_3.ipynb`
- **Fichier final unifié :** `face_googl_ads.xlsx`

## 3. 🛠️ Étapes de réalisation

1. **Téléchargement :** Télécharger les fichiers `data_googl_clean.xlsx` et `facebook_ads_data.csv`.
2. **Importation :** Charger les fichiers dans votre espace de travail (**VS Code** ou **Jupyter Notebook**) :
   - Importer `facebook_ads_data.csv` de façon classique.
   - Importer `data_googl_clean.xlsx` en précisant dans le code le nom de la feuille (*sheet*) **`googl_ads`**.
3. **Traçabilité des sources :** Organiser les données et ajouter une colonne indiquant la source pour chacun des deux tableaux.
4. **Exploration (EDA) :** Explorer le fichier `facebook_ads_data.csv` (*Exploratory Data Analysis*) afin de repérer les erreurs et les éléments à nettoyer.
5. **Nettoyage :** Corriger et nettoyer les données de `facebook_ads_data.csv`.
6. **Harmonisation :** Uniformiser les noms des colonnes entre les deux fichiers.
7. **Alignement des colonnes :** Créer les nouvelles colonnes nécessaires dans `facebook_ads_data.csv` afin que sa structure corresponde à celle de `data_googl_clean.xlsx`.
8. **Gestion des valeurs vides :** Nettoyer les valeurs manquantes générées dans les nouvelles colonnes de `facebook_ads_data.csv`.
9. **Fusion :** Combiner les deux jeux de données en un seul tableau unifié.
10. **Exportation :** Exporter le fichier final fusionné vers **Excel** (`face_googl_ads.xlsx`).
