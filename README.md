# Analyse descriptive des clients d'une banque (Bank Marketing)

Projet d'analyse de données en **statistique descriptive** (une variable et deux variables), réalisé avec **Python (pandas, numpy, matplotlib)**, **Jupyter Notebook** et **Excel**.

## Objectif

Décrire les clients d'une banque (profil, soldes, souscription à une offre) et étudier les liens entre leurs caractéristiques, en appliquant les outils d'un cours de statistique descriptive : tendance centrale, dispersion, forme, concentration, corrélation, régression, fréquences conditionnelles et mélanges de population.

Questions posées :

1. Comment sont répartis les clients (métier, situation matrimoniale, éducation, âge) ?
2. Comment sont répartis les soldes, et sont-ils inégalement distribués ?
3. L'âge est-il lié au solde ? Le métier est-il lié à la souscription ? Au solde ?

## Données

- **Jeu de données** : *Bank Marketing*, UCI Machine Learning Repository, campagnes de marketing par téléphone d'une banque portugaise.
- **Fichier utilisé** : `bank-full.csv` (45 211 clients, 17 variables). Le fichier `bank.csv` (échantillon de 10 %) a servi à tester le code.
- **Licence** : CC BY 4.0.
- **Citation demandée par les auteurs** : S. Moro, R. Laureano and P. Cortez, *Using Data Mining for Bank Direct Marketing: An Application of the CRISP-DM Methodology*, Proceedings of the European Simulation and Modelling Conference (ESM'2011), 2011. (Vérifier la référence exacte sur la page UCI du jeu de données.)

## Structure du projet

```
projet-bank-marketing/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/                 # fichiers originaux (non modifiés)
│   └── processed/           # bank_clean.csv (données nettoyées)
├── notebooks/
│   ├── 01_exploration_nettoyage.ipynb
│   ├── 02_analyse_une_variable.ipynb
│   ├── 03_analyse_deux_variables.ipynb
│   └── 04_conclusions.ipynb
└── outputs/
    ├── tableaux/            # synthese_resultats.xlsx
    └── graphiques/          # graphiques au format PNG
```

## Méthodes

- **Une variable** : effectifs et fréquences, mode, médiane, quartiles, moyennes, étendue, variance, écart type, coefficient de variation, coefficients de Fisher, Yule et Pearson, médiale, écart de concentration, indice de Gini, courbe de Lorenz.
- **Deux variables** : covariance, corrélation, droites de régression (Y en X et X en Y), tableaux croisés, fréquences marginales et conditionnelles, variance intra et inter, R².

## Résultats principaux

- La clientèle est surtout composée d'adultes de 31 à 50 ans (63,98 %), mariés (60,19 %), avec un niveau d'études secondaire (51,32 %).
- Seuls **11,70 %** des clients ont souscrit à l'offre.
- Les soldes sont très inégaux : médiane de 644 euros, moyenne de 1 655 euros, **indice de Gini de 0,67** (soldes strictement positifs).
- L'âge est faiblement lié au solde (**r = 0,105**).
- Le taux de souscription dépend nettement du métier : de **7,27 %** (blue-collar) à **28,68 %** (student).
- Le métier n'explique que **1,06 %** de la variance du solde.

## Limites

Analyse descriptive sans tests statistiques ; clients contactés par la banque, donc non représentatifs de toute la population ; soldes négatifs et nuls exclus de l'analyse du solde ; une association ne prouve pas une cause.

## Reproduire le projet

1. Installer les bibliothèques : `pip install -r requirements.txt`
2. Placer `bank-full.csv` dans `data/raw/` (séparateur `;`).
3. Lancer les notebooks dans l'ordre : `01`, `02`, `03`, puis `04`. Dans chaque notebook : *Kernel > Restart & Run All*.
4. Les résultats sont écrits dans `outputs/tableaux/` et `outputs/graphiques/`.

## Pistes d'amélioration

Analyser les variables non exploitées (`duration`, `campaign`, `pdays`, `month`, etc.), ajouter des tests statistiques, construire un tableau de bord Power BI, refaire les agrégations en SQL, et reproduire la démarche sur des données du Sénégal (ANSD).

## Auteur

Abdourahmane Cisse
