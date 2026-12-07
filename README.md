# Mini-solveur CSP

Solveur générique de satisfaction de contraintes (CSP) en Python pur, avec comparaison OR-Tools.

## Installation

Python ≥ 3.11 requis. Aucune dépendance pour le solveur lui-même.

```bash
# Solveur seul (bibliothèque standard uniquement)
python -m instances.nqueens 8

# Avec comparaison OR-Tools
pip install -r benchmarks/requirements.txt
```

## Utilisation rapide

```python
from csp.model import Problem
from csp.constraints import BinaryConstraint
from csp.solver import SolverOptions, solve

problem = Problem(
    variables=("x", "y"),
    domains={"x": (1, 2), "y": (1, 2)},
    constraints=(BinaryConstraint("x", "y", lambda x, y: x != y),),
)
result = solve(problem, SolverOptions(propagation=True, heuristics=True, time_limit_s=5.0))
print(result.status, result.assignment, result.stats.nodes)
# SAT {'x': 1, 'y': 2} 1
```

## Commandes principales

```bash
# N-reines : résoudre et afficher la solution
python -m instances.nqueens 8

# Catalogue : vérifier les 9 instances de référence
python -m instances.catalog

# Tests
python -m unittest discover -s tests -v

# Benchmark court (3 instances, 1 répétition)
python -m benchmarks.run --case queens-4 --case sudoku-classic --case triangle-3 --repeats 1

# Campagne complète (9 instances, 5 répétitions, 1 s de limite)
python -m benchmarks.run --repeats 5 --limit 1 --seed 42 --out benchmarks/results.csv
```

## Architecture

| Module | Rôle |
|---|---|
| `csp/model.py` | `Problem` : variables, domaines finis, contraintes |
| `csp/constraints.py` | `BinaryConstraint`, `AllDifferent`, `SumEquals` |
| `csp/solver.py` | Backtracking sur pile explicite, `SolverOptions`, `SolveResult` |
| `csp/propagation.py` | AC-3 pour les binaires, filtrage par singletons et bornes pour les globales |
| `csp/heuristics.py` | MRV, degré, LCV |
| `csp/learning.py` | Mémoire FIFO de nogoods (1 024 par défaut) |
| `instances/` | Générateurs N-reines, Sudoku, coloration, somme |
| `benchmarks/` | Lanceur CSV, adaptateur CP-SAT |

## Fonctionnalités

### Contraintes

- **Binaires** : prédicat pur sur deux variables (`x != y`, `abs(x-y) != k`, …)
- **AllDifferent** : toutes les valeurs d'un groupe distinctes (lignes, colonnes, blocs Sudoku)
- **SumEquals** : somme entière égale à une cible, valeurs négatives autorisées

### Options du solveur (`SolverOptions`)

| Option | Effet |
|---|---|
| `propagation=True` | AC-3 après chaque affectation + filtrage des globales |
| `heuristics=True` | MRV pour choisir la variable, LCV pour ordonner les valeurs |
| `learning=True` | Mémoire de nogoods : élimine les branches déjà prouvées infaisables |
| `time_limit_s=N` | Délai coopératif, renvoie `TIMEOUT` sans preuve d'insatisfiabilité |
| `nogood_limit=N` | Capacité de la mémoire (0 = désactivé) |

### Résultat (`SolveResult`)

- `status` : `SAT`, `UNSAT` ou `TIMEOUT`
- `assignment` : affectation complète vérifiée (uniquement si SAT)
- `stats` : `nodes`, `backtracks`, `elapsed_s`, `nogoods_added`, `nogood_hits`

## Choix de modélisation

**Backtracking sur pile explicite** : évite la limite de récursion Python sur les grandes instances.

**Domaines immuables par branche** : chaque branche copie le dictionnaire de domaines ; la restauration après retour arrière est gratuite (on jette la copie).

**Propagation AC-3 + filtrage simple des globales** : AC-3 sur les binaires ; pour `AllDifferent`, retrait des singletons dans les autres domaines ; pour `SumEquals`, vérification par bornes. Ces filtrages préservent toutes les solutions et restent décidables.

**Nogoods par restriction** : un conflit sur une contrainte binaire produit un nogood de taille 2, ce qui maximise les réutilisations.

## Résultats (campagne, 5 répétitions, limite 1 s, Python 3.13 / macOS arm64)

| Instance | Référence | + Propagation | + Heuristiques | Complet | CP-SAT |
|---|---|---|---|---|---|
| queens-3 (UNSAT) | 0.020 ms | 0.023 ms | 0.040 ms | 0.016 ms | 0.014 ms |
| queens-4 | 0.024 ms | 0.133 ms | 0.084 ms | 0.155 ms | 0.315 ms |
| queens-6 | 0.145 ms | 0.741 ms | 0.876 ms | 1.011 ms | 2.165 ms |
| queens-8 | 0.864 ms | 2.695 ms | 5.856 ms | 2.113 ms | 4.661 ms |
| sudoku-classic | TIMEOUT | 18.8 ms | TIMEOUT | 23.3 ms | **0.661 ms** |
| sudoku-conflict (UNSAT) | 0.032 ms | 0.042 ms | 1.392 ms | 0.182 ms | 0.038 ms |
| triangle-2 (UNSAT) | 0.011 ms | 0.031 ms | 0.032 ms | 0.035 ms | 0.018 ms |
| triangle-3 | 0.008 ms | 0.052 ms | 0.021 ms | 0.062 ms | 0.308 ms |
| sum-negative | 0.005 ms | 0.016 ms | 0.011 ms | 0.018 ms | 0.064 ms |

**Observations clés :**

- **Propagation indispensable pour le Sudoku** : sans elle, le backtracking de référence et les heuristiques seules expirent (espace de recherche trop grand sans réduction de domaines).
- **N-reines : la référence gagne** sur les petites instances. AC-3 et LCV ajoutent un coût par nœud supérieur au gain en élagage pour des instances résolues en < 1 ms.
- **CP-SAT domine le Sudoku** (×28 sur sudoku-classic) grâce à son présolve et à ses propagateurs natifs compilés. Sur les instances rapides (< 1 ms), son overhead de lancement Python efface l'avantage.
- **Heuristiques seules nuisent** parfois : LCV évalue des contraintes à chaque nœud sans réduire les domaines, ce qui coûte plus qu'il n'élimine sur des instances déjà faciles.
- **Apprentissage (nogood)** : réutilisations rares sur ces petites instances ; effet visible uniquement sur sudoku-conflict (–21 % vs propagation seule).

## Scénario de démonstration

```bash
# 1. Instance simple : 4-reines avec affichage
python -m instances.nqueens 4

# 2. Effet de la propagation : sudoku sans vs avec
python -c "
from instances.catalog import catalog
from csp.solver import SolverOptions, solve
inst = next(c for c in catalog() if c.id == 'sudoku-classic')
for prop in (False, True):
    r = solve(inst.problem, SolverOptions(propagation=prop, time_limit_s=1.0))
    print(f'propagation={prop}: {r.status} nodes={r.stats.nodes} t={r.stats.elapsed_s*1000:.1f}ms')
"

# 3. Campagne complète + résumé
python -m benchmarks.run --repeats 5 --limit 1 --seed 42 --out benchmarks/results.csv
```

## Reproduire les mesures

```bash
pip install -r benchmarks/requirements.txt
python -m benchmarks.run --repeats 5 --limit 1 --seed 42 --out benchmarks/results.csv
```

Les CSV produits contiennent les versions Python et OR-Tools, le nom de la machine et le nombre de CPU logiques. Les variantes CSP sont déterministes ; CP-SAT utilise `--seed 42` et un seul worker.
