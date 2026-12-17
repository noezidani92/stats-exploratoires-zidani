# Météo USA · Jours humides, cumuls et températures

**Noé Zidani · Projet individuel · Statistiques exploratoires · 17 décembre 2026**

[Notebook exécuté](notebooks/analyse.ipynb) · [Ouvrir dans Google Colab](https://colab.research.google.com/github/noezidani92/stats-exploratoires-zidani/blob/main/notebooks/analyse.ipynb) · [Fiche du catalogue](catalogue/meteo_usa/FICHE.md)

> Travail en cours. Les calculs sont exécutés. Les interprétations, les justifications et les limites personnelles restent à rédiger.

## Questions

1. Quelle ville compte le plus de jours avec précipitations et laquelle enregistre le cumul le plus élevé ?
2. Les villes avec davantage de jours humides ont-elles aussi un cumul annuel plus élevé ?
3. À ville identique, la température moyenne diffère-t-elle entre jours humides et jours secs ?

## Jeu de données

FiveThirtyEight a réuni des relevés de Weather Underground sous licence CC BY 4.0. Une ligne correspond à une ville et un jour. Le jeu du cours couvre dix stations, du 1ᵉʳ juillet 2014 au 30 juin 2015. Les contrôles conservent 3 650 lignes sur 3 650. Un jour humide correspond ici à une quantité de précipitations strictement positive, pluie ou neige.

## Reproduire l’analyse

Dans Colab, sélectionner **Exécution → Tout exécuter**. Le notebook utilise le CSV du catalogue local ou, si le notebook est ouvert seul, la copie du même CSV dans ce dépôt public.

En local, lancer ces commandes puis choisir **Noyau → Redémarrer et tout exécuter**.

```bash
git clone https://github.com/noezidani92/stats-exploratoires-zidani.git
cd stats-exploratoires-zidani
python -m pip install -r requirements.txt
python -m jupyter lab notebooks/analyse.ipynb
```

## Résultats numériques à interpréter

![Jours avec précipitations et cumul par ville de juillet 2014 à juin 2015](figures/precipitations.png)

**Lecture personnelle à rédiger** · Comparer les deux classements avec les nombres de jours et les quantités en millimètres.

| Mesure | Valeurs calculées |
|---|---|
| Maxima sur la période | Indianapolis, 141 jours humides · Houston, 1 640,84 mm |
| Nombre de jours humides et cumul dans les 10 villes | Pearson r = 0,853 et p = 0,00169 · Spearman ρ = 0,612 |
| Température des jours humides moins celle des jours secs, 10 paires | Écart moyen de +0,030 °C · IC à 95 % de −1,84 à +1,90 °C · p = 0,972 |

## Limites à rédiger

- Quelles conclusions peut-on étendre à d’autres années ou à d’autres villes ?
- Comment la saison et la proximité entre villes peuvent-elles influencer les comparaisons ?

## Répartition du travail

Projet individuel de Noé Zidani. À préciser après relecture, notamment les méthodes retenues, les vérifications et la rédaction personnelle.

## Usage de l’IA

ChatGPT a comparé les consignes avec un précédent portfolio, retrouvé le modèle du cours, préparé le dépôt, proposé les questions et adapté le code Python des parties 0 à 5. Il a aussi aidé à exécuter les cellules, à vérifier les graphiques et à reporter les valeurs numériques dans ce README. Les réponses aux questions et les interprétations restent à rédiger personnellement. Préciser ce qui a été retenu après vérification avec l’enseignant.

## Sources

- FiveThirtyEight. *What 12 Months Of Record-Setting Temperatures Looks Like Across The U.S.*, données [us-weather-history](https://github.com/fivethirtyeight/data/tree/master/us-weather-history). [Licence CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [Modèle de Thiago Lefebure](https://github.com/thiagolefebure/stats-exploratoires-modele), structure du notebook, exemples de code et catalogue extrait le 15 décembre 2026.
