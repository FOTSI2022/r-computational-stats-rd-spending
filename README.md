# Statistique computationnelle : dépenses fédérales de R&D

## Problématique
Un chercheur souhaite construire un modèle permettant de prédire le budget de Recherche et Développement (R&D) de la National Science Foundation (NSF) à partir du PIB des États-Unis, en comparant plusieurs approches de régression computationnelle.

## Données
Jeu de données public `fed_r_d_spending.csv` (dépenses de R&D du gouvernement fédéral américain par agence, de 1976 à 2017), incluant le budget R&D, les dépenses totales et discrétionnaires, ainsi que le PIB.

## Méthode
- Exploration et description du jeu de données (variables, structure)
- Régression linéaire par bootstrap pour estimer la relation entre PIB et budget R&D (NSF)
- Régression linéaire locale (lowess/loess) de degré 1 comme méthode alternative
- Comparaison des deux approches et interprétation des paramètres estimés

## Résultats
Voir le rapport PDF inclus (`Travail-Elvis Fotsi.pdf`) pour le détail des résultats et des interprétations des deux méthodes de régression.

## Reproduire
```bash
Ouvrir le fichier "Travail computationnelle 2.qmd" dans RStudio (ou Quarto) et exécuter "Render" / "Knit" pour régénérer le rapport PDF.
```
