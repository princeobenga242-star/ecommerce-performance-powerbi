# Modèle de données

Documentation du modèle du rapport `dashboard/Dashboard_ECommerce.pbix` : tables, relations, transformations Power Query, colonnes calculées et mesures DAX.

## Tables et relations

```
Dim_Calendrier[Date]     1 ──→ N   Fait_Ventes[Date_Commande]
Dim_Clients[ID_Client]   1 ──→ N   Fait_Ventes[ID_Client]
```

Les deux relations sont de type un-à-plusieurs, avec un filtre qui va de la dimension vers la table de faits. Elles ont été créées à la main : la relation avec le calendrier n'est pas détectée automatiquement à l'import (voir plus bas, la conversion des dates).

| Table | Lignes | Grain |
|---|---|---|
| `Fait_Ventes` | 9 994 | une commande |
| `Dim_Calendrier` | 1 461 | un jour (01/01/2021 → 31/12/2024) |
| `Dim_Clients` | 789 | un client |

`Date_Expedition` n'est pas reliée au calendrier : elle va jusqu'au 10 janvier 2025, au-delà de la dernière date de la table. Les analyses dans le temps utilisent `Date_Commande`.

## Transformations Power Query

Les trois tables sont lues depuis le classeur Excel `PowerBI_ECommerce_2021_2024.xlsx`. Les en-têtes sont promus, puis les types sont fixés.

| Table | Étape | Détail |
|---|---|---|
| `Dim_Calendrier` | Type modifié | `Date` en date ; `Annee`, `Trimestre`, `Mois`, `Semaine_ISO`, `Jour`, `Num_Jour_Semaine`, `Est_Weekend`, `Num_Mois_Annee` en entier ; `Nom_Mois`, `Mois_Court`, `Jour_Semaine`, `Annee_Mois`, `Annee_Trimestre` en texte. |
| `Fait_Ventes` | Type modifié1 | `Date_Commande` et `Date_Expedition` en date. |
| `Dim_Clients` | Type modifié (2e étape) | `Premiere_Commande` et `Derniere_Commande` en date. |

Les dates arrivent d'Excel sous forme de numéros de série (44197 pour le 01/01/2021). Sans cette conversion, aucune relation de date n'est possible.

## Colonnes calculées

Dans `Dim_Calendrier`, pour des libellés français et un tri correct :

| Colonne | Formule | Trié par |
|---|---|---|
| `Mois (libellé)` | `FORMAT(Dim_Calendrier[Date], "mmm", "fr-FR")` | `Mois` |
| `Trimestre (libellé)` | `"T" & Dim_Calendrier[Trimestre]` | `Trimestre` |

Les colonnes d'origine `Nom_Mois` et `Jour_Semaine` sont en anglais (elles viennent de la préparation en Python).

## Mesures

24 mesures dans `Fait_Ventes`, rangées en dossiers d'affichage. Montants en euros sans décimale, pourcentages et délais à une décimale ; l'évolution est signée.

### Activité

| Mesure | Formule |
|---|---|
| `CA net` | `SUM(Fait_Ventes[Ventes_Nettes])` |
| `Profit net` | `SUM(Fait_Ventes[Profit])` |
| `Marge` | `DIVIDE([Profit net], [CA net])` |
| `Commandes` | `DISTINCTCOUNT(Fait_Ventes[ID_Commande])` |
| `Panier moyen` | `DIVIDE([CA net], [Commandes])` |
| `Clients actifs` | `DISTINCTCOUNT(Fait_Ventes[ID_Client])` |
| `Unités vendues` | `SUM(Fait_Ventes[Quantite])` |

### Évolution

| Mesure | Formule |
|---|---|
| `CA net N-1` | `CALCULATE([CA net], SAMEPERIODLASTYEAR(Dim_Calendrier[Date]))` |
| `Évolution du CA` | `DIVIDE([CA net] - [CA net N-1], [CA net N-1])` |

### Remises et pertes

| Mesure | Formule |
|---|---|
| `Remise moyenne` | `AVERAGE(Fait_Ventes[Remise])` |
| `Commandes à perte` | `CALCULATE([Commandes], Fait_Ventes[Profit] < 0)` |
| `Part des commandes à perte` | `DIVIDE([Commandes à perte], [Commandes])` |
| `CA remises fortes` | `CALCULATE([CA net], Fait_Ventes[Remise_Pct] > 15)` |
| `Profit remises fortes` | `CALCULATE([Profit net], Fait_Ventes[Remise_Pct] > 15)` |
| `Marge remises fortes` | `DIVIDE([Profit remises fortes], [CA remises fortes])` |
| `Marge hors remises fortes` | `DIVIDE(CALCULATE([Profit net], Fait_Ventes[Remise_Pct] <= 15), CALCULATE([CA net], Fait_Ventes[Remise_Pct] <= 15))` |

Le seuil de 15 % qui définit les « remises fortes » vient de l'observation : la marge reste positive jusqu'à 15 % de remise et devient négative au-delà.

### Livraison

| Mesure | Formule |
|---|---|
| `Frais de livraison` | `SUM(Fait_Ventes[Cout_Expedition])` |
| `Frais de livraison en % du CA` | `DIVIDE([Frais de livraison], [CA net])` |
| `Délai moyen` | `AVERAGE(Fait_Ventes[Delai_Expedition_Jours])` |

### Affichage cartes

Le visuel « Carte » abrège automatiquement les grands nombres (« 10M € ») sans option pour l'empêcher. Ces cinq mesures renvoient donc du texte déjà formaté et alimentent uniquement les indicateurs de la première page. Pour tout calcul, utiliser les mesures numériques ci-dessus.

| Mesure | Formule |
|---|---|
| `Chiffre d'affaires net` | `FORMAT([CA net], "#,0") & " €"` |
| `Profit réalisé` | `FORMAT([Profit net], "#,0") & " €"` |
| `Marge nette` | `FORMAT([Marge], "0.0%")` |
| `Commandes traitées` | `FORMAT([Commandes], "#,0")` |
| `Panier moyen par commande` | `FORMAT([Panier moyen], "#,0") & " €"` |

## Contrôle des chiffres

Les valeurs affichées par le rapport ont été rapprochées de celles calculées en Python à partir du classeur.

| Indicateur | Rapport | Python |
|---|---|---|
| CA net | 10 288 083 € | 10 288 083,13 € |
| Profit | 1 553 606 € | 1 553 606,06 € |
| Marge | 15,1 % | 15,1 % |
| Commandes | 9 994 | 9 994 |
| Panier moyen | 1 029 € | 1 029,43 € |
| Clients actifs | 789 | 789 |
| Remise moyenne | 7,1 % | 7,1 % |
| Commandes à perte | 1 226 | 1 226 |
| Délai moyen | 4,6 j | 4,6 j |
