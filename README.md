# Impact du Changement Climatique sur les Rendements du Blé Tendre Européen (1995–2023)

[![R](https://img.shields.io/badge/Language-R-276DC3?style=flat&logo=r&logoColor=white)](https://www.r-project.org/)
[![LaTeX](https://img.shields.io/badge/Typesetting-LaTeX-008080?style=flat&logo=latex&logoColor=white)](https://www.latex-project.org/)
[![Econometrics](https://img.shields.io/badge/Method-Panel%20Data%20Econometrics-success)]()

## 📋 Présentation du projet

Réalisé dans le cadre du Master 1 *Économie de l'Entreprise et des Marchés* (parcours *Quantification et Analyse Économique*) à l'Université Marie & Louis Pasteur (Besançon), ce projet d'étude économétrique répond à une étude de cas pour l'entreprise fictive **AgriYield**.

**Problématique :** Dans quelle mesure les chocs climatiques (extrêmes thermiques et régimes de précipitations) affectent-ils la productivité du blé tendre dans l'Union européenne, et quels leviers d'adaptation (investissements, intrants) permettent d'en atténuer les effets ?

* **Auteures :** Amandine Angonnet, Salimata Doucoure, Sarah-Myriam Ouattara, Alix Vermot Petit Outhenin
---

## 🗄️ Données et Périmètre

L'étude repose sur un **panel pays-année** couvrant la période **1995–2023** ($N = 10$ pays, $T = 29$ ans, soit 289–290 observations) pour les dix principaux producteurs européens de blé tendre : *Allemagne, Bulgarie, Espagne, France, Hongrie, Italie, Lituanie, Pologne, Roumanie et Tchéquie*.

| Catégorie | Variables mobilisées | Sources |
| :--- | :--- | :--- |
| **Productivité & Structure** | Rendement ($kg/ha$), Surface cultivée ($ha$) | FAOSTAT |
| **Variables Climatiques** | Précipitations cumulées ($mm$), Jours chauds ($\ge 30^\circ\text{C}$), Jours froids ($< 0^\circ\text{C}$) — *agrégés à l'année, sur 3 trimestres (Jan-Sept) et sur 2 trimestres (Jan-Juin)* | World Bank Climate Knowledge Portal |
| **Leviers d'Adaptation & Intrants** | Formation Brute de Capital Fixe (FBCF), Irrigation, Engrais (Azote, Phosphate, Potasse), Pesticides (Herbicides, Fongicides, Insecticides) | FAOSTAT |

---

## 📈 Méthodologie Économétrique

Afin de contrôler l'hétérogénéité structurelle inobservable entre pays (qualité des sols, organisation agraire) tout en testant la sensibilité aux fenêtres phénologiques du blé (tallage, floraison, remplissage du grain), trois spécifications ont été estimées :

1. **Modèle 1 (Référence) :** Variables climatiques annuelles.
2. **Modèle 2 (Croissance & Remplissage) :** Agrégation climatique sur les **3 premiers trimestres** (Janvier–Septembre).
3. **Modèle 3 (Phases critiques précoces) :** Agrégation climatique sur les **2 premiers trimestres** (Janvier–Juin).

**Protocole d'estimation sous R :**
* Comparaison des modèles *Pooling*, *Effets Fixes (Within)* et *Effets Aléatoires*.
* Sélection du modèle à **effets aléatoires** validée par les tests de Breusch-Pagan et de Hausman.
* Correction des erreurs standards de manière robuste à l'hétéroscédasticité et à l'autocorrélation intra-panel (**estimateur HC1**).

---

## 🔍 Principaux Résultats

* **Vulnérabilité aux extrêmes thermiques :** Les jours de gel ($<0^\circ\text{C}$) et les vagues de chaleur ($\ge 30^\circ\text{C}$) durant les deux premiers trimestres pénalisent fortement et significativement les rendements (respectivement $-36,2\text{ kg/ha}$ et $-245,0\text{ kg/ha}$ par jour supplémentaire).
* **Rôle nuancé des précipitations :** Positives à l'échelle annuelle ($+1,24\text{ kg/ha}$ par mm), leur effet s'estompe lors des phases sensibles (floraison/maturation) en raison des risques de maladies fongiques.
* **Leviers d'adaptation :** L'apport en **azote** et la **modernisation du capital (FBCF)** soutiennent significativement les rendements, tandis que les engrais phosphatés présentent un effet négatif (liens de colinéarité ou surdosage). L'irrigation et les pesticides n'affichent pas d'effet marginal significatif à cette échelle agrégée.

---

## 📂 Structure du dépôt

```text
├── data/               # Base de données harmonisée (CSV)
├── scripts/            # Scripts R (nettoyage, dataviz, estimations panel & tests)
├── report/             # Rapport complet au format PDF et sources LaTeX (.tex)
└── README.md           # Documentation du projet
