# Météo USA · Jours humides, cumuls et températures

**Noé Zidani · Projet individuel · Statistiques exploratoires · 17 décembre 2026**

[Notebook exécuté](notebooks/analyse.ipynb) · [Ouvrir dans Google Colab](https://colab.research.google.com/github/noezidani92/stats-exploratoires-zidani/blob/main/notebooks/analyse.ipynb) · [Fiche du catalogue](catalogue/meteo_usa/FICHE.md)

> Le notebook contient les calculs et leurs explications. Les interprétations de cette version ont été rédigées par ChatGPT.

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

## Résultats numériques

![Jours avec précipitations et cumul par ville de juillet 2014 à juin 2015](figures/precipitations.png)

La figure compare deux mesures sur les mêmes 365 jours. Indianapolis compte 141 jours humides pour 980,19 mm. Houston en compte 134 pour 1 640,84 mm. La différence vient de la quantité moyenne par jour humide, qui atteint 12,24 mm à Houston contre 6,95 mm à Indianapolis.

| Mesure | Valeurs calculées |
|---|---|
| Maxima sur la période | Indianapolis, 141 jours humides · Houston, 1 640,84 mm |
| Nombre de jours humides et cumul dans les 10 villes | Pearson r = 0,853 et p = 0,00169 · Spearman ρ = 0,612 |
| Température des jours humides moins celle des jours secs, 10 paires | Écart moyen de +0,030 °C · IC à 95 % de −1,84 à +1,90 °C · p = 0,972 |

## Périmètre et limites

Une station représente chaque ville. Les 10 stations ne sont pas un échantillon aléatoire du pays. Les 12 mois observés ne permettent pas de vérifier si les classements se répètent d’une année à l’autre.

## Répartition du travail et usage de l’IA

Projet individuel de Noé Zidani, qui a choisi le jeu `meteo_usa`. ChatGPT a aidé à préparer le dépôt, à proposer les questions, à adapter et exécuter le code et à vérifier les graphiques. Pour la reprise, ChatGPT a rédigé le dictionnaire, les interprétations, les explications des méthodes, la conclusion, les limites et la fiche de révision. Ces textes sont des explications de l’assistant et ne constituent pas une rédaction personnelle de Noé.

## Sources

- FiveThirtyEight. *What 12 Months Of Record-Setting Temperatures Looks Like Across The U.S.*, données [us-weather-history](https://github.com/fivethirtyeight/data/tree/master/us-weather-history). [Licence CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [Modèle de Thiago Lefebure](https://github.com/thiagolefebure/stats-exploratoires-modele), structure du notebook, exemples de code et catalogue extrait le 15 décembre 2026.

## Fiche de révision

### Les trois idées à retenir

1. **Compter les jours et additionner les millimètres donnent deux réponses différentes.** Deux jours à 2 mm donnent 4 mm. Un seul jour à 10 mm suffit à dépasser ce total. C’est ce qu’illustre la comparaison entre Indianapolis et Houston.
2. **La tendance générale admet des exceptions.** Le lien est positif (r = 0,853), mais les villes ne sont pas classées dans le même ordre.
3. **Une moyenne proche de zéro peut cacher des différences.** Les écarts positifs et négatifs entre jours humides et secs se compensent. Chicago et Los Angeles en donnent un exemple.

### Expliquer les données et le code

| Question | Explication |
|---|---|
| Que représente une ligne ? | Une station pendant un jour. Dix stations sur 365 jours donnent 3 650 lignes. |
| Pourquoi parler de jour humide ? | Le fichier mesure les précipitations, pluie ou neige. Le code retient toute quantité supérieure à 0 mm. Il ne mesure pas l’humidité de l’air. |
| Que signifie 1 mm ? | Une hauteur d’eau équivalente à un litre sur un mètre carré. |
| Comment convertir les unités ? | Pour les degrés, retirer 32 puis diviser par 1,8. Pour les pouces, multiplier par 25,4 afin d’obtenir des millimètres. |
| Pourquoi garder les lignes incomplètes ? | Il manque deux années de records historiques. La température et les précipitations du jour restent disponibles. Un zéro mesuré et une donnée absente sont deux choses différentes. |
| Quels types de variables ? | Une ville est une catégorie. Un nombre de jours est un décompte entier. Une température est une mesure qui peut prendre des décimales. |
| Que fait pandas ? | `read_csv` lit le fichier. `head` montre les premières lignes. `info` montre les types. `isna` repère les cases vides et `duplicated` les répétitions. |
| Pourquoi utiliser `groupby` ? | Pour faire un calcul par ville. Additionner les valeurs de `humide` compte les jours vrais, car vrai vaut 1 et faux vaut 0. Additionner `mm` donne le cumul. |
| Que fait `crosstab` ? | Il compte les jours secs et humides dans chaque ville. Avec `normalize="index"`, on divise chaque nombre par le total de sa ligne, ici 365. |
| Que fait `unstack` ? | Il place les catégories en colonnes. On peut alors soustraire la colonne Sec de la colonne Humide pour chaque ville. |

### Lire les graphiques

| Graphique | Ce qu’il faut regarder |
|---|---|
| Histogramme | La hauteur compte les relevés dans une tranche de valeurs. Beaucoup de jours à 0 mm expliquent la grande barre à gauche. |
| Boîte à moustaches | Le trait marque la médiane. La boîte couvre les 50 % du milieu. Un point éloigné peut être une vraie forte pluie. |
| Barres | La longueur montre une quantité ou une fréquence. Vérifier l’unité de l’axe avant de comparer. |
| Barres empilées | Une barre entière vaut 100 % des jours de la ville. À Seattle, 136 jours sur 365 sont humides. |
| Nuage de points | Un point par ville. Vers la droite, plus de jours humides. Vers le haut, plus de millimètres. |
| Carte de couleurs | Une case par ville et par mois. Plus la couleur est foncée, plus le cumul est élevé. |
| Graphique Q-Q | Si les points suivent la droite, la forme des données ressemble à celle d’une loi normale, la courbe en cloche. Pour Student, regarder les 10 écarts entre moyennes. |

### Comprendre les tests

**Pourquoi la médiane est-elle nulle avec une moyenne de 2,56 mm ?** En rangeant les 3 650 relevés dans l’ordre, les deux valeurs du milieu sont nulles car il y a 2 597 zéros. Les journées très arrosées font quand même monter la moyenne.

**Pourquoi deux tests ?** Student compare deux moyennes liées, une pour chaque type de jour dans la même ville. Pearson mesure si deux quantités ont tendance à augmenter ensemble. Spearman refait la comparaison à partir des rangs.

**Comment lire une p-valeur ?** On suppose que l’hypothèse de départ est vraie et que le modèle convient. On demande alors à quelle fréquence on obtiendrait un résultat au moins aussi extrême. Si p est inférieur à 0,05, on rejette cette hypothèse au seuil choisi. Une p-valeur de 0,972 ne signifie pas que l’hypothèse a 97,2 % de chances d’être vraie.

**Pourquoi t(9) ?** Le test part de 10 différences et estime leur moyenne. Il reste 10 − 1 = 9 degrés de liberté. La statistique t compare l’écart moyen à son incertitude. Ici, t est très proche de zéro.

**Que signifie l’intervalle de confiance ?** Pour la température, il va de −1,84 à +1,90 °C. Des différences dans les deux sens restent compatibles avec les données. Le test ne prouve donc pas une égalité parfaite.

**Est-ce que r = 0,853 veut dire 85,3 % de pluie ?** Non. C’est un coefficient compris entre −1 et +1. Ici le lien est positif et fort. Le cumul dépend aussi de l’intensité des précipitations. Une corrélation seule ne prouve pas une cause.

**Pourquoi mélanger les cumuls ?** Pour voir si un lien aussi fort apparaît souvent après avoir défait les paires de départ. Le résultat de 0,0079 va dans le même sens que le test de Pearson.

**Pourquoi tirer 3 puis 8 villes ?** Pour voir si la moyenne change beaucoup quand on change de groupe. Avec 8 villes sur 10, les groupes se ressemblent davantage. La graine 2026 sert à retrouver les mêmes tirages en relançant le code.

**Comment améliorer l’étude ?** Ajouter plusieurs années pour voir si le classement est stable, choisir davantage de stations dans différentes régions et comparer les mêmes saisons pour mieux distinguer température et précipitations.
