# Marvel et DC : camps, sexe et apparitions des personnages de comics

**Équipe :** Rayan FOUNSIE · Statistiques exploratoires · décembre 2026

**Jeu de données :** *super_heros* ([fiche](catalogue/super_heros/FICHE.md))

## Question

On compare les personnages de comics Marvel et DC selon leur camp, leur sexe et leur nombre d'apparitions.

1. Les gentils apparaissent-ils dans plus de numéros que les méchants ?
2. La part des personnages féminins a-t-elle augmenté d'une décennie de création à l'autre ?
3. Marvel et DC ont-ils la même proportion de gentils, de méchants et de neutres ?

## Jeu de données

Personnages Marvel et DC tirés de wikis de fans, collectés par FiveThirtyEight en 2014 (licence CC BY 4.0). Une ligne correspond à un personnage. Après la préparation, il reste 21 145 personnages sur 23 272.

## Reproduire l'analyse

```bash
git clone https://github.com/rayfoun/stats-exploratoires-founsie.git
cd stats-exploratoires-founsie
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **Les gentils apparaissent plus souvent que les méchants.** La médiane est de 6 apparitions contre 3 (moyenne de 36,5 contre 9,2 ; p < 0,001).
2. **La part de personnages féminins a augmenté, de façon irrégulière.** Elle passe de 10,7 % pour les années 1940 à 32,3 % pour les années 2000.
3. **Marvel et DC n'ont pas la même répartition des camps, avec un effet faible.** DC compte 45,1 % de gentils contre 33,7 % chez Marvel (V de Cramér = 0,13).

![Apparitions selon le camp](figures/apparitions_selon_camp.png)

*Les gentils ont une médiane plus haute que les méchants (échelle logarithmique), mais les boîtes se chevauchent largement.*

![Part de personnages féminins par décennie](figures/part_feminins_decennie.png)

*La part de personnages féminins reste sous 20 % jusqu'aux années 1960, puis se situe entre 29 % et 32 % à partir des années 1980.*

![Répartition des camps selon l'univers](figures/camp_selon_univers.png)

*DC compte plus de gentils, Marvel plus de neutres.*

## Limites

- Les données viennent de wikis de fans : les personnages populaires sont mieux renseignés, les résultats ne valent que pour cet échantillon.
- Le camp manque pour 14 % des personnages, plus souvent chez Marvel que chez DC.
- Ce sont des associations, pas des causes : le fichier ne contient pas l'importance des personnages dans les histoires.

## Répartition du travail

Projet réalisé seul.

## Usage de l'IA

J'ai utilisé Claude (Claude Code, dans VS Code) pour ce projet.

- **Code :** L'IA a surtout servi à écrire le code du notebook (préparation, graphiques, tests), à partir de mes instructions et des notebooks du cours. C'est moi qui disais quoi faire, partie par partie, et qui vérifiais les résultats.
- **Analyses :** L'IA m'a aidé à mieux formulé mes interprétations mais ce sont bien mes interprétations.

## Sources

- Données : FiveThirtyEight. *Comic Books Are Still Made By Men, For Men And About Men*, données `comic-characters`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : *lien, et partie du notebook concernée*
