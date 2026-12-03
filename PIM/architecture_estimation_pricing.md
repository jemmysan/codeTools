# Architecture Technique — Module Estimation & Pricing (`pim`)

## Sommaire

1. [Arborescence des fichiers](#1-arborescence-des-fichiers)
2. [Pipeline de calcul d'un produit](#2-pipeline-de-calcul-dun-produit)
3. [Communication Frontend, Backend et Base de données](#3-communication-frontend-backend-et-base-de-données)
4. [Endpoints principaux](#4-endpoints-principaux)

---

## 1. Arborescence des fichiers

```text
pim/
├── backend/
│   ├── estimation_engine.py              # Cœur métier : barèmes, détection CPU/gamme/vélocité, calcul prix, réparation & allocation achat
│   ├── market_matching.py                # Normalisation configs (CPU/RAM/SSD) & agrégation des annonces eBay Pro (contrôle de cohérence)
│   ├── condition_analyzer.py             # Analyse textuelle des notes d'état & normalisation % batterie → malus cosmétique + pièces à changer
│   ├── supplier_transform.py             # Pipeline d'import fournisseur (partage _is_windows11_compatible comme source unique de vérité OS)
│   ├── routes_estimation.py              # Endpoints FastAPI (estimation unitaire/lot, règles gamme, configuration barèmes, export)
│   ├── scripts/
│   │   ├── check_py311.py                # Gate de compatibilité syntaxique Python 3.11.9 (cible Render)
│   │   └── comparer_reglages_lots_reels.py # Audit comparatif (alpha, plancher, décote âge) sur lots réels CSV
│   └── tests/
│       ├── test_estimation_cpu_gaming.py # CPU Apple/Celeron/Pentium, gamme gaming, cohérence prix, anti-faux positifs W11
│       ├── test_estimation_repair_age.py # Génération CPU, décote âge/W11, coûts de réparation fixes par modèle
│       ├── test_lot_allocation.py        # Répartition du budget d'achat (compression alpha, plancher, poids réparation)
│       ├── test_repair_matrix.py         # Matrice paramétrique de coûts de réparation
│       ├── test_market_price.py          # Matching eBay Pro & seuils d'écart marché
│       └── test_supplier_transform.py    # Cohérence import OS ↔ moteur d'estimation
└── frontend/
    └── src/
        └── components/                   # (ou pages/estimation selon la structure de src)
            ├── EstimationLotDetail.js    # Vue détaillée d'un lot : tableau produits, badges gamme/W11, marges & allocation achat
            └── EstimationRulesSection.js # Interface admin : gestion des règles MongoDB gamme_rules & coefficients
```

### Rôle de chaque fichier backend

| Fichier | Rôle |
|---|---|
| `estimation_engine.py` | Cœur métier : barèmes, détection CPU / gamme / vélocité, calcul du prix, réparation et allocation du prix d'achat |
| `market_matching.py` | Normalisation des configurations (CPU, RAM, SSD) et agrégation des annonces eBay Pro pour le contrôle de cohérence |
| `condition_analyzer.py` | Analyse du texte des notes d'état et normalisation du % de batterie, d'où un malus cosmétique et les pièces à changer |
| `supplier_transform.py` | Pipeline d'import fournisseur. Partage `_is_windows11_compatible` : source unique de vérité pour la compatibilité OS |
| `routes_estimation.py` | Endpoints FastAPI : estimation unitaire ou de lot, règles de gamme, configuration des barèmes, export |

---

## 2. Pipeline de calcul d'un produit

Le calcul (dans `estimation_engine.py`) suit une chaîne déterministe en **7 étapes**.

| # | Étape | Résultat |
|---|---|---|
| 1 | Extraction et normalisation des specs | Clé de barème, génération CPU, compatibilité W11 |
| 2 | Détection de la gamme | Gamme et coefficient associé |
| 3 | Ajustements matériels | Correctifs RAM, stockage, écran, GPU |
| 4 | Grade et vélocité | Coefficient de grade, bonus vélocité |
| 5 | Décote âge / W11 et condition cosmétique | Décotes et malus |
| 6 | Coût de remise en état | Montant fixe en euros |
| 7 | Contrôle marché eBay Pro et allocation d'achat | Indicateur « à vérifier », prix d'achat réparti |

### Étape 1. Extraction et normalisation des specs

| Fonction | Rôle | Exemples |
|---|---|---|
| `_extract_cpu_key(processor)` | Clé de barème | `apple_m3`, `i7_11+`, `ryzen7_5+`, `pentium`, `celeron`, `autre` |
| `_extract_cpu_generation(processor)` | Génération entière | i5-8250U → 8 ; Ryzen 5 5500U → 11 ; Apple M1 → `None` |
| `_is_windows11_compatible(processor, generation)` | Compatibilité Windows 11 | voir tableau ci-dessous |

Résultat de `_is_windows11_compatible` :

| Valeur | Cas concernés |
|---|---|
| `True` | Intel génération 8 ou plus, Core Ultra, Ryzen 2000+ |
| `False` | Intel génération inférieure à 8, AMD série A / Athlon / FX |
| `None` | Apple Silicon, Celeron / Pentium, Xeon non daté |

### Étape 2. Détection de la gamme (`detect_gamme`, 3 couches)

| Couche | Source | Règle | Coefficient |
|---|---|---|---|
| 1 | Règles dynamiques en base MongoDB (`gamme_rules`) | Triées par `priority` décroissante, puis par longueur du mot-clé | Selon la règle |
| 2 | Heuristiques de repli | Apple / Workstation → `premium_business` | × 1,10 |
| 2 | Heuristiques de repli | Châssis ROG / Legion / Omen / Victus / Nitro, etc. → `gaming` | × 1,08 |
| 3 | Inconnu | `is_reconnu = False` (badge `?` dans l'interface) | × 0,95 |

### Étape 3. Ajustements matériels (`specs_adj`)

| Critère | Ajustement |
|---|---|
| RAM | Selon la capacité |
| Stockage | Capacité et type (NVMe vs SATA) |
| Écran de 15" ou plus | + 3 % |
| Écran de 17" ou plus | + 5 % |
| GPU dédié (NVIDIA / RTX / GTX / Quadro / Radeon) | + 15 % |

### Étape 4. Grade et vélocité

| Élément | Règle |
|---|---|
| `COEFF_GRADE` | A : × 1,00 ; B : × 0,88 ; C : × 0,75 |
| `detect_velocite` | Bonus rapide × 1,05, **uniquement** si génération récente **et** châssis business **et** RAM de 16 Go ou plus |

### Étape 5. Décote âge / Windows 11 et condition cosmétique

| Élément | Règle |
|---|---|
| Décote âge | − 3 % par génération sous `(génération courante − 2)`, plafonnée à − 25 % |
| Décote W11 | − 20 %, uniquement si `w11_compatible is False` |
| Malus cosmétique | Issu de `condition_analyzer.py`, hors pièces à remplacer |

### Étape 6. Coût de remise en état (montant fixe en €)

Hiérarchie, de la plus prioritaire à la moins prioritaire :

1. **Médiane eBay** : prix médian de la pièce observée, avec au moins 3 annonces.
2. **Matrice paramétrique** `DEFAULT_REPAIR_MATRIX` : base composant × facteur gamme × génération × écran, plus 15 € de main-d'œuvre.
3. **Override manuel** de l'opérateur (`cout_reparation_override`).

### Étape 7. Contrôle marché eBay Pro et allocation d'achat

| Élément | Règle |
|---|---|
| Prix recommandé | Reste le prix du barème |
| Indicateur « à vérifier » | Levé si au moins 4 annonces eBay Pro à la configuration exacte existent **et** que l'écart dépasse 15 % |
| `allocate_purchase_price` | Répartit le budget fournisseur sur un lot complet |

Paramètres de `allocate_purchase_price` :

| Paramètre | Valeur |
|---|---|
| Alpha (α) | 0,40 |
| Plancher | 35 % du prix moyen |
| Poids de réparation | 30 % |

---

## 3. Communication Frontend, Backend et Base de données

```text
[React Frontend]                    [FastAPI Backend]                     [MongoDB / Externes]

EstimationLotDetail.js   ──HTTP──►  routes_estimation.py
EstimationRulesSection.js             ├──► estimation_engine.py   ◄────►  Collection `gamme_rules`
                                      ├──► condition_analyzer.py          Collection `estimation_config`
                                      ├──► market_matching.py     ◄────►  Collecte annonces eBay Pro
                                      └──► supplier_transform.py          Collections `lots` / `produits`
```

| Composant | Rôle |
|---|---|
| `EstimationLotDetail.js` | Affichage et pilotage d'un lot (produits, badges, marges, allocation) |
| `EstimationRulesSection.js` | Administration des règles de gamme et des coefficients |
| `routes_estimation.py` | Point d'entrée unique côté API, appelle les modules métier |
| Collection `gamme_rules` | Règles de détection de gamme (couche 1) |
| Collection `estimation_config` | Coefficients et paramètres de calcul |
| Collections `lots` / `produits` | Données des lots fournisseurs et de leurs lignes |
| Annonces eBay Pro | Source externe pour le contrôle de cohérence des prix |

---

## 4. Endpoints principaux

Tous les endpoints sont dans `backend/routes_estimation.py`.

### Simulation et calcul de lot

| Méthode | Route | Rôle |
|---|---|---|
| `POST` | `/api/estimation/...` | Lance l'estimation d'un produit unitaire ou de toutes les lignes d'un lot fournisseur, avec ou sans budget d'achat à répartir |
| `GET` | `/api/estimation/lots/{lot_id}` | Détail chiffré d'un lot : prix recommandés, coûts de réparation détaillés, alertes eBay Pro, indicateur d'achat global (acheter / négocier / passer) |

### Paramétrage et règles métier

| Méthode | Route | Rôle |
|---|---|---|
| `GET` `POST` `PUT` `DELETE` | `/api/estimation/gamme-rules` | CRUD des règles de détection de gamme stockées dans MongoDB (couche 1) |
| `GET` `PUT` | `/api/estimation/config` | Lecture et mise à jour des coefficients (`GAMME_COEFFS`, `COEFF_GRADE`, matrice de réparation, seuils de décote) |

### Surcharges opérateur (overrides)

| Méthode | Route | Rôle |
|---|---|---|
| `PATCH` | `/api/estimation/...` | Permet à l'acheteur de forcer manuellement, sur une ligne précise, une gamme (`gamme_override`) ou un coût de réparation (`cout_reparation_override`) |
