# Analyse de l'impact du matchmaking sur le churn — Dota 2

**Auteur :** Ludovic Jaccard
**Formation :** HEG Arc, Neuchâtel — Bachelor 3IGPT
**Contexte :** Analyse de données réalisée dans le cadre du travail de bachelor sur l'influence des systèmes de matchmaking algorithmique sur la rétention des joueurs.

---

## Contexte du rapport

Les jeux en ligne compétitifs utilisent des algorithmes de matchmaking pour former des parties équilibrées. Deux approches s'affrontent dans la littérature :

- **SBMM (Skill-Based Matchmaking)** — optimise l'équité des parties en regroupant les joueurs de même niveau (système TrueSkill, Herbrich et al., 2007)
- **EOMM (Engagement-Optimized Matchmaking)** — optimise la rétention en modulant les résultats pour maintenir l'engagement (Chen et al., 2017)

La recherche de Chen et al. (2017) montre que **3 défaites consécutives augmentent le risque de churn de 5.1% contre 2.6–2.7% en conditions normales**. Leur hypothèse centrale : un SBMM mal calibré génère des parties déséquilibrées qui provoquent des séries de défaites, et ces séries poussent les joueurs à arrêter. L'EOMM propose d'intervenir directement sur cette dynamique.

Ce notebook teste empiriquement cette hypothèse sur des données réelles de Dota 2.

---

## Données

Dataset public **OpenDota/YASP** — environ 50 000 matchs joués entre le **5 et le 18 novembre 2015**.

Source : [Dota 2 Matches — Kaggle](https://www.kaggle.com/datasets/devinanzelmo/dota-2-matches)
Les fichiers CSV ne sont pas inclus dans ce dépôt, à télécharger depuis Kaggle et à placer à la racine du projet.

| Fichier | Contenu |
|---------|---------|
| `match.csv` | Métadonnées des matchs (50 K lignes) |
| `players.csv` | Performance par joueur par match (500 K lignes) |
| `player_ratings.csv` | Ratings TrueSkill par joueur (834 K lignes) |

---

## Démarche analytique

### Définition du churn

Le dataset couvre 13 jours, ce qui rend impossible le seuil standard de 14 jours d'inactivité (Kang et al., 2024). On utilise une **fenêtre glissante** :

| Fenêtre | Période | Rôle |
|---------|---------|------|
| Observation | 5–11 nov. | Calculer les séries de défaites |
| Label | 12–18 nov. | Vérifier si le joueur revient |

Un joueur qui a joué dans la fenêtre d'observation (≥ 3 parties) mais pas dans la fenêtre de label est considéré comme **churné**.

### Analyses réalisées

1. **Séries de défaites → churn** : calcul de la série de défaites consécutives à la fin de la fenêtre d'observation, comparaison des taux de churn par groupe
2. **Winrate → churn** : comparaison par quintile de winrate pour contrôler le niveau du joueur
3. **TrueSkill σ → churn** : les joueurs mal calibrés par le SBMM (σ élevé) churent-ils davantage ?
4. **Contrôle du biais d'ancienneté** : le lien σ → churn survit-il quand on neutralise l'expérience du joueur ?

---

## Résultats principaux

### Séries de défaites

| Série de défaites | Taux de churn |
|------------------|--------------|
| 0 | 9.5% |
| 1 | 9.0% |
| 2 | 11.1% |
| 3 | **17.1%** (+79.8%) |

Tendance cohérente avec Chen et al. (2017), mais **non significative statistiquement** (chi² = 7.2, p = 0.21) en raison du faible échantillon (904 joueurs, 90 churns).

### Qualité du matchmaking (TrueSkill σ)

| Quartile σ | σ moyen | Taux de churn |
|-----------|---------|--------------|
| Q1 — bien calibré | 2.2 | 4.0% |
| Q2 | 3.2 | 4.1% |
| Q3 | 4.3 | 10.4% |
| Q4 — mal calibré | 6.4 | **19.7%** |

Association **très significative** (chi² = 42.5, p < 0.001). Les joueurs mal calibrés par le SBMM churent 5× plus que les joueurs bien calibrés.

**Limite :** le σ TrueSkill est fortement corrélé à l'ancienneté du joueur (un joueur nouveau a peu de parties → σ naturellement élevé). On ne peut pas distinguer entièrement l'effet du matchmaking de l'effet de l'expérience sur ce dataset.

---

## Lancer le notebook

```bash
# Activer l'environnement virtuel
source .venv/Scripts/activate   # Windows/bash

# Lancer Jupyter
jupyter notebook churn_losing_streaks.ipynb
```

---

## Références

- Herbrich, R., Minka, T., & Graepel, T. (2007). *TrueSkill™: A Bayesian Skill Rating System*. NIPS.
- Chen, P.-A., Hong, L., & Fang, C. (2017). *EOMM: An Engagement Optimized Matchmaking Framework*. WWW.
- Kang, S. et al. (2024). *Predicting Player Churn in Online Games*. IEEE TGCS.
