# Contrat du solveur CSP

Le modèle binaire et le solveur de référence sont disponibles au lot 1.
Les contraintes globales et la propagation sont disponibles au lot 2.
Les heuristiques MRV, degré et LCV sont disponibles au lot 3.
La mémoire de nogoods est disponible au lot 4.
Le moteur utilise la bibliothèque standard, avec Python >= 3.11.
OR-Tools restera une dépendance optionnelle du module de comparaison.

## Modèle et invariants

- `Problem(variables, domains, constraints)` conserve l'ordre explicite des variables (identifiants chaînes uniques) et des domaines (séquences finies de valeurs entières uniques, sans booléens). Les domaines peuvent être vides. Les entrées sont copiées pour préserver l'instance entre résolutions.
- Chaque variable possède exactement un domaine ; une référence inconnue, une variable répétée ou une valeur mal typée provoque `ValueError` à la construction. Un domaine vide est un problème valide, insatisfiable.
- `BinaryConstraint(x, y, predicate)` concerne deux variables distinctes ; le prédicat pur et déterministe reçoit les valeurs dans cet ordre. Plusieurs contraintes sur une même paire sont conjointes. Les exceptions du prédicat sont propagées comme erreurs de programmation.
- `AllDifferent(scope)` exige des valeurs deux à deux distinctes. `SumEquals(scope, target)` impose une somme entière égale à la cible, avec valeurs négatives autorisées. Les scopes sont ordonnés, sans doublons, et peuvent être vides : all_different vide est vrai, sum vide vaut zéro.
- Une affectation partielle est un dictionnaire variable → valeur. Une contrainte binaire est vérifiée quand ses deux variables sont affectées ; all_different détecte déjà les doublons partiels ; sum est vérifiée au plus tard lorsque son scope est complet. Les filtrages ultérieurs doivent préserver toutes les solutions.
- Les domaines de travail et l'apprentissage sont propres à chaque appel et chaque branche est restaurée après exploration. L'instance d'origine est commune à toutes les configurations.

## Recherche et résultat

`solve(problem, options=SolverOptions()) -> SolveResult` cherche une seule solution.
Options disponibles : `propagation=False`, `heuristics=False`, `learning=False`,
`nogood_limit=1024`, `time_limit_s=None`. Chaque groupe s'active indépendamment. Une limite doit être
finie et positive ou nulle ; une valeur négative ou invalide provoque `ValueError`.

`SolveResult` expose `status` (`SAT`, `UNSAT`, `TIMEOUT`), `assignment` et `stats`.
SAT contient une affectation complète vérifiée ; UNSAT signifie exploration
exhaustive ou contradiction prouvée ; TIMEOUT signifie délai atteint sans preuve.
Pour UNSAT et TIMEOUT, assignment vaut None. Un problème sans variable est SAT
avec `{}` si toutes ses contraintes sont satisfaites.

Le délai utilise une horloge monotone dès l'entrée dans solve, validation et
initialisation comprises, construction du Problem exclue. Vérification du délai
avant recherche, entre essais, pendant LCV et dans les boucles de propagation ; zéro donne
TIMEOUT immédiatement. Une opération utilisateur en cours n'est pas interrompue.

Statistiques communes à toutes les variantes :

- `nodes` : nombre d'affectations candidates effectivement essayées (une variable et une valeur), y compris celles immédiatement rejetées ; la racine ne compte pas.
- `backtracks` : nombre d'appels de recherche épuisés sans solution, racine comprise ; une contradiction initiale compte comme épuisement de la racine. Aucune remontée due à TIMEOUT ne compte.
- `elapsed_s` : durée monotone de l'appel, avec le même périmètre que le délai.
- `nogoods_added` compte les insertions effectives en mémoire. Un doublon encore présent ne compte pas, une réinsertion après éviction compte.
- `nogood_hits` compte les branches candidates écartées par un nogood connu, une fois par branche.
- Compteurs ultérieurs : révisions binaires et valeurs retirées, à définir lors du banc de mesure.

Sans heuristiques, les choix suivent l'ordre de déclaration et l'ordre des valeurs.
Les variantes conserveront un départage déterministe. Une solution exacte peut
changer avec les options ; statut hors expiration et validité doivent rester égaux.

## Exemple avec le solveur de référence

```python
from csp.model import Problem
from csp.constraints import BinaryConstraint
from csp.solver import SolverOptions, solve

problem = Problem(
    variables=("x", "y"),
    domains={"x": (1, 2), "y": (1, 2)},
    constraints=(BinaryConstraint("x", "y", lambda x, y: x != y),),
)
result = solve(problem, SolverOptions(time_limit_s=1.0))
print(result.status, result.assignment, result.stats.nodes)
# Résultat attendu avec ordre fixe : SAT, {"x": 1, "y": 2}, 3 essais.
# Activer la propagation : solve(problem, SolverOptions(propagation=True)).
```

## Couverture et validation prévue

N-reines : une variable par colonne, domaines de lignes, prédicats binaires pour
lignes et diagonales. Sudoku : une variable par case, indices en domaines
singletons, all_different par ligne, colonne et bloc. Coloration : une variable
par sommet, domaines de couleurs entières et inégalité par arête. Une somme
entière fera l'objet d'un exemple distinct. Ces modèles utilisent tous le même
Problem et passent sans conversion entre référence et variantes du moteur.

Commande de test prévue : `python -m unittest discover -s tests -v`.
Au lot 1 : petit problème ci-dessus, N-reines 4 SAT / 3 UNSAT, domaine vide,
réutilisation d'instance, solution vérifiée et compteurs déterministes.

## Filtrage du lot 2

La propagation agit à la racine puis après chaque affectation. AC-3 révise
chaque contrainte binaire dans les deux sens. Les contraintes sur une même
paire sont révisées séparément et peuvent conserver des supports différents.
La recherche vérifie leur conjonction. Une file réactive les filtres concernés
par chaque réduction, jusqu'au point fixe ou à une contradiction.

AllDifferent retire les valeurs des singletons des autres domaines et détecte
les singletons égaux. SumEquals teste chaque valeur avec la somme des minima
et maxima des autres domaines. Les trous dans les domaines peuvent laisser
des valeurs sans support exact. La recherche complète vérifie la somme finale.
Ces globales fonctionnent aussi sans propagation.

Chaque branche copie le dictionnaire des domaines, dont les valeurs sont des
tuples immuables. Une branche rejetée par filtrage avant création d'un cadre
compte comme un essai rejeté. Les compteurs détaillés de filtrage restent à
définir au lot des mesures.

## Heuristiques du lot 3

`SolverOptions(heuristics=True)` active les trois heuristiques, indépendamment
de la propagation. MRV choisit le plus petit domaine courant parmi les variables
non affectées. En cas d’égalité, le degré privilégie la variable qui partage
une contrainte avec le plus de voisins non affectés. Chaque voisin compte une
fois, y compris au sein d’une contrainte globale. L’ordre de déclaration
départage les égalités restantes.

LCV essaie d’abord les valeurs qui éliminent le moins de couples (voisin,
valeur). Pour chaque couple, l’estimation teste les contraintes partagées sur
une copie de l’affectation partielle, enrichie des deux valeurs proposées.
Une contrainte globale ne contribue que si elle peut déjà détecter une
violation sur cette affectation. L’estimation conserve les domaines et les
compteurs de recherche. En cas d’égalité, l’ordre courant du domaine s’applique.

## Apprentissage du lot 4

`SolverOptions(learning=True)` active une mémoire propre à chaque appel.
`nogood_limit` est un entier positif ou nul, sans booléen. La capacité par
défaut est de 1 024 combinaisons. Zéro empêche le stockage. La mémoire évince
la plus ancienne insertion quand elle est pleine et ignore les doublons présents.
Sa taille en affectations est au plus la capacité multipliée par le nombre
de variables.

Un nogood est un ensemble immuable de couples variable-valeur prouvés
incompatibles. Une violation directe fournit la restriction de l’affectation
au périmètre de la contrainte. Pour une binaire, ses deux valeurs suffisent.
Pour AllDifferent, les valeurs affectées contiennent un doublon. Pour SumEquals,
le périmètre entier est affecté et sa somme diffère de la cible. Ces preuves
restent valides pour toute extension de cette affectation.

Une contradiction issue de la propagation fournit toutes les décisions actives.
Les domaines de cette branche découlent du modèle et de ces décisions par des
filtres qui préservent les solutions. Un domaine vide prouve donc l’absence
d’extension. Une contradiction à la racine permet le nogood vide.

Après chaque essai, avant les contrôles de contraintes et la propagation, le
solveur cherche un nogood entièrement contenu dans l’affectation. Une inclusion
partielle laisse la branche disponible. Cet essai reste compté dans nodes.
Le contrôle du délai précède tout apprentissage issu d’une évaluation ou d’une
propagation. Les évaluations de LCV et les expirations ne produisent aucun
apprentissage. Les conflits prouvés avant une expiration restent dans les compteurs.

Les tests comparent chaque nogood recueilli à toutes les solutions de petits
problèmes énumérés. Les effets sur les performances seront mesurés au lot 6.
