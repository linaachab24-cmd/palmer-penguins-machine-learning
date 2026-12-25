# Classification des manchots de Palmer

Projet de classification supervisée réalisé dans le cadre de la compétition Kaggle **ARE-SD 2026** (équipe **Berkoukes**). L'objectif est de prédire l'espèce d'un manchot (*Adelie*, *Chinstrap* ou *Gentoo*) à partir de ses mesures morphologiques et de son île d'origine.

## Données
Le jeu d'entraînement (`train.csv`) contient **1 000 individus** répartis sur **7 variables** :
- **Cible :** `espece` (*Adelie* 43,5 %, *Gentoo* 34,7 %, *Chinstrap* 21,8 %)
- **Variables explicatives :** `ile_origine`, `longueur_bec_mm`, `epaisseur_bec_mm`, `longueur_nageoire_mm`, `masse_g`, `sexe`

## Démarche
1. **Analyse exploratoire :** statistiques descriptives (`describe`), tableaux croisés par île (`crosstab`) et visualisations des distributions/corrélations avec `matplotlib` et `seaborn`.
2. **Modélisation et comparaison :** entraînement et évaluation par validation croisée de trois algorithmes de classification :
   - **Bayes Naïf**
   - **k-plus proches voisins (k-NN)**
   - **Arbres de décision**

## Technologies utilisées
- **Langage :** Python
- **Librairies :** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`
- **Environnement :** Jupyter Notebook / Kaggle

## Contenu du dépôt
- `notebook.ipynb` : analyse exploratoire, entraînement et comparaison des modèles.

