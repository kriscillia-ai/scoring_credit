# Modélisation des Risques de Crédit : Un Modèle de Scoring avec Explicabilité

Ce projet a pour objectif de développer un **modèle de scoring crédit** afin de **prédire la probabilité de défaut de paiement** des emprunteurs. L'objectif est de fournir aux institutions financières un outil fiable pour automatiser et optimiser les décisions d'octroi de crédits.

En plus de la précision du modèle, ce projet met un fort accent sur l'**explicabilité (XAI)** des décisions prises. L'utilisation de techniques comme **LIME** et **SHAP** garantit la transparence et la confiance dans les résultats, ce qui est crucial dans le secteur financier.

## Algorithmes et Modélisation

Pour ce projet, plusieurs algorithmes de classification ont été explorés et optimisés :

- **Random Forest** : Un algorithme d'ensemble robuste, efficace sur des datasets complexes et volumineux.
- **Logistic Regression** : Un modèle classique et hautement interprétable, parfait pour établir une baseline et comprendre les relations entre les caractéristiques et la probabilité de défaut.
- **K-Nearest Neighbors (KNN)** : Un modèle simple et efficace basé sur la similarité, utilisé pour explorer une approche non paramétrique.

Les **hyperparamètres** de chaque modèle ont été optimisés à l'aide de **RandomizedSearchCV** pour maximiser la performance et la précision.

## Fonctionnalités Clés

- **Prétraitement des données** : Gérer les valeurs manquantes, encoder les variables catégorielles et mettre les données à l'échelle pour optimiser la performance des modèles.
- **Évaluation des performances** : Utiliser des métriques clés comme l'**AUC**, la **précision**, et le **coût métier final** pour évaluer la performance du modèle dans un contexte économique réaliste.
- **Explicabilité du Modèle (XAI)** : L'intégration de **LIME** et **SHAP** permet de fournir des explications claires et transparentes sur les prédictions, tant au niveau local (pour une décision individuelle) que global (pour la compréhension générale du modèle).

## Points Forts

- **Prédiction fiable** : Les modèles de machine learning avancés permettent d'obtenir une évaluation précise du risque de défaut.
- **Transparence et confiance** : L'utilisation de **LIME** et **SHAP** garantit que les décisions ne sont pas de simples "boîtes noires", mais des jugements transparents et justifiables.
- **Gestion des erreurs économiques** : Le calcul du **coût métier final** prend en compte les conséquences économiques des faux positifs et faux négatifs, optimisant ainsi la rentabilité des décisions d'octroi de crédit.
- **Adaptabilité** : Le modèle peut être adapté à divers types de prêts, des crédits à la consommation aux prêts hypothécaires.

## Technologies Utilisées

| Catégorie | Outils & Bibliothèques |
| :--- | :--- |
| **Langage** | `Python` |
| **Machine Learning** | `scikit-learn`, `Random Forest`, `Logistic Regression`, `KNN` |
| **Explicabilité (XAI)**| `LIME`, `SHAP` |
| **Traitement de données** | `pandas`, `numpy` |
| **Optimisation** | `RandomizedSearchCV` |
| **Déploiement** | `joblib` (pour la sérialisation de modèles) |
