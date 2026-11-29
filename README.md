# E-commerce · Performance des ventes 2021-2024

Rapport Power BI d'analyse des ventes d'une boutique en ligne internationale (mobilier, fournitures de bureau, technologie) : où se crée la marge, où elle se perd, et ce que coûtent les remises et la livraison.

Le dépôt contient le rapport (`.pbix`), le notebook Python qui prépare les données, et la documentation du modèle et des mesures DAX.

## Données

| | |
|---|---|
| Fichier source | `ecommerce_sales_2021_2024.csv` (non versionné, voir [`data/README.md`](data/README.md)) |
| Volume | 9 994 commandes (une ligne par commande), 789 clients |
| Période | du 1er janvier 2021 au 31 décembre 2024 |
| Couverture | 5 régions, 17 pays, 59 villes ; 3 catégories et 12 sous-catégories |

Le notebook nettoie le CSV, calcule les colonnes dérivées (marge, tranches de remise, délais, statut de rentabilité) et exporte un classeur Excel de trois tables, chargé ensuite dans Power BI.

## Le rapport

Trois pages. Les filtres région et segment de la première page s'appliquent à cette page uniquement.

| Page | Contenu |
|---|---|
| **Vue d'ensemble** | Cinq indicateurs (chiffre d'affaires net, profit, marge, commandes, panier moyen), évolution mensuelle du chiffre d'affaires, chiffre d'affaires par catégorie, marge par sous-catégorie. |
| **Remises et rentabilité** | Marge selon le niveau de remise, part des commandes à perte par catégorie, tableau de rentabilité par sous-catégorie, commandes à perte par sous-catégorie. |
| **Clients et livraison** | Remise moyenne, délai moyen, clients actifs, frais de livraison en % du chiffre d'affaires ; délai moyen par mode d'expédition ; chiffre d'affaires par région. |

![Vue d'ensemble](docs/images/page-1-vue-ensemble.png)

![Remises et rentabilité](docs/images/page-2-remises-rentabilite.png)

![Clients et livraison](docs/images/page-3-clients-livraison.png)

## Principaux résultats

Les chiffres ci-dessous sont recalculés à partir du classeur ; ceux des indicateurs du rapport sont retrouvés à l'identique.

**Une activité stable, sans tendance.** 10,29 M€ de chiffre d'affaires net sur quatre ans, entre 2,48 et 2,66 M€ par an (+4,2 % en 2022, −7,1 % en 2023, +4,6 % en 2024). Profit total de 1,55 M€, soit 15,1 % de marge. Le quatrième trimestre fait 35 % du chiffre d'affaires annuel, avec un pic récurrent en novembre-décembre.

**Au-delà de 15 % de remise, la vente perd de l'argent.** La marge reste entre 14 et 17 % jusqu'à 15 % de remise, puis tombe à −0,7 % sur la tranche 16-20 % et à −7,1 % au-delà de 20 %.

| Tranche de remise | Marge nette |
|---|---|
| Aucune | 16,8 % |
| 1-5 % | 16,4 % |
| 6-10 % | 16,6 % |
| 11-15 % | 14,3 % |
| 16-20 % | −0,7 % |
| > 20 % | −7,1 % |

Les 1 130 commandes remisées à plus de 15 % représentent 747 k€ de chiffre d'affaires pour un profit de −15 k€ (marge de −2,0 %, contre 16,4 % pour le reste). Si ces commandes dégageaient la marge du reste du portefeuille, le gain serait de l'ordre de 138 k€, soit 9 % du profit. C'est une estimation à chiffre d'affaires constant, qui suppose que ces ventes se feraient avec une remise plus faible.

**Le mobilier concentre les pertes.**

| Catégorie | Chiffre d'affaires net | Part du profit | Marge | Commandes à perte |
|---|---|---|---|---|
| Technologie | 6,75 M€ (65,6 %) | 83,9 % | 19,3 % | 44 (1,3 %) |
| Mobilier | 3,32 M€ (32,3 %) | 12,0 % | 5,6 % | 1 182 (36,0 %) |
| Fournitures | 0,21 M€ (2,1 %) | 4,1 % | 30,3 % | 0 |

1 182 des 1 226 commandes à perte sont du mobilier. Les quatre sous-catégories concernées (rangement, chaises, étagères, tables) tournent toutes autour de 5 % de marge. Les fournitures ont la meilleure marge mais un panier moyen de 64 €, contre 1 978 € en technologie : leur poids reste marginal.

**La livraison pèse lourd.** 826 k€ de frais, soit 8,0 % du chiffre d'affaires net et l'équivalent de 53 % du profit. Le mode économique coûte 70 € par commande pour 9,5 jours de délai, le prioritaire 104 € pour 1,5 jour.

| Mode d'expédition | Commandes | Délai moyen | Frais moyens |
|---|---|---|---|
| Économique | 1 497 | 9,5 j | 70 € |
| Standard | 4 959 | 5,0 j | 77 € |
| Express | 2 545 | 2,0 j | 93 € |
| Prioritaire | 993 | 1,5 j | 104 € |

**Ce qui ne discrimine pas.** Les cinq régions tiennent dans un écart de 18 % de chiffre d'affaires (de 1,96 à 2,30 M€) et de 0,9 point de marge (de 14,6 à 15,5 %). La rentabilité se joue sur le mix produit et la politique de remise, pas sur le marché.

Les écarts de marge observés sont des corrélations : les facteurs (catégorie, remise, mode de livraison) ne sont pas isolés les uns des autres.

## Modèle de données

Schéma en étoile : une table de faits, deux dimensions, deux relations.

```
Dim_Calendrier[Date]     1 ──→ N   Fait_Ventes[Date_Commande]
Dim_Clients[ID_Client]   1 ──→ N   Fait_Ventes[ID_Client]
```

| Table | Lignes | Rôle |
|---|---|---|
| `Fait_Ventes` | 9 994 | Une ligne par commande ; porte les mesures. |
| `Dim_Calendrier` | 1 461 | Une ligne par jour, du 01/01/2021 au 31/12/2024. |
| `Dim_Clients` | 789 | Agrégats par client (commandes, chiffre d'affaires, profit, ancienneté, niveau). |

Le modèle compte 24 mesures DAX rangées en cinq dossiers (*Activité*, *Évolution*, *Remises et pertes*, *Livraison*, *Affichage cartes*) et deux colonnes calculées dans `Dim_Calendrier` (libellés français du mois et du trimestre, triés sur leur numéro). Le détail est dans [`docs/modele-donnees.md`](docs/modele-donnees.md).

## Structure du dépôt

```
.
├── dashboard/
│   └── Dashboard_ECommerce.pbix        rapport Power BI (3 pages)
├── notebooks/
│   └── Analyse_ECommerce_PowerBI.ipynb nettoyage, enrichissement, export des 3 tables
├── data/
│   └── README.md                       dictionnaire des données (les fichiers ne sont pas versionnés)
├── docs/
│   ├── modele-donnees.md               modèle, transformations Power Query, mesures DAX
│   └── images/                         captures des trois pages
├── .gitignore
├── LICENSE
└── README.md
```

## Ouvrir le rapport

**Prérequis** : Power BI Desktop (Windows), version récente.

1. Cloner le dépôt et ouvrir `dashboard/Dashboard_ECommerce.pbix`.
2. Le rapport contient ses données (mode Import) : il s'affiche sans autre fichier.
3. Pour **actualiser** les données, le classeur Excel doit être accessible. La source enregistrée dans le rapport est un chemin local au poste d'origine (`PowerBI_ECommerce_2021_2024.xlsx`) : le modifier dans *Accueil › Transformer les données › Paramètres de la source de données*.
4. Pour **régénérer le classeur**, placer `ecommerce_sales_2021_2024.csv` à côté du notebook (ou adapter `FILE_PATH` dans la cellule de chargement) et exécuter `notebooks/Analyse_ECommerce_PowerBI.ipynb`. Dépendances : `pandas`, `numpy`, `openpyxl`, `matplotlib`, `seaborn`.

## Limites

- Les données s'arrêtent au 31 décembre 2024 et ne reflètent pas l'activité courante.
- `Date_Expedition` va jusqu'au 10 janvier 2025 (54 expéditions après la fin du calendrier) : elle n'est pas reliée à `Dim_Calendrier`. Les analyses dans le temps portent sur la date de commande.
- `Dim_Clients[Segment]` reprend le premier segment rencontré pour chaque client ; quatre clients sur 789 en ont deux. Les analyses par segment utilisent `Fait_Ventes[Segment]`.
- Un client commande depuis plusieurs pays (jusqu'à 15, 9 en médiane) : la géographie est un attribut de la commande, pas du client.
- Le préfixe de l'identifiant de commande (par exemple `EU-2024-…`) ne correspond à l'année de la commande que pour 2 544 lignes sur 9 994. Sans incidence : tout s'appuie sur `Date_Commande`.
- Le graphique « Part des commandes à perte par catégorie » n'affiche pas les fournitures : aucune de leurs commandes n'est à perte.
- La table de dates n'est pas marquée comme telle dans le modèle, et les mesures d'évolution (`CA net N-1`, `Évolution du CA`) existent mais ne sont pas affichées dans les pages.
- La provenance du jeu de données n'est pas documentée ; les résultats sont à confirmer sur des données réelles avant toute décision.

## Licence

Projet distribué sous licence MIT : voir le fichier [LICENSE](LICENSE). Cette licence couvre le rapport et le code, pas le jeu de données.
