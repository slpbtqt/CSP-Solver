# État du projet CSP

## Reprise
- Lot 6 réalisé pour les variantes CSP. Validation CP-SAT bloquée par l’installation d’OR-Tools. Modèle utilisé et recommandé pour lever ce blocage : GPT-6.2 Sol · Medium.
- Première action de reprise. Installer benchmarks/requirements.txt avec un Python compatible ayant accès aux paquets, puis relancer le contrôle court et la campagne sans `--allow-missing-ortools`. Après validation, reprendre au lot 7 avec GPT-6.2 Sol · Low pour documenter les mesures.
- Dépôt Git local initialisé sur master, sans commit. Les fichiers du projet restent non suivis.

## Avancement
- Lot 0 validé. Le contrat figure dans CONTRACT.md.
- Lot 1 validé. Modèle et recherche dans csp/, instance et commande dans instances/nqueens.py, tests dans tests/test_reference.py. CONTRACT.md reflète la disponibilité du modèle binaire. .gitignore exclut les caches Python.
- Lot 2 validé. Modifications dans csp/constraints.py, csp/model.py et csp/solver.py. Ajouts de csp/propagation.py et tests/test_propagation.py. Contrat et journal mis à jour.
- Lot 3 validé. Heuristiques dans csp/heuristics.py et intégration dans csp/solver.py. Tests ciblés dans tests/test_heuristics.py et oracle étendu dans tests/test_propagation.py. Contrat et journal mis à jour.
- Lot 4 validé. Mémoire dans csp/learning.py, intégration et compteurs dans csp/solver.py, tests dans tests/test_learning.py et extension de tests/test_propagation.py. Contrat et journal mis à jour.
- Lot 5 validé. instances/catalog.py expose neuf instances déterministes et leurs vérificateurs indépendants. tests/test_instances.py couvre les statuts attendus et les affectations invalides. Journal mis à jour.
- Lot 6 partiellement validé. Lanceur, adaptateur CP-SAT, dépendance et protocole dans benchmarks/. Les résultats locaux sont dans smoke.csv, results.csv et summary.txt.
- Lot 7 et revue finale à faire.

## Décisions
- Le brief est la seule source disponible. Aucun énoncé officiel ni AGENTS.md applicable trouvé.
- Python >= 3.11, bibliothèque standard et domaines entiers ordonnés. Le modèle copie les entrées et expose des domaines immuables.
- Le backtracking de référence utilise une pile explicite pour éviter la limite de récursion. Une contrainte binaire est vérifiée dès que sa seconde variable est affectée, en respectant l’ordre des arguments du prédicat.
- Les compteurs suivent CONTRACT.md. Une valeur rejetée compte comme un essai. Un cadre épuisé compte comme un retour arrière. Une expiration ne compte pas comme un épuisement.
- Modèle utilisé au lot 1 : GPT-6.2 Sol. Niveau de réflexion non confirmé.
- Modèle disponible utilisé au lot 2 : GPT-6 Astra. Filtrage simple par singletons et bornes, avec file de réactivation commune et copies de domaines par branche.
- Lot 3 réalisé avec GPT-6.2 Sol. LCV compte les valeurs immédiatement incompatibles chez les voisins. Les globales contribuent selon les violations détectables sur une affectation partielle.
- Lot 4 réalisé avec GPT-6 Astra disponible dans cette session. Mémoire FIFO de 1 024 nogoods par défaut, réglable et réinitialisée à chaque appel. Preuves par restriction à une contrainte violée ou ensemble des décisions actives après contradiction par propagation. Contrats et compteurs détaillés dans CONTRACT.md.

## Validation
- Lot 6. `& $cspPython -B -m benchmarks.run --case queens-4 --case sudoku-classic --case triangle-3 --repeats 1 --out benchmarks/smoke.csv --allow-missing-ortools` a validé le lancement sur les trois familles. La campagne `& $cspPython -B -m benchmarks.run --repeats 5 --limit 1 --seed 42 --out benchmarks/results.csv --allow-missing-ortools` consigne 225 mesures CSP et 45 lignes CP-SAT bloquées. Dix expirations CSP sur le Sudoku classique, cinq en référence et cinq avec heuristiques seules. Aucun désaccord SAT/UNSAT entre résultats conclusifs. Suite unittest de 25 tests réussie.
- Lot 5 réalisé avec GPT-6.2 Astra. La commande `& $cspPython -B -m instances.catalog` a produit neuf lignes JSON avec identifiant, famille, paramètres, statut et affectation. Six solutions vérifiées. Trois contradictions attendues pour N = 3, la grille aux indices incompatibles et le triangle à deux couleurs. La suite unittest ci-dessous passe ses 25 tests.
- git init a réussi. git status --short --branch --untracked-files=all confirme l’absence de commit et la présence des fichiers attendus.
- L’exécutable Python livré avec Unity annonce Python 3.13.3. Les commandes suivantes ont été exécutées dans PowerShell depuis la racine du dossier, avec le chemin explicite de cet exécutable.

```powershell
$cspPython = 'C:/Program Files/Unity/Hub/Editor/6000.6.10f1/Editor/Data/PlaybackEngines/WebGLSupport/BuildTools/Emscripten/python/python.exe'
& $cspPython -B -m unittest discover -s tests -v
& $cspPython -B -m instances.nqueens 4
& $cspPython -B -m instances.nqueens 3
```

- Quatorze tests réussis avec la commande unittest ci-dessus après le lot 2. Comparaison de 150 problèmes déterministes à une énumération exhaustive, avec et sans propagation, et contrôle de conservation de toutes leurs solutions.
- Tests ciblés réussis pour les arcs dans les deux sens, contraintes multiples, point fixe mixte, singletons égaux, sommes négatives et domaines non contigus, restauration des branches, scopes vides et expiration pendant la propagation.
- Dix-huit tests réussis après le lot 3 avec la commande unittest ci-dessus. Les 150 problèmes concordent avec l’oracle exhaustif pour les quatre combinaisons de propagation et heuristiques. Les tests ciblés couvrent MRV, le degré, LCV, les égalités stables et le délai pendant LCV.
- Vingt-trois tests réussis après le lot 4 avec la commande unittest ci-dessus. Les 150 problèmes concordent sur huit configurations (propagation, heuristiques, apprentissage). Chaque nogood recueilli est incompatible avec toutes les solutions exhaustives.
- Validation ciblée du lot 4 réussie pour réutilisation effective (un ajout et une réutilisation), inclusion partielle, nouvelle mémoire à chaque appel, éviction FIFO, doublons, capacité zéro, preuves issues de propagation et absence d’apprentissage sur TIMEOUT.
- N = 4 renvoie SAT avec les lignes (1, 3, 0, 2) en ordre de colonnes, vérifiées indépendamment. N = 3 renvoie UNSAT.

## Blocages et questions
- OR-Tools absent de Python 3.13.3. L’installation ciblée avec pip a échoué et PyPI était inaccessible via le proxy local. L’adaptateur CP-SAT reste à exécuter. Aucune durée CP-SAT dans les résultats actuels.
- L’alias python du Microsoft Store ne lance aucun interpréteur. Le chemin Unity ci-dessus fonctionne pour les tests du projet.
- À confirmer auprès de l’enseignant : énoncé officiel, version Python imposée, portée de sum (égalité entière retenue), acceptation d’un filtrage simple des globales et définition de l’apprentissage léger (mémoire bornée de nogoods proposée par le brief).
