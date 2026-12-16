# TP — Prédiction du loyer d'un logement à Dakar

Ce projet compare plusieurs modèles de régression pour estimer le loyer mensuel d'un logement à Dakar à partir de ses caractéristiques. Il a été réalisé dans le cadre d'un travail pratique sous Python, avec le numéro d'échantillon **3077**.

## Contenu du projet

- `tp_regression_3077.ipynb` : notebook principal contenant l'analyse, le nettoyage des données, les visualisations, l'entraînement des modèles et les conclusions.
- `rappport_tp_loyers_dakar_3077.xlsx` : rapport personnel associé au travail pratique.

## Objectif

Prédire la variable `loyer_kfcfa` à partir de variables numériques et catégorielles telles que :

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

## Exécution

Ouvrir `tp_regression_3077.ipynb` avec Jupyter Notebook, JupyterLab ou Google Colab, puis exécuter les cellules dans l'ordre. Le notebook télécharge les données depuis GitHub lorsque le fichier CSV n'est pas disponible localement.
