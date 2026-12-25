# D1 — Erreurs asymétriques : classes déséquilibrées, coûts et explication

## Groupe

| Membre | Contribution principale |
|---|---|
| Member 1 | Pipeline de données, baseline naïve, entraînement des modèles et gestion du déséquilibre |
| Member 2 | Matrice de coûts métier, optimisation du seuil de décision et analyse des coûts |
| Member 3 | Explicabilité SHAP/LIME, vérification de cohérence et analyse des erreurs |

## 1. Sujet

- **Identifiant du catalogue :** D1
- **Thématique :** Apprentissage automatique avec classes déséquilibrées et coûts asymétriques.
- **Problématique :** Détecter des événements rares dans un jeu de données fortement déséquilibré, où le coût d'un faux négatif peut être largement supérieur à celui d'un faux positif.

L'accuracy traditionnelle peut être trompeuse dans ce contexte. Un modèle qui prédit systématiquement la classe majoritaire peut obtenir un excellent score d'accuracy sans détecter les événements réellement importants.

Notre objectif est donc de construire un pipeline complet de détection d'intrusions réseau, en tenant compte des coûts métier, du choix du seuil de décision et de l'explicabilité des prédictions.

### Objectifs

- Étudier un jeu de données public présentant un déséquilibre de classes.
- Construire une baseline naïve basée sur la classe majoritaire.
- Comparer plusieurs modèles de classification.
- Tester différentes stratégies de gestion du déséquilibre : pondération des classes et ré-échantillonnage.
- Définir une matrice de coûts métier.
- Déterminer le seuil optimal par minimisation du coût total.
- Expliquer les prédictions avec SHAP et éventuellement LIME.
- Analyser quantitativement les erreurs et identifier les sous-groupes les plus difficiles à détecter.

## 2. Jeu de données

**Dataset choisi : NSL-KDD**

Source : https://www.unb.ca/cic/datasets/nsl.html

NSL-KDD est un jeu de données public destiné à la recherche en détection d'intrusions réseau.

Il contient des connexions réseau normales et différentes catégories d'attaques.

### Problème de classification

Nous commençons par une classification binaire :

| Classe | Label | Signification |
|---|---|---|
| Normal | 0 | Trafic réseau normal |
| Attack | 1 | Trafic réseau malveillant |

Les catégories d'attaques originales seront également conservées afin de permettre une analyse plus détaillée des erreurs.

### Fichiers utilisés

- `KDDTrain+.txt` : données d'entraînement.
- `KDDTest+.txt` : données de test.

Les données d'entraînement seront divisées en deux parties :
- Training Set : entraînement des modèles.
- Validation Set : comparaison des modèles et optimisation du seuil.

Le jeu de test officiel sera conservé pour l'évaluation finale.

## 3. Architecture du projet

```text
D1-Asymmetric-Errors/
│
├── README.md
│
├── data/
│   ├── raw/
│   │   ├── KDDTrain+.txt
│   │   └── KDDTest+.txt
│   │
│   └── processed/
│
├── notebooks/
│   ├── 01_data_and_models.ipynb
│   ├── 02_cost_and_threshold.ipynb
│   └── 03_explainability_and_errors.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── models.py
│   ├── cost_analysis.py
│   └── explainability.py
│
├── results/
│   ├── figures/
│   ├── metrics/
│   └── predictions/
│
├── requirements.txt
│
└── .gitignore
```

## 4. Méthodologie

### Étape 1 — Préparation des données

Responsable : Member 1

- Charger et explorer le dataset.
- Identifier les variables numériques et catégorielles.
- Examiner la distribution des classes.
- Encoder les variables catégorielles.
- Normaliser les variables numériques lorsque nécessaire.
- Séparer les données en Training, Validation et Test Sets.
- Éviter toute fuite de données pendant le prétraitement.

### Étape 2 — Baseline et modèles

Responsable : Member 1

Nous comparerons plusieurs approches :

| Modèle | Stratégie |
|---|---|
| Majority Classifier | Baseline naïve |
| Logistic Regression | Modèle de référence |
| Random Forest | Modèle d'ensemble |
| Random Forest + Class Weight | Pondération des classes |
| Random Forest + SMOTE | Ré-échantillonnage |

SMOTE sera appliqué uniquement aux données d'entraînement. Une méthode adaptée aux variables catégorielles, comme SMOTENC, pourra être utilisée avant l'encodage final.

Les modèles seront évalués avec :
- Accuracy
- Precision
- Recall
- F1-score
- Balanced Accuracy
- PR-AUC
- Confusion Matrix

### Étape 3 — Matrice de coûts et optimisation du seuil

Responsable : Member 2

Nous distinguons deux types d'erreurs :

- **False Negative (FN)** : une attaque est classée comme normale. Une intrusion n'est donc pas détectée.
- **False Positive (FP)** : un trafic normal est classé comme une attaque. Cela peut entraîner une alerte inutile.

Exemple de matrice de coûts initiale :

| Réalité / Prédiction | Normal | Attack |
|---|---:|---:|
| Normal | 0 | 1 |
| Attack | 10 | 0 |

Ces valeurs représentent une hypothèse métier illustrative : manquer une attaque coûte dix fois plus cher qu'une fausse alerte.

Le coût total est calculé ainsi :

`Total Cost = 10 × FN + 1 × FP`

Les coûts seront également rapportés au nombre d'observations pour permettre les comparaisons.

Nous allons :
1. Obtenir les probabilités de prédiction des modèles.
2. Tester plusieurs seuils de classification.
3. Calculer le coût total pour chaque seuil.
4. Identifier le seuil qui minimise le coût sur le Validation Set.
5. Évaluer le modèle avec ce seuil sur le Test Set.
6. Comparer les résultats avec le seuil standard de 0.5.

Le seuil optimal sera choisi selon le coût métier, et non selon le F1-score par défaut.

### Étape 4 — Explicabilité du modèle

Responsable : Member 3

Nous utiliserons SHAP et éventuellement LIME pour comprendre le comportement du modèle.

**SHAP :**
- Identifier les caractéristiques les plus importantes globalement.
- Visualiser l'influence des variables sur les prédictions.
- Expliquer certaines prédictions individuelles.
- Comparer les facteurs associés aux détections et aux attaques manquées.

**LIME :**
- Expliquer localement certaines prédictions.
- Comparer les explications de plusieurs observations.
- Vérifier si les explications locales sont cohérentes avec les résultats globaux.

Nous porterons une attention particulière aux False Negatives, car ils représentent les erreurs les plus coûteuses.

### Étape 5 — Analyse des erreurs

Responsable : Member 3

Nous analyserons les erreurs du modèle afin de répondre aux questions suivantes :

- Quelles attaques sont les plus difficiles à détecter ?
- Quels types de trafic génèrent le plus de faux positifs ?
- Existe-t-il des sous-groupes pour lesquels le modèle fonctionne moins bien ?
- Quelles caractéristiques sont associées aux faux négatifs ?
- L'optimisation du seuil réduit-elle réellement les erreurs coûteuses ?

Les résultats seront présentés sous forme de tableaux et de visualisations.

## 5. Répartition des responsabilités

| Tâche | Member 1 | Member 2 | Member 3 |
|---|:---:|:---:|:---:|
| Exploration des données | ✓ | | |
| Prétraitement | ✓ | | |
| Baseline naïve | ✓ | | |
| Entraînement des modèles | ✓ | | |
| Class Weight / SMOTE | ✓ | | |
| Matrice de coûts | | ✓ | |
| Optimisation du seuil | | ✓ | |
| Comparaison des coûts | | ✓ | |
| SHAP / LIME | | | ✓ |
| Analyse des erreurs | | | ✓ |
| Rapport final et présentation | ✓ | ✓ | ✓ |

Chaque membre est responsable de son module, mais les résultats seront intégrés et vérifiés collectivement.

## 6. Technologies utilisées

- **Python** : langage principal.
- **Pandas / NumPy** : manipulation des données.
- **Scikit-learn** : prétraitement, classification et évaluation.
- **Imbalanced-learn** : gestion du déséquilibre et SMOTE.
- **XGBoost** : modèle complémentaire éventuel.
- **SHAP / LIME** : explicabilité.
- **Matplotlib / Seaborn** : visualisation.
- **Jupyter Notebook** : expérimentation et documentation.
- **Git / GitHub** : collaboration et gestion du code.

## 7. Organisation du travail

Le projet sera réalisé en plusieurs phases :

1. **Phase 1 — Dataset et exploration :** téléchargement, compréhension et analyse du déséquilibre.
2. **Phase 2 — Baseline et modèles :** entraînement et comparaison des différentes stratégies.
3. **Phase 3 — Optimisation des coûts :** définition de la matrice de coûts et recherche du seuil optimal.
4. **Phase 4 — Explicabilité :** interprétation des prédictions et analyse des erreurs.
5. **Phase 5 — Intégration :** consolidation des résultats, rédaction et préparation de la soutenance.

## 8. Livrables attendus

- Un pipeline reproductible de détection d'intrusions.
- Une comparaison entre la baseline naïve et les modèles entraînés.
- Une étude des différentes méthodes de gestion du déséquilibre.
- Une matrice de coûts métier explicitement justifiée.
- Une analyse du seuil optimal et du coût total.
- Des visualisations SHAP/LIME.
- Une analyse chiffrée des erreurs par catégorie d'attaque.
- Un rapport final présentant les résultats, les limites et les conclusions.

## 9. Références bibliographiques

- Elkan, C. (2001). *The Foundations of Cost-Sensitive Learning*. IJCAI.
- Lundberg, S. M., & Lee, S. I. (2017). *A Unified Approach to Interpreting Model Predictions*. NeurIPS.
- NSL-KDD Dataset — University of New Brunswick.
- Scikit-learn Documentation — https://scikit-learn.org/
- Imbalanced-learn Documentation — https://imbalanced-learn.org/
- SHAP Documentation — https://shap.readthedocs.io/

---

**Conclusion :**

Ce projet vise à démontrer qu'un bon modèle de classification ne doit pas seulement maximiser son accuracy. Dans un contexte de détection d'intrusions, il doit surtout limiter les erreurs les plus coûteuses, adapter son seuil de décision aux contraintes métier et fournir des explications compréhensibles sur ses prédictions.
