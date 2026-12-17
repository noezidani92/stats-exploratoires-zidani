# Solaire et éolien dans le parc électrique mondial

**Noé Zidani · Statistiques exploratoires · 17 décembre 2026**

Document de travail. Réservation du jeu à confirmer et interprétations personnelles à rédiger avant le rendu.

[Ouvrir dans Google Colab](https://colab.research.google.com/github/noezidani92/stats-exploratoires-zidani/blob/main/notebooks/analyse.ipynb) · [Notebook](notebooks/analyse.ipynb) · [Fiche du catalogue](catalogue/centrales/FICHE.md)

## Questions de départ proposées

1. De combien la puissance installée moyenne diffère-t-elle entre centrales solaires et éoliennes ?
2. Quelle relation observe-t-on entre puissance installée et électricité déclarée en 2019 ?
3. Parmi les deux technologies retenues, la part de l’éolien varie-t-elle selon la région du monde ?

## Jeu de données

Le fichier du World Resources Institute sous licence CC BY 4.0 contient 34 936 centrales. Une ligne représente une installation. La sélection solaire et éolienne compte 16 009 lignes. Le calcul sur la production de 2019 en utilise 4 395 et le tableau régional 16 008.

## Reproduire l’analyse

Dans Colab, cliquer sur **Tout exécuter**. Le notebook cherche d’abord le fichier du catalogue local. Si le notebook est ouvert seul, il utilise le CSV public du dépôt.

En local, lancer ces commandes puis choisir **Noyau → Redémarrer et tout exécuter**.

```bash
git clone https://github.com/noezidani92/stats-exploratoires-zidani.git
cd stats-exploratoires-zidani
python -m pip install -r requirements.txt
python -m jupyter lab notebooks/analyse.ipynb
```

## Résultats clés à rédiger

| Question | Chiffre à relever | Lecture personnelle |
|---|---|---|
| Puissance | Écart des moyennes en MW et intervalle de confiance | À compléter |
| Production | Corrélations sur les observations renseignées | À compléter |
| Région | Écart de proportions et V de Cramér | À compléter |

La figure de la partie 4.2 est enregistrée dans `figures/production.png`. Ajouter la figure et une phrase de lecture.

## Limites à discuter

- Quelles installations sont représentées parmi les déclarations de production en 2019 ?
- Quelle autre variable peut influencer la comparaison entre technologies ?

## Répartition du travail

Nom renseigné pour ce brouillon individuel · Noé Zidani. Préciser ici les tâches effectivement réalisées lors de la relecture.

## Usage de l’IA

ChatGPT a comparé les consignes avec un précédent notebook, retrouvé le modèle officiel, aidé à configurer GitHub et Colab, proposé trois questions et adapté les cellules Python du modèle pour les graphiques, les contrôles, les croisements et les tests. Les interprétations restent à rédiger par l’étudiant. Préciser les propositions conservées ou modifiées et vérifier avec l’enseignant le périmètre d’aide accepté.

## Sources

- Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia, World Resources Institute. *Global Power Plant Database*, 2021. https://github.com/wri/global-power-plant-database. Licence CC BY 4.0.
- [Modèle de Thiago Lefebure](https://github.com/thiagolefebure/stats-exploratoires-modele), notebook des parties 0 à 6 et catalogue du 15 décembre 2026.
