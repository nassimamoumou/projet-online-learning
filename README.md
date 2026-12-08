# Projet Online Learning – M2 MIASHS 2026/2027

Prévision en ligne de la température d'huile d'un transformateur électrique (jeu ETTh1).
Groupe : Nassima Moumou, Danielle Tongue Kandeu, Anne-Danielle Babo. Enseignant : Paul Minchella.

## Contenu du dépôt

| Dossier | Contenu |
| --- | --- |
| `docs/` | Sujet du projet, note de cadrage envoyée (PDF et .tex) |
| `docs/cours/` | Notes de cours du prof et slides |
| `data/` | `ETTh1.csv`, copie de secours du fichier officiel |
| `src/` | Code commun (ex. `socle.py`, `evaluation.py`) |
| `notebooks/` | Un notebook par partie, puis `00_main.ipynb` qui enchaîne tout |
| `results/` | Fichiers de prédictions (`preds_point.csv`, `preds_quantile.csv`) |
| `figures/` | Figures du rapport (PDF) |
| `rapport/` | Copie du projet Overleaf pour le rendu |

## Données

Source officielle : https://github.com/zhouhaoyi/ETDataset (fichier `ETT-small/ETTh1.csv`).
Lecture directe dans le code :

```python
import pandas as pd
URL = "https://raw.githubusercontent.com/zhouhaoyi/ETDataset/main/ETT-small/ETTh1.csv"
df = pd.read_csv(URL, parse_dates=["date"]).set_index("date")
```

En cas de problème de connexion, utiliser `data/ETTh1.csv`.

## Installation

```bash
pip install -r requirements.txt
```

## Règles communes

- Découpage de la note de cadrage : échauffement, validation, test ; hyperparamètres choisis sur la validation uniquement.
- Aucune information future dans une prévision (normalisation en ligne).
- Graine 42 partout ; notations du cours.
