# D1 — Erreurs asymétriques : classes déséquilibrées, coûts et explication

## Groupe

| Membre | Contribution principale |
|---|---|
| member1 | Pipeline de données, baseline naïve, modèles avec ré-échantillonnage/pondération |
| member2 | Matrice de coûts métier, optimisation du seuil, analyse coût totale |
| member3 | Explicabilité SHAP/LIME, vérification de cohérence, analyse d'erreurs |

## Sujet

- **Identifiant du catalogue :** D1
- **Problématique :** Détecter des événements rares (défaillances/intrusions) dans un jeu de données fortement déséquilibré, où le coût d'un faux négatif est bien supérieur à celui d'un faux positif. L'accuracy est trompeuse ; on optimise le coût métier et on explique les décisions.
- **MVP :** Pipeline reproductible sur NSL-KDD (hors scoring crédit) : baseline majoritaire → modèles avec pondération/SMOTE → seuil choisi par minimisation du coût → explication SHAP/LIME → analyse d'erreurs chiffrée par sous-groupe.

## Architecture
