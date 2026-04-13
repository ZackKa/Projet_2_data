# 📊 Analyse exploratoire de données éducatives – Projet EdTech

## 📌 Contexte

Dans le cadre de ce projet, nous nous plaçons en tant que **Data Scientist** au sein d’une startup EdTech fictive appelée **Academy**, spécialisée dans les contenus de formation en ligne pour les niveaux lycée et université.

L’objectif est d’accompagner une réflexion stratégique d’expansion à l’international en exploitant les données éducatives fournies par la Banque mondiale.

---

## 🎯 Objectifs

* Explorer et comprendre plusieurs jeux de données éducatifs
* Nettoyer et fiabiliser les données
* Réduire le périmètre des indicateurs
* Identifier les indicateurs pertinents pour l’analyse métier
* Analyser les corrélations entre indicateurs
* Proposer une méthode pour identifier les pays à fort potentiel

---

## 📂 Données utilisées

Les données proviennent de la **Banque mondiale** et sont réparties en plusieurs fichiers :

* `EdStatsCountry.csv` : informations sur les pays (nom, région, niveau de revenu…)
* `EdStatsData.csv` : valeurs des indicateurs par pays et par année
* `EdStatsSeries.csv` : description des indicateurs
* `EdStatsCountry-Series.csv` : lien entre pays et indicateurs
* `EdStatsFootNote.csv` : notes et commentaires sur les données

---

## 🛠️ Technologies utilisées

* Python (>= 3.13)
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 🔍 Démarche

### 1. Exploration des données

* Chargement des fichiers CSV avec Pandas
* Analyse de la structure des datasets (`shape`, `head`)
* Identification des types de variables
* Analyse des valeurs manquantes
* Détection et suppression des doublons

---

### 2. Nettoyage des données

* Suppression des colonnes vides
* Identification des **"faux pays"** (agrégats comme "World", "Europe", etc.)
* Filtrage des vrais pays via :

  * liste de codes pays
  * jointures (`merge`)
* Vérification de la cohérence des datasets

---

### 3. Réduction du périmètre

* Sélection des catégories métier pertinentes (`Topic`)
* Filtrage des indicateurs liés à l’éducation
* Suppression des années futures (projections)
* Sélection des années pertinentes (1970–2023)

---

### 4. Analyse de la complétude des données

* Calcul de la proportion de données disponibles :

  * par année
  * par indicateur
* Visualisation des distributions
* Définition de seuils empiriques :

  * ≥ 5 % de données pour les années
  * analyse approfondie pour les indicateurs

---

### 5. Transformation des données

* Passage du format large au format long (`melt`)
* Filtrage des données pertinentes (années, indicateurs, pays)
* Calcul du nombre de pays renseignés par indicateur

---

### 6. Sélection des indicateurs

* Classement des indicateurs selon leur richesse en données
* Sélection des **15 indicateurs les plus pertinents**
* Agrégation des données avec `pivot_table` :

  * lignes = pays
  * colonnes = indicateurs
  * valeurs = moyenne

---

### 7. Analyse des corrélations

* Calcul des matrices de corrélation :

  * Pearson (linéaire)
  * Spearman (monotone)
* Visualisation avec heatmap
* Suppression des indicateurs trop corrélés (> 0.7)

---

### 8. Analyse statistique

* Statistiques descriptives (`describe`)
* Visualisation des distributions (`seaborn`)
* Analyse univariée et multivariée

---

### 9. Sélection des pays

Deux approches testées :

#### ✔️ Approche 1

* Classement des pays selon un indicateur clé (ex : durée des études)

#### ✔️ Approche 2

* Top N pays par indicateur
* Comptage des occurrences

👉 Résultat : approche limitée (résultats homogènes), nécessitant des méthodes plus avancées (pondération, scoring…).

---

## 📈 Résultats et conclusions

* Les données de la Banque mondiale sont **exploitables mais très incomplètes**
* Un important travail de nettoyage est nécessaire
* Certains indicateurs sont beaucoup plus riches que d’autres
* Les corrélations permettent de réduire la redondance
* La sélection de pays nécessite une méthodologie robuste (non triviale)

---

## ▶️ Lancer le projet

### 1. Cloner le repo

```bash
git clone <url-du-repo>
cd exercice-pojet2
```

### 2. Installer les dépendances

Avec Poetry :

```bash
poetry install
```

### 3. Lancer le notebook

```bash
jupyter notebook
```

---

## ⚙️ Environnement (pyproject.toml)

```toml
[project]
name = "exercice-pojet2"
version = "0.1.0"
requires-python = ">=3.13"

dependencies = [
    "pandas",
    "matplotlib",
    "seaborn",
    "numpy"
]
```
---