# TP — Prédiction du loyer d'un logement à Dakar

Ce projet compare plusieurs modèles de régression pour estimer le loyer mensuel d'un logement à Dakar à partir de ses caractéristiques. Il a été réalisé dans le cadre d'un travail pratique sous Python, avec le numéro d'échantillon **3077**.

## Contenu du projet

- `tp_regression_3077.ipynb` : notebook principal contenant l'analyse, le nettoyage des données, les visualisations, l'entraînement des modèles et les conclusions.
- `rappport_tp_loyers_dakar_3077.xlsx` : rapport personnel associé au travail pratique.

## Objectif

Prévoir la variable `loyer_kfcfa` à partir de variables numériques et catégorielles telles que :

- le quartier et le type de bien ;
- la surface, le nombre de pièces, de chambres et de salles de bains ;
- l'étage, le mobilier, le stationnement, la climatisation et les équipements ;
- la distance au centre, la distance à la mer et le temps de trajet ;
- l'année de construction et d'autres caractéristiques du logement.

La variable `caution_fcfa` est exclue du modèle final : elle dépend directement du loyer et ne serait pas disponible au moment de prédire une nouvelle annonce.

## Méthodologie

Le notebook couvre les étapes suivantes :

1. chargement d'un échantillon reproductible représentant 80 % des données ;
2. contrôle des types, valeurs manquantes et valeurs suspectes ;
3. correction des libellés de quartiers, unités de loyers, surfaces, années et distances ;
4. séparation des variables numériques et catégorielles ;
5. imputation, standardisation et encodage ;
6. séparation apprentissage/test ;
7. entraînement d'une régression linéaire, Ridge et Lasso ;
8. recherche des meilleurs hyperparamètres avec validation croisée ;
9. comparaison des performances et estimation d'un logement d'exemple ;
10. test bonus d'une régression sur `log(loyer)`.

## Résultats principaux

Sur l'échantillon de test, les modèles linéaire, Ridge et Lasso obtiennent des performances proches, avec un R² d'environ **0,79**. Le **Lasso avec alpha = 0,1** est recommandé comme compromis entre précision et interprétation.

- Régression linéaire : R² ≈ 0,787
- Ridge : R² ≈ 0,787
- Lasso (alpha = 0,1) : meilleur RMSE et MAE parmi les principaux modèles
- Loyer estimé pour un appartement de 110 m² à Mermoz : environ **716 000 FCFA par mois**

Ces valeurs peuvent varier légèrement selon l'environnement d'exécution. Une modélisation sur le logarithme du loyer améliore nettement le score sur l'échelle logarithmique.

## Exécution

Ouvrir `tp_regression_3077.ipynb` avec Jupyter Notebook, JupyterLab ou Google Colab, puis exécuter les cellules dans l'ordre. Le notebook télécharge les données depuis GitHub lorsque le fichier CSV n'est pas disponible localement.
