# Budget RH 2025 · Effectifs et masse salariale

[English version](README.en.md)

Un rapport Power BI qui transforme cinq fichiers bruts de budget RH en tableau de bord de pilotage : qui le groupe emploie aujourd'hui, qui il prévoit de recruter, ce que cela coûte, et comment les effectifs et les coûts circulent entre les sociétés.

> **À propos des données** — Projet issu d'une mission BI freelance pour un groupe d'assurance et de services financiers. La version publiée ici repose sur des **données anonymisées** (sociétés fictives, départements génériques, montants modifiés), et **aucun fichier de données n'est inclus dans ce dépôt**.

![Couverture](screenshots/00-cover.png)

---

## Les questions auxquelles le rapport répond

| Page | Question |
| --- | --- |
| **Overview** | Combien de personnes employons-nous, combien recrutons-nous, et pour quel coût ? |
| **Hiring** | Quand les recrutements démarrent-ils, dans quelles fonctions et sociétés, et quels départements recrutent le plus ? |
| **Cost** | Comment évolue la masse salariale mensuelle, et quel montant circule entre sociétés via les transferts ? |
| **Outsource** | Combien de prestataires utilisons-nous, à quel tarif, et où ? |

Chaque titre de graphique est **rédigé en DAX à partir des données** (par ex. *« Headcount grows from X to Y, mostly in January »*) : le message reste juste quand on applique un filtre ou qu'on charge les fichiers de l'année suivante.

| | |
| --- | --- |
| ![Vue d'ensemble](screenshots/01-overview.png) | ![Hiring](screenshots/02-hiring.png) |
| ![Cost](screenshots/03-cost.png) | ![Outsource](screenshots/04-outsource.png) |

---

## Architecture

```
 5 fichiers CSV ──► fnLoadCsv ──► requêtes stg_ (nettoyage, non chargées) ──► Dimensions + Faits (chargés) ──► Mesures DAX ──► 4 pages
                  (paramètres)    découpage · dépivotage · typage · dérivation     schéma en étoile              titres dynamiques
```

### ETL dans Power Query (M)

- **Paramètres** – `pFolder`, `pBudgetYear`, `pIncrease` : on change le dossier ou l'année budgétaire, on actualise, rien d'autre à modifier.
- **Fonctions réutilisables** – `fnLoadCsv` (encodage UTF-8 pour le texte thaï), `fnMonthToDate` (`"LY Jul"` → date), `fnSplitDept` (séparation code / libellé), `fnMonthRange` (un contrat → une ligne par mois).
- **Couche de staging** (`stg_*`, chargement désactivé) – nettoie chaque fichier : conversion texte → nombre, dépivotage de 24 colonnes de mois et de 20 colonnes de coûts, conversion des dates, gestion des valeurs vides, et une colonne `Sex` déduite de la civilité, après quoi **les noms sont supprimés** avant d'atteindre le modèle.
- **Couche de présentation** – dimensions et tables de faits construites en combinant les requêtes de staging.

### Modèle de données (schéma en étoile)

```mermaid
erDiagram
    DimDate ||--o{ FactHeadcount : Month
    DimDate ||--o{ FactCost : Month
    DimCompany ||--o{ FactHeadcount : Company
    DimCompany ||--o{ FactCost : Company
    DimDepartment ||--o{ FactHeadcount : "Dept Key"
    DimDepartment ||--o{ FactCost : "Dept Key"
    DimStatus ||--o{ FactHeadcount : Status
    DimStatus ||--o{ FactCost : Status
    DimLevel ||--o{ FactHeadcount : "Employee Level"
    DimCostItem ||--o{ FactCost : "Cost Item"
```

| Table | Granularité | Remarques |
| --- | --- | --- |
| `FactHeadcount` | Mois × Société × Département × Niveau × Statut | Effectifs existants, créations de postes, remplacements, transferts (±1) et prestataires dans une seule table |
| `FactCost` | Mois × Société × Département × Poste de coût × Statut | Coût des effectifs existants (avec augmentation optionnelle), transferts intersociétés, honoraires d'externalisation |
| `DimDepartment` | Société + Code département | Clé composite : un même code département existe dans plusieurs sociétés |
| `DimDate` | Jour | Marquée comme table de dates ; les faits sont liés au premier jour de chaque mois |

### Points clés en DAX

- **Effectif semi-additif** – `HC` renvoie la valeur du dernier mois du contexte au lieu d'additionner les mois.
- **Mesures figées sur une date** – par ex. `Existing HC (Jun 2024)`, `Planned Hires (Dec 2025)`, pour les cartes qui doivent ignorer l'axe temporel.
- **Titres dynamiques** – `TOPN`, `CONCATENATEX` et `ADDCOLUMNS` identifient les sociétés principales, le plus fort mois de croissance ou la fonction dominante, avec un titre neutre de repli quand un filtre rend le constat non pertinent.
- **Contrôles de données intégrés** – par ex. les transferts doivent s'annuler au niveau du groupe ; la carte KPI le confirme, ou affiche une alerte si ce n'est pas le cas.

---

## Design

- Mise en page inspirée du web sur un canevas 1920 × 1080 : bandeau avec navigation entre pages et filtres, ligne de KPI, tuiles de type « bento ».
- Thème personnalisé (fond gris clair, tuiles blanches arrondies, séries bleu-vert / vert / bleu pâle avec la même signification sur toutes les pages).
- Une tuile sombre mise en avant par page, des titres qui énoncent le constat et des sous-titres descriptifs.

---

## Fichiers d'entrée attendus (non inclus)

| Fichier | Granularité | Colonnes principales |
| --- | --- | --- |
| `HR Existing Load.csv` | Un salarié (photo mensuelle) | Société, division, département (effectifs et coûts), matricule, nom, niveau, dates d'entrée, 20 colonnes de coûts mensuels |
| `HR Headcount Input for Budget Load.csv` | Un poste prévu | Département, société, section, niveau, groupe de fonction (Front / Middle / Support), mois de démarrage, type de contrat, statut (New / Replace) |
| `HR Headcount Transfer Load_2025.csv` | Un poste transféré | Département, société, poste, statut RH, type de contrat, 24 colonnes de mois (±1) |
| `HR Manual load by Account.csv` | Département × compte comptable | Société, département, compte, libellé, type de contrat, 24 colonnes de mois (montants) |
| `HR Outsource Input Load.csv` | Un contrat de prestation | Département, société, description, nombre de prestataires, mois de début, mois de fin, tarif mensuel |

Les mois sont libellés `LY Jan … LY Dec` (année précédente) et `Jan … Dec` (année budgétaire). Les fichiers sont encodés en UTF-8 et contiennent du texte en thaï.

---

## Ouvrir le projet

1. Clonez le dépôt et ouvrez **`HR Budget.pbip`** dans Power BI Desktop.
2. Dans **Transformer les données → Gérer les paramètres**, renseignez `pFolder` avec le dossier contenant les cinq fichiers CSV ci-dessus, et `pBudgetYear` avec l'année budgétaire.
3. Cliquez sur **Actualiser**.

Sans les fichiers de données, le rapport s'ouvre avec des visuels vides ; les captures d'écran ci-dessus le montrent alimenté.

---

## Structure du dépôt

```
├── HR Budget.pbip
├── HR Budget.SemanticModel/   # tables, Power Query (M), mesures DAX, relations
├── HR Budget.Report/          # pages, visuels, mise en forme
└── screenshots/
```

## Outils

Power BI Desktop · Power Query (M) · DAX · format Power BI Project (PBIP) pour le versionnage

## Auteur

**Phichet Phuangkaeo** — BI et analyse de données · [phuangkaeo.vercel.app](https://phuangkaeo.vercel.app)
