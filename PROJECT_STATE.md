# État du projet CSP

## Reprise
- Lots 0–7 validés. Revue finale à faire.
- Première action : lancer la revue finale (cohérence exigences/code/tests/résultats).
- Modèle conseillé pour la revue : GPT-6.2 Astra · Medium.

## Avancement
- Lot 0 validé. Contrat dans CONTRACT.md.
- Lot 1 validé. Modèle et backtracking dans csp/, N-reines dans instances/, tests dans tests/test_reference.py.
- Lot 2 validé. AC-3 et filtrage globales dans csp/propagation.py, tests dans tests/test_propagation.py.
- Lot 3 validé. MRV, degré, LCV dans csp/heuristics.py, tests dans tests/test_heuristics.py.
- Lot 4 validé. Nogoods FIFO dans csp/learning.py, tests dans tests/test_learning.py.
- Lot 5 validé. Neuf instances déterministes dans instances/catalog.py, tests dans tests/test_instances.py.
- Lot 6 validé. Campagne complète avec CP-SAT dans benchmarks/results.csv et benchmarks/summary.txt.
- Lot 7 validé. README.md avec installation, commandes, architecture, résultats et scénario de démonstration.

## Décisions
- Python >= 3.11, bibliothèque standard. Backtracking sur pile explicite.
- Domaines immuables (tuples) copiés par branche ; restauration gratuite.
- AC-3 sur binaires ; filtrage par singletons et bornes pour les globales.
- LCV évalue les contraintes partagées sur une affectation partielle provisoire.
- Nogoods FIFO, capacité 1 024, réinitialisés à chaque appel. Preuve = restriction au périmètre de la contrainte violée, ou toutes les décisions actives si contradiction par propagation.
- OR-Tools installé sur Python 3.13 / macOS arm64 avec --break-system-packages.

## Validation
- 25 tests passent : `python -m unittest discover -s tests -v` (Python 3.13 / macOS).
- Campagne complète : `python -m benchmarks.run --repeats 5 --limit 1 --seed 42 --out benchmarks/results.csv`. Aucun désaccord SAT/UNSAT. Deux TIMEOUT attendus (sudoku-classic sans propagation).
- Résultats dans benchmarks/results.csv et benchmarks/summary.txt (commit 79a09d7).
- Démonstration vérifiée : nqueens 4, contraste propagation sudoku (877 k → 81 nœuds).

## Blocages et questions
- À confirmer auprès de l'enseignant : énoncé officiel, version Python imposée, portée de sum, filtrage simple des globales accepté, définition de l'apprentissage léger.
