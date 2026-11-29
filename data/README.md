# Données

Les fichiers de données ne sont pas versionnés (voir `.gitignore`). Ce document décrit leur structure.

## Chaîne de préparation

```
ecommerce_sales_2021_2024.csv  ──►  notebooks/Analyse_ECommerce_PowerBI.ipynb  ──►  PowerBI_ECommerce_2021_2024.xlsx
   (source, 19 colonnes)              nettoyage + enrichissement                       (3 onglets, lus par Power BI)
                                                                                    + Fait_Ventes_PowerBI.csv (copie de secours)
```

Le fichier source est un CSV UTF-8 avec BOM, séparateur point-virgule, 9 994 lignes. Le notebook contrôle les valeurs manquantes (aucune), les doublons (aucun), la cohérence des montants (`Ventes_Nettes` = `Ventes_Brutes` × (1 − `Remise`) à 0,01 € près, écart dû aux arrondis) et des dates (`Date_Expedition` ≥ `Date_Commande` sur toutes les lignes), puis ajoute 22 colonnes dérivées. Dix contrôles de qualité sont passés en fin de préparation.

## `Fait_Ventes` : 9 994 lignes, 41 colonnes

Une ligne par commande (`ID_Commande` est unique).

**Colonnes du fichier source (19)**

| Colonne | Description |
|---|---|
| `ID_Commande` | Identifiant de la commande (`AP-2021-000001`). |
| `Date_Commande`, `Date_Expedition` | Dates de commande et d'expédition. |
| `Mode_Expedition` | Économique, Standard, Express ou Prioritaire. |
| `ID_Client` | Identifiant du client (`CL-66057`). |
| `Segment` | Particulier, Bureau à domicile ou Entreprise. |
| `Region`, `Pays`, `Ville` | Géographie de la commande : 5 régions, 17 pays, 59 villes. |
| `Categorie`, `Sous_Categorie` | 3 catégories (Technologie, Mobilier, Fournitures) et 12 sous-catégories. |
| `Prix_Unitaire`, `Quantite` | Prix unitaire en euros et quantité commandée (1 à 10). |
| `Remise` | Remise accordée, en fraction (0 à 0,30). |
| `Ventes_Brutes`, `Ventes_Nettes` | Montants avant et après remise, en euros. |
| `Profit` | Profit de la commande, en euros ; négatif pour une vente à perte. |
| `Cout_Expedition` | Frais de livraison, en euros. |
| `Mode_Paiement` | Carte bancaire, PayPal, Virement ou Contre-remboursement. |

**Colonnes calculées par le notebook (22)**

| Colonne | Description |
|---|---|
| `Remise_Pct` | Remise en pourcentage. |
| `Montant_Remise` | `Ventes_Brutes` − `Ventes_Nettes`. |
| `Marge_Pct` | `Profit` / `Ventes_Nettes` × 100. |
| `Cout_Total` | `Ventes_Nettes` − `Profit` (inclut les frais d'expédition). |
| `Ratio_Expedition_Pct` | `Cout_Expedition` / `Ventes_Nettes` × 100. |
| `Delai_Expedition_Jours` | `Date_Expedition` − `Date_Commande`, en jours. |
| `Annee`, `Mois`, `Nom_Mois`, `Trimestre`, `Trimestre_Label`, `Annee_Trimestre`, `Annee_Mois`, `Semaine`, `Jour_Semaine`, `Num_Jour_Semaine`, `Est_Weekend` | Décomposition de `Date_Commande`. |
| `Tranche_Remise` | Aucune, 1-5 %, 6-10 %, 11-15 %, 16-20 %, > 20 %. |
| `Tranche_Montant` | < 50 €, 50-200 €, 200-500 €, 500-1K €, 1K-5K €, > 5K €. |
| `Statut_Rentabilite` | Rentable, Neutre ou À perte. |
| `Niveau_Marge` | Négatif, Faible (0-10 %), Moyen (10-20 %), Bon (20-30 %), Excellent (> 30 %). |
| `Performance_Expedition` | Rapide (1-2 j), Normal (3-5 j), Lent (6-7 j), Très lent (> 7 j). |

## `Dim_Clients` : 789 lignes, 12 colonnes

| Colonne | Description |
|---|---|
| `ID_Client` | Clé de la table. |
| `Segment` | Premier segment rencontré pour le client (quatre clients ont deux segments). |
| `Nb_Commandes`, `CA_Total`, `Profit_Total`, `Panier_Moyen` | Agrégats par client. |
| `Premiere_Commande`, `Derniere_Commande` | Dates extrêmes des commandes du client. |
| `Nb_Pays` | Nombre de pays distincts parmi ses commandes. |
| `Remise_Moy` | Remise moyenne, en pourcentage. |
| `Anciennete_Jours` | Écart entre la dernière commande du client et la dernière date du jeu de données. |
| `Segment_Valeur` | Quartile de chiffre d'affaires total par client : Bronze, Silver, Gold ou Platinum (environ 197 clients chacun). |

## `Dim_Calendrier` : 1 461 lignes, 14 colonnes

Une ligne par jour du 1er janvier 2021 au 31 décembre 2024 : `Date`, `Annee`, `Trimestre`, `Mois`, `Nom_Mois`, `Mois_Court`, `Semaine_ISO`, `Jour`, `Jour_Semaine`, `Num_Jour_Semaine`, `Est_Weekend`, `Annee_Mois`, `Annee_Trimestre`, `Num_Mois_Annee`.

## Remarques

- Les identifiants clients sont des codes sans autre information personnelle : le jeu de données ne contient ni nom, ni adresse, ni coordonnées.
- Les montants sont exprimés en euros.
- Le notebook lit le CSV et écrit ses exports dans son dossier courant : placer le CSV à côté du notebook, ou modifier `FILE_PATH`.
