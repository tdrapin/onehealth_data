# 📊 Documentation Complète des Fichiers - OneHealth Data

## 📋 Vue d'ensemble du projet

Ce dépôt contient le code et les données pour l'article scientifique :
**"Predictiveness and Drivers of Highly Pathogenic Avian Influenza Outbreaks in Europe"**

Les auteurs sont: Michael Rogo Opata, Andrea Lavarello-Schettini, Jan C. Semenza, et Joacim Rocklöv

Le projet contient **3 modèles XGBoost** entraînés pour prédire les foyers de grippe aviaire hautement pathogène (HPAI) en Europe, avec des données spatialisées couvrant la période 2006-2023.

---

## 📁 Structure des Répertoires

### 1️⃣ **model1_sorted_data/** - Modèle 1 (Densité de volailles)
Contient le premier modèle prédictif basé sur les variables climatiques et la densité de volailles.

#### Fichiers CSV:
- **m1train_poultry_filled.csv** (37,560 lignes)
  - **Type**: Données d'entraînement
  - **Contenu**: Données régionales à l'échelle annuelle (2006-2023)
  - **Colonnes principales**:
    - `Region`: Code de région (ex: AL011)
    - `Year`: Année (numérique)
    - `label`: Variable cible binaire (0=pas de foyer HPAI, 1=foyer détecté)
    - `poultry_density`: Densité de volailles (nombre d'individus par km²)
    - Températures par trimestre: `max_temp_q1-q4`, `min_temp_q1-q4`, `mean_temp_q1-q4`
    - Précipitations: `total_rain_q1-q4`
    - Variables socio-démographiques: `Pop_total`, `GDP_Annual`, démographie par sexe/âge
    - Indices de végétation: `ndvi_q1-q4`, `ndwi_q1-q4`, `lai_hv_q1-q2`, `lai_lv_q1-q2`
    - Variables bioclimatiques WorldClim: `bio1` à `bio19`
    - Mouvements d'animaux: `Loading`, `Unloading` (avec valeurs -999 pour données manquantes)
  - **Usage**: Entraînement du modèle 1

- **m1test_poultry_filled.csv** (1,202 lignes)
  - **Type**: Données de test
  - **Contenu**: Même structure que les données d'entraînement
  - **Période**: Années plus récentes pour évaluation du modèle
  - **Usage**: Validation et évaluation des performances du modèle 1

#### Fichiers JSON:
- **model1_params.json**
  - **Type**: Hyperparamètres du modèle XGBoost
  - **Contenu clé**:
    - `learning_rate`: 0.0996 (vitesse d'apprentissage)
    - `num_boost_round`: 191.59 (nombre de rounds de boosting)
    - `max_depth`: 4 (profondeur maximale des arbres)
    - `gamma`: 6.14e-05 (coefficient de régularisation)
    - `subsample`: 0.733 (fraction d'observations utilisées par arbre)
    - `reg_alpha`: 1.55e-05 (régularisation L1)
    - `reg_lambda`: 0.00289 (régularisation L2)
    - `colsample_bytree`: 0.734 (fraction de colonnes utilisées)
    - `n_estimators`: 443 (nombre d'estimateurs)
    - `scale_pos_weight`: 3.68 (poids pour classe positive - déséquilibre)
    - `tree_method`: "gpu_hist" (utilise GPU pour entraînement)
    - `objective`: "binary:logistic" (régression logistique binaire)
    - `eval_metrics`: "logloss" (métrique d'évaluation)

- **model1xgb_poltry.json**
  - **Type**: Modèle sérialisé XGBoost
  - **Contenu**: Structure vide (fichier peut-être corrompu ou non sauvegardé correctement)
  - **Usage**: Fichier d'enregistrement du modèle (format booster)

#### Fichiers Python:
- **m1model_xgb.py** (147 lignes)
  - **Type**: Script d'entraînement et évaluation du modèle 1
  - **Langue**: Python
  - **Dépendances**: pandas, numpy, xgboost, sklearn, matplotlib
  - **Contenu principal**:
    - Chargement des données CSV (train/test)
    - Extraction des features et labels (colonnes 3+)
    - Conversion en matrices XGBoost (DMatrix) avec valeur manquante = -999
    - Création ensemble validation sur année 2021
    - Calcul du ratio de déséquilibre de classe
    - Paramètres de base: gbtree, binary:logistic, GPU acceleration
    - Hyperparamètres d'optimisation (learning_rate: 0.0996, max_depth: 4, etc.)
    - Cross-validation et évaluation de la précision
  - **Sorties**: Modèle entraîné, métriques de performance

- **remove_empty_rows.py** (petit utilitaire)
  - **Type**: Script de préparation des données
  - **Contenu**: Charge Excel → supprime lignes avec valeurs manquantes → sauvegarde CSV
  - **Usage**: Nettoyage pré-modélisation

---

### 2️⃣ **model2_sorted_data/** - Modèle 2 (Modèle avancé avec espèces d'oiseaux)
Contient le deuxième modèle qui intègre les interactions avec la densité de volailles et les espèces d'oiseaux.

#### Fichiers CSV:
- **m2test_poultry_filled.csv** (même structure que m1test)
  - **Type**: Données de test
  - **Contenu**: Variables de base similaires au modèle 1

- **poultry_density_high_shap.csv** (4,130 lignes)
  - **Type**: Résultats d'analyse SHAP
  - **Contenu spécifique**:
    - Inclut colonnes supplémentaires pour **espèces d'oiseaux** sauvages:
      - `HPAI_LPAI`: Classification grippe (hautement pathogène vs faiblement pathogène)
      - `species`, `subtype`: Détails virologiques
    - **Espèces oiseaux** (plus de 100 espèces/genres):
      - Anatidae: Anas platyrhynchos, Cygnus olor, Netta rufina, etc.
      - Laridae: Larus ridibundus, Larus argentatus, Larus marinus, etc.
      - Pelecanidae: Pelecanus crispus, Pelecanus onocrotalus, etc.
      - Accipitriformes: Haliaeetus albicilla, Aquila chrysaetos, etc.
      - Autres familles: Strigidae, Phasianidae, Columbidae, Falconidae, etc.
    - **SHAP values**: Chaque espèce a une colonne indiquant l'impact prédictif
  - **Usage**: Analyse des contributions variables (SHAP) pour comprendre l'importance de chaque espèce

#### Fichiers XLSX:
- **m2train_poultry_file.xlsx**
  - **Type**: Données d'entraînement en format Excel
  - **Contenu**: Même structure que m2test_poultry_filled.csv
  - **Format**: Binaire Excel (ne peut pas être lu directement en texte)
  - **Usage**: Entraînement du modèle 2

#### Fichiers JSON:
- **model2xgb_with_poultry.json**
  - **Type**: Modèle sérialisé XGBoost
  - **Contenu**: Structure du modèle 2 (fichier vide/corrompu)
  - **Caractéristiques**: Intègre variables de densité de volailles ET espèces d'oiseaux

#### Fichiers Python:
- **m2model_xgb.py** (143 lignes)
  - **Type**: Script d'entraînement et évaluation du modèle 2
  - **Langue**: Python
  - **Dépendances**: pandas, numpy, xgboost, sklearn, matplotlib, optuna
  - **Contenu spécifique**:
    - Chargement train depuis Excel (m2train_poultry_file.xlsx)
    - Chargement test depuis CSV
    - Utilise optuna pour optimisation des hyperparamètres
    - Extraction features à partir colonne 3+
    - Création DMatrix avec feature_names pour traçabilité
    - Validation sur données 2021
    - **Hyperparamètres**:
      - learning_rate: 0.0981
      - max_depth: 2 (moins profond que modèle 1)
      - num_boost_round: 281.77
      - reg_alpha: 0.228 (plus de régularisation L1)
      - colsample_bytree: 0.851
    - Cross-validation avec early stopping (550 rounds)
    - Évaluation multi-fold (5-fold CV)
  - **Sorties**: Modèle 2 entraîné, métriques

---

### 3️⃣ **model3_sorted_data/** - Modèle 3 (Modèle complet)
Contient le troisième modèle avec l'ensemble complet des variables.

#### Fichiers XLSX:
- **m3train_poultry_file.xlsx**
  - **Type**: Données d'entraînement du modèle 3
  - **Contenu**: Ensemble complet de variables

- **m3test_poultry_file.xlsx**
  - **Type**: Données de test du modèle 3
  - **Contenu**: Même structure complète

#### Fichiers JSON:
- **modelxgb1.json**
  - **Type**: Modèle sérialisé XGBoost
  - **Contenu**: Fichier vide/corrompu

#### Fichiers Booster:
- **modelxgb1.model**
  - **Type**: Modèle compilé XGBoost
  - **Taille**: Fichier binaire d'entraînement
  - **Contenu**: Structure complète avec arbre de décision
  - **Format**: Structure détaillée d'arbres de régression/classification avec:
    - Conditions de split (ex: `min_temp_q3 < 11.16`)
    - Gains d'information (gain=10958.84)
    - Couverture (observations par nœud)
    - Poids de feuilles (prédictions)

#### Fichiers Python:
- **m3modelxgb.py** (154 lignes)
  - **Type**: Script d'entraînement et évaluation du modèle 3 (complet)
  - **Langue**: Python
  - **Dépendances**: pandas, numpy, xgboost, sklearn, matplotlib, optuna
  - **Contenu spécifique**:
    - Chargement train ET test depuis Excel (m3train_poultry_file.xlsx, m3test_poultry_file.xlsx)
    - Extraction features à partir colonne 6+ (plus décalée que modèles 1 et 2)
    - Labels à partir colonne 5
    - Création DMatrix avec feature_names
    - Validation sur données 2021
    - **Hyperparamètres complets**:
      - learning_rate: 0.0988
      - max_depth: 5 (plus profond)
      - num_boost_round: 198.86
      - gamma: 1.56e-08 (très petit)
      - subsample: 0.657
      - reg_alpha: 7.46e-06
      - reg_lambda: 8.07e-08
      - colsample_bytree: 0.910 (ratio colonne plus élevé)
      - n_estimators: 446
      - scale_pos_weight: 8.126 (déséquilibre plus important)
    - max_delta_step: 1 (gradient clipping)
  - **Sorties**: Modèle 3 complet entraîné, métriques de performance

---

### 4️⃣ **review/** - Répertoires d'analyse et validation

#### 4.1 **review/spatial_cv/** - Cross-validation spatiale

- **whole_2006_2023_data.csv** (51,295 lignes)
  - **Type**: Données complètes fusion
  - **Contenu**: Toutes les observations 2006-2023 pour validation spatiale
  - **Structure**: Identique aux autres CSV principaux
  - **Usage**: Validation spatiale du modèle 2

- **model2xgb_out_of_sample.json**
  - **Type**: Résultats de validation
  - **Contenu**: Métriques out-of-sample du modèle 2 avec CV spatiale
  - **Fichier vide/corrompu**

- **m2_out_of_sample.txt** (fichier texte court)
  - **Type**: Rapport texte de résultats
  - **Contenu**: `error=0.192124` (taux d'erreur de validation croisée)
  - **Métrique**: Mesure de performance out-of-sample
  - **Interprétation**: Erreur de 19.2% sur données non vues en CV spatiale

- **old_data_params.txt** (50 lignes)
  - **Type**: Historique de paramètres (JSON formaté)
  - **Contenu**: Anciens hyperparamètres testés:
    - `learning_rate`: 0.098 (vs 0.0996 modèle 1)
    - `max_depth`: 2 (moins que modèle 1)
    - `num_boost_round`: 281.77
    - `reg_alpha`: 0.228 (régularisation L1 plus forte)
    - `colsample_bytree`: 0.851
    - `min_child_weight`: 3
    - `max_delta_step`: 1
  - **Usage**: Archivage version antérieure, comparaison paramètres

- **cross-validation_autocorr.py** (131 lignes)
  - **Type**: Script d'analyse de validation spatiale
  - **Langue**: Python
  - **Dépendances**: sklearn.model_selection.GroupKFold, pandas, numpy, xgboost, matplotlib
  - **Contenu principal**:
    - Split train/test: 80%/20% (41034/10261 observations)
    - Chargement whole_2006_2023_data.csv
    - Création DMatrix avec feature_names
    - Groupes basés sur colonnes "Region"
    - Validation croisée **spatiale** par GroupKFold:
      - Permet valider généralisation géographique
      - Évite chevauchement régions dans train/test
    - Hyperparamètres du modèle 2:
      - learning_rate: 0.0981
      - max_depth: 2
      - Tous les autres paramètres comme old_data_params.txt
    - CV avec 5 folds, early stopping 550 rounds
    - Métriques: logloss, accuracy
  - **Sorties**: Résultats CV spatiale, validation autocorrélation

#### 4.2 **review/unseen_data/** - Validation sur données externes

- **whole_2006_2023_data.csv**
  - **Type**: Données test externes
  - **Contenu**: Même structure, utilisées pour test généralisation

- **model2xgb_out_of_sample.json**
  - **Type**: Résultats sur données non vues
  - **Contenu**: Vide/corrompu

- **m2_out_of_sample.txt**
  - **Type**: Rapport résultats
  - **Contenu**: Métriques de validation externe

- **m2_unseen_data.py** (125 lignes)
  - **Type**: Script de validation externe/test généralisation
  - **Langue**: Python
  - **Dépendances**: pandas, numpy, xgboost, sklearn, matplotlib
  - **Contenu principal**:
    - Split 80%/20%: 41034 train / 10261 test
    - Chargement whole_2006_2023_data.csv
    - Extraction features et labels
    - Création DMatrix avec feature_names
    - **Hyperparamètres du modèle 2**:
      - learning_rate: 0.0981
      - max_depth: 2
      - gamma: 3.89e-05
      - subsample: 0.734
      - reg_alpha: 0.228
      - reg_lambda: 1.69e-07
      - colsample_bytree: 0.851
      - min_child_weight: 3
      - n_estimators: 473
    - Cross-validation 5-fold
    - Early stopping après 550 rounds sans amélioration
    - Métrique: logloss
    - **Remarque**: GPU acceleration commenté (utilise CPU)
  - **Sorties**: Métriques test, évaluation généralisation externe

#### 4.3 **review/weighted_model/** - Modèle pondéré (avec équilibrage de classe)

- **whole_2006_2023_data_weight.csv** (données pondérées)
  - **Type**: Données avec poids d'observation
  - **Contenu**: Même structure avec colonne `weight` ajoutée
  - **Traitement des poids**: 
    - Clipping minimum (epsilon=1e-6)
    - Transformation racine carrée: `sqrt(weight)` pour compresser la plage
    - Alternative testée: `log1p(weight)`
  - **Usage**: Entraînement du modèle avec pondération pour déséquilibre

- **model2xgb_out_of_sample.json**
  - **Type**: Résultats du modèle pondéré
  - **Contenu**: Vide/corrompu

- **m2_out_of_sample.txt**
  - **Type**: Rapport résultats
  - **Contenu**: Métriques du modèle pondéré

- **weighted_model.py** (142 lignes)
  - **Type**: Script d'entraînement avec pondération de classe
  - **Langue**: Python
  - **Dépendances**: sklearn.model_selection.GroupKFold, pandas, numpy, xgboost, matplotlib
  - **Contenu spécifique**:
    - Chargement whole_2006_2023_data_weight.csv
    - Split 80%/20%: 41034 train / 10261 test
    - **Gestion des poids**:
      - Extraction colonne `weight`
      - Clipping: `weight.clip(lower=1e-6)` (évite zéro)
      - Transformation: `sqrt(weight)` (comprime la variance)
      - Passe des poids au DMatrix: `xgb.DMatrix(..., weight=weights, ...)`
    - Validation spatiale par GroupKFold (régions)
    - **Hyperparamètres du modèle 2**:
      - Tous les paramètres comme dans cross-validation_autocorr.py
      - learning_rate: 0.0981
      - max_depth: 2
      - GPU acceleration activé
    - CV 5-fold avec early stopping 550 rounds
    - Métrique logloss
  - **Sorties**: Modèle pondéré, métriques CV spatiale pondérée
  - **Objectif**: Mieux gérer déséquilibre de classe (ratio ~1:3.68)

---

## � Fichiers Racine (root)

### analysis.ipynb
- **Type**: Jupyter Notebook interactif
- **État**: Aucune cellule exécutée (kernelstate vierge)
- **Contenu**: 33 cellules (mix code Python et Markdown)
- **Structure détaillée**:
  
  **Cellules de chargement/préparation**:
  - Importation libraires: pandas, numpy, xgboost, matplotlib, sklearn
  - Chargement données multi-modèles
  - Affichage statuts et diagnostics
  
  **Cellules de visualisation**:
  - Affichage images d'entraînement (JPEG)
  - Graphiques PNG intégrés:
    - SHAP beeswarm plots (3 modèles)
    - SHAP categorical plots (3 modèles)
    - CV plots (cross-validation curves)
    - Dépendance variables (bio15, bio2)
    - Interactions densité volailles
    - Régions prédites
    - Impact positif densité
  
  **Cellules d'analyse**:
  - Analyse exploratory (EDA) sur données
  - Statistiques descriptives
  - Comparaison entre modèles
  - Visualisations de performance
  
  **Cellules de code**:
  - 26 cellules de code Python
  - 7 cellules Markdown (titres/sections)
  
- **Sorties attendues**:
  - Plots SHAP pour interprétabilité
  - Courbes de validation croisée
  - Matrices de confusion
  - Comparaisons de performance
  
- **Usage**: Notebook exploratoire pour présentation résultats et analyse des modèles

### README.md
- **Type**: Markdown
- **Contenu**: Introduction du projet et références bibliographiques
- **Sections**:
  - Titre article: "Predictiveness and Drivers of Highly Pathogenic Avian Influenza Outbreaks in Europe"
  - Auteurs avec affiliations académiques
  - Institutions: Heidelberg Institute of Global Health, Heidelberg University, etc.
  - Contact: joacim.rockloev@iwr.uni-heidelberg.de
- **Usage**: Documentation frontale du projet

---

## �️ Fichiers Graphiques/Images de Visualisation

### Images SHAP (Interprétabilité des modèles):

**Modèle 1**:
- **model1_beeswarm_shap.png**
  - **Type**: Visualisation SHAP
  - **Contenu**: Graphique "beeswarm" montrant l'impact de chaque variable
  - **Interprétation**: Chaque point = une observation, couleur = valeur variable, position X = impact SHAP
  - **Usage**: Comprendre contribution relative des variables au modèle 1

- **model1_shapCat.png**
  - **Type**: Visualisation SHAP par catégories
  - **Contenu**: Distribution des impacts SHAP par variable
  - **Usage**: Analyse catégorique des contributions variables

**Modèle 2**:
- **model2_beeswarm_shap.png**
  - Type: Visualisation SHAP beeswarm (modèle 2)
  
- **model2_shapCat.png**
  - Type: Visualisation SHAP catégories (modèle 2)

**Modèle 3**:
- **model3_beeswarm_shap.png**
  - Type: Visualisation SHAP beeswarm (modèle 3)
  
- **model3_shapCat.png**
  - Type: Visualisation SHAP catégories (modèle 3)

### Images de Validation Croisée:

- **xgb_cv_plot.png**
  - **Type**: Courbe de cross-validation du modèle 1
  - **Contenu**: Évolution du logloss (train vs test) selon nombre de boosting rounds
  - **Usage**: Déterminer overfitting, convergence modèle

- **model2_cv_plot.png**
  - **Type**: Courbe de CV du modèle 2
  - **Contenu**: Même structure, pour modèle 2
  - **Remarque**: Probablement avec early stopping visible

- **unscaled_xgb_cv_plot.png**
  - **Type**: Courbe CV du modèle 3 sans normalisation
  - **Contenu**: CV plot brut (avant scaling)

### Images d'Analyse des Variables:

- **mdel2_dependence_bio15.png** (typo: "mdel")
  - **Type**: Dépendance partielle/SHAP pour variable bio15
  - **Variable**: bio15 = Precipitation Seasonality (coefficient variation)
  - **Contenu**: Comment prédiction change avec bio15
  - **Usage**: Comprendre relation bio15 ↔ prédictions HPAI

- **mdel2_dependence_bio2.png**
  - **Type**: Dépendance partielle/SHAP pour variable bio2
  - **Variable**: bio2 = Mean Diurnal Range (variation temp jour/nuit)
  - **Contenu**: Impact température diurne sur prédictions

- **poultry_density_interactions.png**
  - **Type**: Analyse interactions pour densité volailles
  - **Contenu**: Comment densité volailles interagit avec autres variables
  - **Usage**: Identifier interactions variables prédictives

- **poultry_density_positive_impact_model.png**
  - **Type**: Impact positif de densité volailles
  - **Contenu**: Visualisation des régions où densité volailles augmente risque HPAI
  - **Usage**: Relation densité volailles → probabilité foyers

- **poultry_density_predicted_regions.png**
  - **Type**: Cartes spatiales des régions prédites
  - **Contenu**: Zones de haute prédiction HPAI
  - **Usage**: Visualisation géographique risque prédictif

### Graphiques de Comparaison des Modèles:

- **mlogloss_all_models.png**
  - **Type**: Comparaison métriques logloss
  - **Contenu**: Graphique barres ou courbes comparant logloss entre modèles 1, 2, 3
  - **Métrique**: Logloss = log loss (lower is better)
  - **Usage**: Évaluer performance relative des modèles

---

## 🔍 Description des Variables Principales

### Variables Climatiques (Trimestrielles):
- `max_temp_q1-q4`: Température maximale par trimestre
- `min_temp_q1-q4`: Température minimale par trimestre
- `mean_temp_q1-q4`: Température moyenne par trimestre
- `total_rain_q1-q4`: Précipitations totales par trimestre

### Variables Bioclimatiques WorldClim (bio1-bio19):
- `bio1`: Mean annual temperature
- `bio2`: Mean diurnal range (mean of monthly max - min)
- `bio3`: Isothermality
- `bio4`: Temperature seasonality
- `bio5-bio11`: Températures extrêmes/spécifiques
- `bio12-bio19`: Précipitations et variations

### Indices de Végétation:
- `ndvi_q1-q4`: Normalized Difference Vegetation Index (par trimestre)
- `ndwi_q1-q4`: Normalized Difference Water Index (par trimestre)
- `lai_hv_q1-q2`: Leaf Area Index haute végétation
- `lai_lv_q1-q2`: Leaf Area Index basse végétation

### Variables Socio-démographiques:
- `Pop_total`: Population totale
- `F_TOTAL`, `M_TOTAL`: Population femme/homme
- `F_Y_LT15`, `F_Y_15-64`, `F_Y_GE65`: Femmes par groupe âge
- `M_Y_LT15`, `M_Y15-64`, `M_Y_GE65`: Hommes par groupe âge
- `GDP_Annual`: PIB annuel

### Variables de Transport/Mouvements:
- `Loading`: Animaux chargés (transport animal)
- `Unloading`: Animaux déchargés
- `Trade`: Commerce d'oiseaux (dans modèle 2)

### Densité et Espèces:
- `poultry_density`: Densité volailles domestiques (animaux/km²)
- Espèces d'oiseaux (modèle 2): Binaire (présence/absence ou comptage)

---

## 📊 Comparaison des Modèles

| Aspect | Modèle 1 | Modèle 2 | Modèle 3 |
|--------|----------|----------|----------|
| **Variables principales** | Climat + Volailles | Climat + Volailles + Oiseaux | Toutes variables |
| **Nombre observations (train)** | 37,560 | Non spécifié | Non spécifié |
| **Nombre observations (test)** | 1,202 | Non spécifié | Non spécifié |
| **Espèces incluses** | Non | 100+ espèces | Possiblement toutes |
| **Validation** | Standard | Spatiale + Externe | Non spécifiée |
| **Pondération** | Non | Oui (version pondérée) | Non |

---

## 🔧 Utilisation des Données Manquantes

- **Valeur sentinelle**: `-999` indique une donnée manquante
- **Raison**: Données météorologiques ou démographiques non disponibles pour certaines régions/années
- **Traitement**: Les pipelines de modélisation doivent gérer ces valeurs

---

## � Fichiers Classement/Résultats (XLSX)

### Fichiers de comparaison des modèles:

- **logloss.xlsx**
  - **Type**: Classeur Excel avec résultats logloss
  - **Contenu**: Tableau comparatif logloss tous modèles
  - **Métrique**: Log loss (fonction coût entropie croisée binaire)
  - **Interprétation**: Valeurs plus basses = meilleur modèle
  - **Usage**: Classement quantitatif des modèles

- **model1_bargraph.xlsx**
  - **Type**: Données/graphique comparaison modèle 1
  - **Contenu**: Probablement métriques de performance par réseau/région
  - **Visualisation**: Graphique barres
  - **Format**: Binaire Excel

- **model2_bargraph.xlsx**
  - **Type**: Données/graphique comparaison modèle 2
  - **Contenu**: Métriques de performance modèle 2
  - **Visualisation**: Graphique barres
  - **Format**: Binaire Excel

- **model3_bargraph.xlsx**
  - **Type**: Données/graphique comparaison modèle 3
  - **Contenu**: Métriques de performance modèle 3
  - **Visualisation**: Graphique barres
  - **Format**: Binaire Excel

1. **Fichiers JSON vides/corrompus**: model1xgb_poltry.json, model2xgb_with_poultry.json, etc. semblent être des fichiers de sauvegarde manqués ou corrompus. Les vrais modèles sont probablement sérialisés dans .model ou .ipynb

2. **Structure temporelle**: Les données couvrent 2006-2023 (18 ans) avec données régionales annuelles

3. **Échelle spatiale**: Région comme unité (codes régionaux européens, ex: AT124, DE941, AL011)

4. **Déséquilibre de classe**: scale_pos_weight=3.68 indique un déséquilibre 1:3.68 entre classe positive (foyers HPAI) et négative

5. **Optimisation GPU**: tree_method="gpu_hist" suggère l'utilisation d'une GPU pour accélérer l'entraînement

---

## 🎯 Objectif Global

Prédire les **foyers de grippe aviaire hautement pathogène en Europe** à partir de:
- Variables climatiques régionales
- Densité de volailles domestiques
- Présence/absence d'espèces sauvages
- Données démographiques et économiques
- Indices de végétation et bioclimatiques

La comparaison des 3 modèles évalue l'ajout progressif de variables et l'impact sur les performances prédictives.

---

## 🏗️ Architecture et Flux de Travail du Projet

### Phases de Développement:

```
PHASE 1: Préparation des Données
├── remove_empty_rows.py
│   └─> Nettoie CSV en supprimant lignes manquantes
└─> Sortie: m1train_poultry_filled.csv, m1test_poultry_filled.csv

PHASE 2: Modélisation (3 itérations)
├── Modèle 1: m1model_xgb.py
│   ├─ Input: CSV (climat + volailles)
│   ├─ Output: Modèle XGB entraîné
│   └─ Params: model1_params.json
│
├── Modèle 2: m2model_xgb.py
│   ├─ Input: XLSX + CSV (climat + volailles + oiseaux)
│   ├─ Output: Modèle XGB entraîné
│   ├─ Params: old_data_params.txt
│   └─ Analysis: poultry_density_high_shap.csv
│
└── Modèle 3: m3modelxgb.py
    ├─ Input: XLSX (toutes variables)
    ├─ Output: Modèle compilé (modelxgb1.model)
    └─ Params: Intégrés dans script

PHASE 3: Validation et Évaluation
├── CV Spatiale: cross-validation_autocorr.py
│   ├─ Input: whole_2006_2023_data.csv
│   ├─ Méthode: GroupKFold par région
│   └─ Output: m2_out_of_sample.txt (error=0.192124)
│
├── Test Externe: m2_unseen_data.py
│   ├─ Input: whole_2006_2023_data.csv
│   ├─ Méthode: 5-fold CV standard
│   └─ Output: Métriques performance
│
└── Modèle Pondéré: weighted_model.py
    ├─ Input: whole_2006_2023_data_weight.csv
    ├─ Méthode: CV spatiale + pondération obs
    └─ Output: Modèle équilibré

PHASE 4: Visualisation et Reporting
├── analysis.ipynb
│   ├─ Charge tous les modèles
│   ├─ Génère visualisations SHAP
│   ├─ Crée graphiques CV
│   └─ Produit images d'analyse
│
└── Excel Charts
    ├─ logloss.xlsx (comparaison)
    └─ model1/2/3_bargraph.xlsx (résultats)
```

### Dépendances Principales:

```
Environnement: Python 3.x
├── Manipulation données: pandas, numpy
├── ML Framework: xgboost (GPU acceleration: tree_method='gpu_hist')
├── Optimisation: optuna (pour hyperparamètres)
├── Validation: sklearn (cross_val_score, GroupKFold, accuracy_score)
├── Visualisation: matplotlib, shap (SHAP values)
└── I/O: json, os, sys
```

---

## 🔍 Points Clés Techniques

### Gestion des Données Manquantes:
- Valeur sentinel: **-999**
- Spécifiée dans DMatrix: `missing=-999.0`
- Affecte: Variables climatiques, démographiques, commerciales
- Technique: XGBoost gère automatiquement les -999 comme missing

### Déséquilibre de Classe:
- Ratio foyers HPAI: ~1 positif pour 3-8 négatifs
- Stratégie 1: `scale_pos_weight` (3.68 ou 8.126)
- Stratégie 2: Pondération observations (weighted_model.py)
- Transformation poids: `sqrt(weight)` pour stabilité

### Validation Spatiale:
- Problème: Autocorrélation spatiale (régions voisines corrélées)
- Solution: GroupKFold par colonne `Region`
- Impact: Assure généralisation géographique
- Résultat: Error=0.192 (plus réaliste que standard CV)

### GPU Acceleration:
- Implémentation: `tree_method='gpu_hist'`
- Framework: RAPIDS/NVIDIA GPU
- Bénéfice: Entraînement 10-100x plus rapide
- Limitation: GPU requirement (pas disponible dans test externe)

---

## 📝 Code Patterns Observés:

```python
# Pattern 1: Chargement données
train_df = pd.read_csv("m1train_poultry_filled.csv")  # ou .read_excel()
X_train = train_df.iloc[:,3:]  # Skip (Region, Year, Label)
y_train = train_df.iloc[:,2:3]  # Label binaire

# Pattern 2: Conversion DMatrix
dtrain = xgb.DMatrix(X_train, label=y_train, 
                     missing=-999.0, 
                     feature_names=myfeatures)

# Pattern 3: Déséquilibre
ratio = float(np.sum(label == 0)) / np.sum(label == 1)
params['scale_pos_weight'] = ratio

# Pattern 4: Cross-validation
xgb.cv(dtrain=dtrain, params=params, nfold=5,
       early_stopping_rounds=550, metrics='logloss')
```

---

## 📊 Résumé Final des Contenus

### Total Fichiers: ~40+
- **CSV**: 6 fichiers (~100 MB données)
- **XLSX**: 5 fichiers (données + visualisations)
- **JSON**: 4 fichiers (paramètres, mostly vides)
- **Python (.py)**: 5 scripts (~150-300 lignes chacun)
- **PNG**: 13+ images (SHAP, CV curves, analysis)
- **Model files**: modelxgb1.model, modelxgb1.json
- **Notebook**: analysis.ipynb (33 cellules)
- **Documentation**: README.md, FILE_DOCUMENTATION.md (ce fichier)

### Taille Estimée:
- Données: ~150-200 MB
- Modèles: ~50-100 MB
- Images: ~50 MB
- Scripts: <1 MB
- **Total**: ~250-350 MB
