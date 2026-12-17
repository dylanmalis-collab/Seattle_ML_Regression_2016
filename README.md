# Seattle 2016 · Prédire la consommation énergétique et les émissions des bâtiments

Peut-on estimer la consommation annuelle et les émissions de gaz à effet de serre d’un bâtiment à partir de sa surface, de son usage, de son âge et de sa localisation ? Dans le cadre de l’objectif de neutralité carbone de Seattle à l’horizon 2050, nous avons étudié cette question sur les bâtiments non résidentiels de la ville. Nous avons aussi cherché à savoir si le gain de précision justifiait de collecter le score ENERGY STAR.

**Sur les 388 bâtiments du jeu de test**, la régression Ridge avec transformation logarithmique et sans score ENERGY STAR explique 83,2 % de la variabilité des consommations et 79,0 % de celle des émissions après optimisation. L’ajout du score réduit légèrement l’erreur absolue moyenne sur les émissions, mais les erreurs les plus importantes pèsent davantage dans le bilan.

## Fichiers du projet

| Fichier | Contenu |
| --- | --- |
| [Notebook principal](./%5BFinal%5DSeattle_Regression_2016_log.ipynb) | Nettoyage, analyse exploratoire, modélisation avec logarithme signé et interprétation des résultats |
| [Expérience sans logarithme](./%5BExtra%5DSeattle_Regression_2016_no_log.ipynb) | Même protocole, sans transformation logarithmique des variables explicatives ni des cibles pendant la modélisation |
| [Présentation de soutenance](./Pr%C3%A9sentation_projet_Seattle.pptx) | Synthèse de la démarche, des résultats et des limites |

## Données et méthode

Les notebooks chargent les [relevés énergétiques de Seattle de 2016](https://raw.githubusercontent.com/dylanmalis-collab/Seattle_ML_REGRESSION/main/2016-building-energy-benchmarking-6af870b7ba821669818300.csv). Le fichier contient 3 376 déclarations. Après sélection du périmètre non résidentiel et contrôle de la qualité des données, nous conservons **1 552 bâtiments**.

Nous prédisons deux grandeurs annuelles par bâtiment, la consommation d’énergie sur site (`SiteEnergyUse(kBtu)`) et les émissions de gaz à effet de serre (`TotalGHGEmissions`), exprimées en tonnes équivalent CO₂.

1. **Contrôler les déclarations.** Nous examinons les données manquantes, les statuts de conformité et la cohérence des surfaces. Trois méthodes signalent 40 bâtiments dont l’intensité énergétique par unité de surface (EUI) est atypique pour leur usage. Après examen, nous en écartons cinq.
2. **Séparer les données.** Les trois scénarios utilisent les mêmes 1 164 bâtiments pour l’entraînement et les mêmes 388 pour le test (`random_state=42`).
3. **Sélectionner les variables.** Sur l’entraînement, nous étudions les distributions, les corrélations de Pearson et de Spearman et les redondances entre surfaces. L’ACP reste exploratoire. Les modèles utilisent 14 variables descriptives, auxquelles s’ajoute le score ENERGY STAR dans le troisième scénario.
4. **Préparer les données.** Dans chaque fold, le pipeline apprend les médianes, les paramètres de standardisation et les catégories sur la partie entraînement. Pour le scénario avec score, un indicateur signale les valeurs du score remplacées par la médiane.
5. **Comparer les modèles.** Ridge, XGBoost et les k plus proches voisins (KNN) sont comparés à une référence qui prédit toujours la médiane de la cible d’entraînement. Nous évaluons d’abord les réglages initiaux, puis Optuna maximise le R² moyen en validation croisée à cinq folds.

Optuna effectue 200 essais pour Ridge et KNN et 350 pour XGBoost, pour chacun des deux scénarios sans score. Pour mesurer l’apport du score ENERGY STAR à réglages constants, nous réutilisons les hyperparamètres retenus pour les émissions sans score.

## Résultats

Dans le notebook principal, **XGBoost obtient le meilleur R² moyen en validation croisée** dans les trois scénarios. **Ridge obtient le meilleur R² sur le jeu de test** parmi les modèles optimisés. Le tableau présente les résultats de Ridge après réglage.

| Scénario | R² moyen en validation croisée | R² test | Erreur absolue moyenne sur le test (MAE) |
| --- | ---: | ---: | ---: |
| Énergie sans score | 0,7472 | 0,8323 | 2 833 996 kBtu |
| Émissions sans score | 0,6643 | 0,7899 | 85,87 tCO₂e |
| Émissions avec score | 0,6028 | 0,7658 | 82,17 tCO₂e |

À titre de comparaison, la prédiction par la médiane se trompe en moyenne de 6,12 millions de kBtu et de 140,63 tCO₂e par bâtiment. L’optimisation ne garantit pas de gain sur le test. Pour les émissions sans score, Ridge obtenait déjà un R² de 0,8021 avec ses réglages initiaux.

### Quel est l’effet du logarithme ?

Les surfaces, les consommations et les émissions présentent de fortes asymétries. Nous appliquons un logarithme signé aux trois surfaces, au nombre d’étages, au nombre de bâtiments et à la cible de chaque modèle. Cette transformation réduit l’amplitude des grandes valeurs et accepte les valeurs négatives. Nous ramenons les prédictions aux unités d’origine avant de calculer les métriques.

Sur les mêmes bâtiments, les deux expériences donnent les R² de test suivants après optimisation des scénarios sans score.

| Modèle | Énergie sans log | Énergie avec log | Émissions sans log | Émissions avec log |
| --- | ---: | ---: | ---: | ---: |
| Ridge | 0,7182 | 0,8323 | 0,2874 | 0,7899 |
| XGBoost | 0,7837 | 0,7809 | 0,7519 | 0,6245 |
| KNN | 0,6705 | 0,6439 | 0,4471 | 0,5958 |

Ridge bénéficie le plus de la transformation, surtout pour les émissions. XGBoost obtient de meilleurs résultats sans logarithme sur ces deux scénarios. Comme nous transformons simultanément les variables et la cible, cette comparaison ne permet pas d’isoler leur contribution respective.

### Faut-il collecter le score ENERGY STAR ?

Avec Ridge, le score réduit la MAE de **3,70 tCO₂e par bâtiment**. En revanche, la RMSE, plus sensible aux grandes erreurs, augmente de 261,72 à 276,32 tCO₂e. Le R² diminue également en validation croisée et sur le test.

Nous privilégions donc une estimation sans score lorsque celui-ci doit être collecté spécialement pour la prédiction. Son coût n’a pas été chiffré. Son utilisation suppose aussi qu’il soit disponible au moment de la prédiction, indépendamment des relevés que l’on cherche à éviter.

## Reproduire l’analyse

Les résultats et les graphiques sont enregistrés dans les notebooks. Pour relancer les calculs, ouvrir le notebook principal dans **Google Colab** et exécuter les cellules dans l’ordre. Le chargement du CSV et l’installation des dépendances nécessitent une connexion Internet. Le notebook complémentaire s’exécute séparément, de préférence dans une nouvelle session.

Pour une exécution locale avec Python 3 et JupyterLab, lancer les commandes suivantes depuis le dossier du projet dans un environnement virtuel activé.

```bash
python -m pip install jupyterlab numpy pandas scipy matplotlib seaborn statsmodels "scikit-learn>=1.2" xgboost optuna "optuna-integration[sklearn]"
python -m jupyter lab
```

La recherche Optuna est l’étape la plus longue. Pour reproduire uniquement la comparaison initiale, s’arrêter au premier tableau de la section 8. Les versions des bibliothèques ne sont pas figées, ce qui peut entraîner des écarts entre exécutions.

## Portée des résultats

L’audit de l’EUI utilise la consommation avant la séparation des données. Les résultats concernent donc les bâtiments retenus après ce contrôle. La sélection des variables et le réglage des modèles s’appuient sur le même ensemble d’entraînement, ce qui peut rendre les scores de validation optimistes. Une évaluation sur une autre année permettrait de vérifier si le classement des modèles se maintient.
