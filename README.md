#  Projet SNI — Système de Notation Interne

> Projet réalisé dans le cadre du cours de **Gestion des Risques**  
> Construction d'un modèle de scoring interne pour l'évaluation du risque de crédit

---

##  Présentation

Ce projet implémente les premières étapes d'un **modèle de notation interne (SNI)** conforme à l'approche IRB (Internal Ratings-Based) de Bâle II/III. Il couvre l'ensemble du pipeline analytique : depuis l'exploration des données jusqu'à la construction d'un modèle de régression logistique destiné à prédire le risque de défaut client.

---

##  Objectifs

- Réaliser un **Data Quality Check** complet sur le portefeuille bancaire
- Construire et analyser la **variable cible** `flag_défaut` (DPD > 90 jours)
- Identifier les variables les plus prédictives via l'**Information Value (IV)**
- Traiter la **multicolinéarité** pour stabiliser le modèle
- Construire un modèle de **régression logistique** avec statsmodels
- Exporter les résultats et bases de données pour la phase de scoring

---

##  Structure du projet

```
projet-sni/
│
├──  projet.ipynb                  # Notebook principal (pipeline complet)
│
├── 📁 data/
│   ├── base_SNI.xlsx                # Données brutes d'origine
│   ├── bases_train&test.xlsx        # Bases d'entraînement et de test (output)
│   └── resultats_selection.xlsx     # Résultats de sélection des variables (output)
│
├── 📁 outputs/
│   └── figures/                     # Visualisations générées (distributions, heatmaps...)
│
├── 📄 requirements.txt              # Dépendances Python
└── 📄 README.md                     # Ce fichier
```

---

## Pipeline analytique

Le notebook `projet.ipynb` est organisé en **6 étapes** :

| Étape | Description |
|-------|-------------|
| **1 — Data Quality Check** | Exploration de la structure, types de variables, doublons, valeurs manquantes |
| **2 — Création de la variable cible** | Construction de `flag_défaut` à partir du DPD 12M (seuil : 90 jours) |
| **3 — Analyse univariée & bivariée** | Statistiques descriptives, distributions, corrélations de Spearman, Cramér's V |
| **4 — Préparation des données** | Encodage, imputation, split Train/Test (stratifié), rééchantillonnage SMOTE |
| **5 — Sélection des variables** | Calcul de l'Information Value (IV), traitement de la multicolinéarité (seuil \|r\| > 0.75) |
| **6 — Modélisation** | Régression logistique (statsmodels, méthode BFGS), standardisation, évaluation |

---

##  Fichiers de données

### Entrées

| Fichier | Description |
|---------|-------------|
| `base_SNI.xlsx` | Données clients brutes : variables financières, sociodémographiques et comportementales |

### Sorties générées par le notebook

| Fichier | Feuilles | Description |
|---------|----------|-------------|
| `bases_train&test.xlsx` | `Train_Original`, `Test`, `Train_Resampled` | Bases splitées et équilibrées après SMOTE |
| `resultats_selection.xlsx` | `IV_par_Variable`, `Matrice_Correlation`, `Paires_Correlees`, `Variables_Finales` | Résultats complets de la sélection des variables |

---

##  Méthodes statistiques utilisées

- **Information Value (IV) & Weight of Evidence (WoE)** — pouvoir prédictif des variables
- **Corrélation de Spearman** — dépendances entre variables quantitatives
- **V de Cramér** — association entre variables catégorielles et la cible
- **SMOTE** (Synthetic Minority Oversampling Technique) — rééquilibrage des classes
- **Régression Logistique** (statsmodels, BFGS) — modèle de scoring binaire

---

##  Installation & Exécution

### Prérequis

- Python ≥ 3.8
- Jupyter Notebook ou VS Code avec l'extension Jupyter

### Installation des dépendances

```bash
pip install -r requirements.txt
```

### Lancement

```bash
jupyter notebook projet.ipynb
```

>  Placer le fichier `base_SNI.xlsx` dans le dossier `data/` avant d'exécuter le notebook.

---

##  Dépendances principales

```
pandas
numpy
matplotlib
seaborn
scipy
scikit-learn
imbalanced-learn
statsmodels
openpyxl
```

> Le fichier `requirements.txt` contient les versions exactes pour assurer la reproductibilité.

---

##  Variables clés

Le modèle mobilise des variables issues de plusieurs dimensions du risque :

| Dimension | Exemples de variables |
|-----------|----------------------|
| **Financière** | `CRD`, `PNU`, `Garantie_max`, `Solde_moyen`, `Engagement` |
| **Comportementale** | `DPD 12M`, `Solde_arrete`, `nb_pret` |
| **Sociodémographique** | `Revenus_mensuels`, `Age_relation`, `Etat civil`, `Profession` |
| **Commerciale** | `Segmentation commerciale`, `Segment`, `Type de revenu` |

---

##  Variable cible

```python
df['flag_defaut'] = (df['DPD 12M'] > 90).astype(int)
# 0 → Non défaillant
# 1 → Défaillant (retard de paiement > 90 jours sur 12 mois)
```

---

##  Auteur

Ce projet académique a été réalisé dans le cadre du cours de **Gestion des Risques** par :
* **Asma Allagui**
* **Farah Mkaouar**

---

##  Licence

Ce projet est réalisé à des fins pédagogiques. Les données utilisées sont anonymisées.