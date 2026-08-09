# Seattle Building Energy — Prédiction de la consommation énergétique

## 📌 Présentation

Ce projet consiste à développer un modèle de **machine learning supervisé** capable de prédire la consommation énergétique des bâtiments non résidentiels de la ville de **Seattle**.

Dans le cadre de son objectif de neutralité carbone à l'horizon 2050, la ville de Seattle souhaite mieux comprendre et anticiper la consommation énergétique et les émissions de CO₂ de ses bâtiments.

Les relevés énergétiques étant coûteux à obtenir, l'objectif est d'exploiter les données déjà disponibles afin de construire un modèle capable d'estimer la consommation de bâtiments pour lesquels les mesures n'ont pas encore été réalisées.

---

## 🎯 Objectifs

Le projet poursuit plusieurs objectifs :

* Explorer et comprendre le jeu de données des bâtiments de Seattle.
* Identifier les caractéristiques pertinentes pour la prédiction.
* Nettoyer et préparer les données.
* Réaliser un travail de **feature engineering**.
* Éviter les problèmes de **data leakage**.
* Comparer plusieurs modèles de machine learning supervisé.
* Évaluer les modèles avec des métriques adaptées à la régression.
* Optimiser le modèle sélectionné avec `GridSearchCV`.
* Identifier les facteurs ayant le plus d'impact sur les prédictions.
* Présenter les résultats sous une forme claire et compréhensible.

---

## 📊 Données

Le projet utilise les données **Building Energy Benchmarking** de la ville de Seattle.

Les informations disponibles décrivent notamment les caractéristiques structurelles et fonctionnelles des bâtiments :

* taille du bâtiment ;
* usage ;
* année de construction ;
* localisation ;
* caractéristiques énergétiques ;
* différents indicateurs liés au bâtiment.

Les variables structurelles constituent la base des prédictions, tandis que certaines variables directement liées à la consommation doivent être exclues afin d'éviter le **data leakage**.

---

## 🔎 Analyse exploratoire

Une première phase d'**Exploratory Data Analysis (EDA)** permet de comprendre la structure du dataset et d'identifier les informations pertinentes pour la modélisation.

Cette étape comprend notamment :

* l'analyse des variables ;
* l'étude des valeurs manquantes ;
* l'identification des valeurs aberrantes ;
* l'analyse des distributions ;
* l'étude des relations entre les variables ;
* la comparaison entre les features et la variable cible ;
* le filtrage des bâtiments non pertinents ou incohérents.

Une attention particulière est portée à la conservation d'un nombre suffisant d'observations après le nettoyage.

---

## 🛠️ Feature Engineering

Le **feature engineering** permet de transformer les données existantes afin de fournir au modèle des variables plus pertinentes.

Plusieurs catégories d'informations peuvent être exploitées :

* localisation ;
* temporalité ;
* structure du bâtiment ;
* types d'usage ;
* caractéristiques énergétiques structurelles.

Des variables binaires ou des proportions peuvent notamment être créées pour représenter les bâtiments ayant plusieurs types d'usage.

Certaines variables catégorielles à forte cardinalité peuvent également être regroupées en catégories afin de limiter le nombre de modalités.

### ⚠️ Data Leakage

Une attention particulière est portée au **data leakage**.

Les variables qui ne peuvent être connues qu'après avoir observé la consommation énergétique ne doivent pas être utilisées comme features du modèle.

L'objectif est de construire un modèle utilisant uniquement des informations disponibles indépendamment de la consommation à prédire.

---

## 🧹 Préparation des données

Avant la modélisation, les données sont préparées afin de pouvoir être utilisées par les algorithmes de machine learning.

Cette étape comprend notamment :

* traitement des valeurs aberrantes ;
* gestion des variables catégorielles ;
* sélection des features ;
* séparation des données en ensembles d'entraînement et de test ;
* encodage des variables catégorielles ;
* préparation des variables numériques.

Le projet utilise notamment `OneHotEncoder` pour transformer les variables catégorielles adaptées à la modélisation.

---

## 🤖 Modélisation

Plusieurs modèles de **régression supervisée** sont comparés afin d'identifier l'approche la plus pertinente.

La démarche commence notamment par un modèle linéaire, plus facilement interprétable, avant de comparer différentes approches de modélisation.

Les modèles sont évalués dans des conditions identiques :

* mêmes données d'entraînement ;
* même jeu de test ;
* mêmes métriques ;
* même stratégie d'évaluation.

La validation croisée avec `cross_validate` est utilisée afin d'obtenir une évaluation plus robuste des performances.

---

## 📏 Métriques

Les performances des modèles sont évaluées à l'aide de métriques adaptées aux problèmes de régression, notamment :

* **R² (coefficient de détermination)** ;
* **MAE (Mean Absolute Error)**.

Le MAE permet notamment de traduire l'erreur du modèle dans une unité directement compréhensible : il représente l'écart absolu moyen entre la consommation réelle et la consommation prédite.

---

## ⚙️ Optimisation du modèle

Après comparaison des différents modèles, le modèle retenu est optimisé à l'aide de **GridSearchCV**.

L'objectif est d'identifier une combinaison de paramètres permettant d'améliorer les performances du modèle tout en conservant une démarche reproductible.

Une grille de recherche limitée est d'abord testée afin de vérifier le bon fonctionnement du pipeline avant d'effectuer une recherche plus importante.

---

## 🔍 Interprétation du modèle

L'interprétation du modèle permet d'identifier les caractéristiques des bâtiments ayant le plus d'influence sur les prédictions.

La **feature importance** est notamment utilisée pour visualiser les variables les plus importantes sous forme graphique.

Cette analyse permet de passer d'une simple prédiction à une meilleure compréhension des facteurs associés à la consommation énergétique des bâtiments.

---

## 📈 Résultats

Les résultats du projet permettent de :

* comparer les performances des différents modèles ;
* sélectionner le modèle le plus performant selon les métriques retenues ;
* optimiser ses hyperparamètres ;
* identifier les variables les plus influentes ;
* interpréter les résultats dans un contexte métier.

Les performances sont synthétisées dans un tableau afin de faciliter la comparaison des modèles.

---

## 🛠️ Technologies utilisées

* **Python** — développement et analyse
* **Pandas** — manipulation et préparation des données
* **NumPy** — calcul numérique
* **Scikit-learn** — machine learning et évaluation des modèles
* **Matplotlib / Seaborn** — visualisation des données
* **Machine Learning** — prédiction énergétique
* **Régression** — prédiction d'une variable quantitative
* **Feature Engineering** — création et transformation des variables
* **Cross-Validation** — validation des modèles
* **GridSearchCV** — optimisation des hyperparamètres

---

## 📁 Structure du projet

```text
seattle-building-energy/
│
├── data/
│   └── 2016_Building_Energy_Benchmarking.csv
│
├── notebooks/
│   └── modelisation_supervisee.ipynb
│
├── presentation/
│   └── presentation_projet.pptx
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🚀 Installation

Cloner le repository :

```bash
git clone <URL_DU_REPOSITORY>
cd <NOM_DU_PROJET>
```

Créer un environnement virtuel :

```bash
python -m venv venv
```

Activer l'environnement :

### macOS / Linux

```bash
source venv/bin/activate
```

### Windows

```bash
venv\Scripts\activate
```

Installer les dépendances :

```bash
pip install -r requirements.txt
```

Lancer ensuite le notebook :

```bash
jupyter notebook
```

---

## 💡 Compétences développées

Ce projet permet de mettre en pratique plusieurs compétences fondamentales en Data Science et Machine Learning :

**Exploratory Data Analysis · Data Cleaning · Feature Engineering · Data Preprocessing · Supervised Learning · Regression · Cross-Validation · Model Evaluation · Hyperparameter Optimization · GridSearchCV · Feature Importance · Data Visualization · Data Storytelling**

---

## 🔮 Perspectives

Une évolution possible du projet serait de mettre le modèle sélectionné à disposition sous la forme d'une API afin de permettre à d'autres applications de soumettre les caractéristiques d'un bâtiment et d'obtenir automatiquement une estimation de sa consommation énergétique.

Une autre piste serait d'intégrer le modèle dans un pipeline de données permettant de mettre régulièrement à jour les prédictions à partir de nouvelles données de bâtiments.
