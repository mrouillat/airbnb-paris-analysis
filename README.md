
# Airbnb Paris : prix par quartier et poids des hôtes professionnels

Analyse des annonces Airbnb de Paris (Python, pandas, Plotly) : où sont les logements les plus chers, et qui les propose ?

![Prix médian par quartier](images/carte_prix_paris.png)

## Questions étudiées

1. Comment les prix varient-ils selon le quartier et le type de logement ?
2. Quelle part du marché est détenue par des hôtes gérant plusieurs annonces ?
3. Ces hôtes affichent-ils des prix différents ?

## Données

- Source : [Inside Airbnb](https://insideairbnb.com/get-the-data/), Paris, données du 16 septembre 2026.
- Fichiers utilisés : `listings.csv` (77 149 annonces) et `neighbourhoods.geojson` (20 quartiers).
- Vérifie les conditions d'utilisation d'Inside Airbnb avant toute réutilisation.

## Nettoyage

- Suppression de la colonne `neighbourhood_group` (entièrement vide).
- Suppression des annonces sans prix (43,6 % du fichier, soit environ 33 600 annonces).
- Prix conservés entre 20 € et 1 000 € par nuit : le maximum du fichier atteint 100 666 € et fausse les moyennes.
- Séjour minimum limité à 30 nuits, pour écarter la location moyenne durée.
- Il reste **41 069 annonces** (53 % du fichier).

## Résultats

- **Quartiers :** les plus chers sont le Louvre (316 € médian), l'Élysée (311 €) et la Bourse (290 €). Le centre et l'ouest sont nettement plus chers que le nord et l'est.
- **Type de logement :** 88 % des annonces sont des logements entiers (médiane 223 €).
- **Hôtes :** 45 % des annonces appartiennent à des hôtes qui en gèrent plusieurs, et 17 % à des hôtes qui en gèrent 20 ou plus.
- **Prix et professionnels :** pour les logements entiers, les gestionnaires de 5 annonces et plus affichent des prix médians plus élevés (246 à 268 €) que les hôtes de 1 à 4 annonces (210 à 213 €). Ils sont aussi sur-représentés dans les 5 quartiers les plus chers. À quartier et type de logement égaux, l'écart reste, mais il se réduit pour les plus gros gestionnaires.

## Limites

- Plus de 4 annonces sur 10 n'ont pas de prix : les résultats portent sur les annonces qui en affichent un, pas sur tout Paris.
- Le prix affiché n'est pas forcément le prix payé.
- Le fichier n'indique ni la surface, ni le nombre de chambres : l'écart de prix entre hôtes n'est pas une comparaison « à logement identique ».
- Une même société peut avoir plusieurs comptes hôtes, ce qui sous-estime la concentration du marché.
- Une faible disponibilité ne prouve pas de nombreuses réservations : l'hôte a pu bloquer son calendrier.

## Pistes d'amélioration

- Utiliser `listings.csv.gz` (chambres, capacité, équipements) pour comparer des logements similaires.
- Étudier l'évolution dans le temps avec les calendriers et les avis.

## Reproduire l'analyse

```bash
git clone https://github.com/mrouillat/airbnb-paris-analysis.git
cd airbnb-paris-analysis
pip install -r requirements.txt
jupyter notebook notebooks/01_exploration.ipynb
```

## Outils

Python, pandas, Plotly, Jupyter.