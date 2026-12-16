# Seattle : consommation d'énergie et émissions de CO2 des bâtiments non résidentiels

## Objectif
La ville de Seattle vise la neutralité carbone en 2050. Les relevés de consommation coûtent cher : ce projet prédit, à partir des caractéristiques d'un bâtiment, sa **consommation totale d'énergie** et ses **émissions de gaz à effet de serre**, et évalue l'intérêt de l'**ENERGY STAR Score**.

## Données
Relevés 2016 du programme *Seattle Building Energy Benchmarking* ([data.seattle.gov](https://data.seattle.gov)), 3 376 bâtiments et 46 colonnes, fournis dans `data/`. Après filtrage et nettoyage : 1 620 bâtiments non résidentiels.

## Contenu
```
├── seattle_energie_co2.ipynb        # notebook principal (nettoyage, EDA, modélisation)
├── data/2016_Building_Energy_Benchmarking.csv
├── docs/description_variables.ipynb # dictionnaire des variables (fourni avec le sujet)
├── requirements.txt
└── README.md
```

## Relancer le projet
Prérequis : Python 3.12 ou plus récent. Depuis le dossier du projet :

```bash
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook seattle_energie_co2.ipynb
```
Puis « Run All ». Compter plusieurs minutes, surtout pour la recherche d'hyperparamètres. Les graines aléatoires sont fixées (`random_state=42`).

## Démarche
1. Nettoyage : périmètre non résidentiel, erreurs, valeurs manquantes (chaque choix est justifié dans le notebook).
2. Analyse exploratoire.
3. Préparation : exclusion des relevés d'énergie (fuite de données), *one-hot encoding*, imputation et standardisation dans un pipeline.
4. Réduction de dimension par ACP, testée puis écartée car elle dégrade les scores.
5. Comparaison : référence naïve, Ridge, SVR, Random Forest, Gradient Boosting (validation croisée à 5 plis).
6. Optimisation par `GridSearchCV`, contrôle du surapprentissage.
7. Évaluation de l'ENERGY STAR Score.

## Résultats (jeu de test)
| Cible | Modèle | R² (log) | Erreur relative médiane |
|---|---|---|---|
| Énergie | Gradient Boosting | 0,74 | 31 % |
| Émissions | Gradient Boosting | 0,69 | 45 % |

- Les prédictions donnent un ordre de grandeur, pas un substitut aux relevés.
- L'ENERGY STAR Score améliore surtout la prédiction d'énergie, peu l'erreur sur les émissions. Il nécessite 12 mois de relevés : il n'est pas recommandé pour les bâtiments non mesurés.

## Hypothèse importante
Le modèle suppose que l'on sait si un bâtiment est raccordé au gaz ou à la vapeur (oui/non, sans quantité). Sans cette information, le R² de validation sur les émissions tombe d'environ 0,73 à 0,55.
