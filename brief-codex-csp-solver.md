# B4 — Brief de réalisation du mini-solveur CSP

## Mission

Construis un solveur générique de problèmes de satisfaction de contraintes (CSP) en Python pur. Le solveur doit gérer des variables, des domaines finis, des contraintes binaires et les contraintes globales `all_different` et `sum`. Il doit proposer un backtracking de référence, la propagation AC-3, les heuristiques MRV, degré et LCV, ainsi qu’un apprentissage léger de conflits.

Évalue-le sur **N-reines, Sudoku et la coloration de graphes**, en comparant les configurations avec et sans propagation et heuristiques, puis avec OR-Tools. Le dépôt GitHub doit permettre de reproduire les essais et de retrouver les éléments utiles à la soutenance. Utilise la bibliothèque standard pour le solveur et isole OR-Tools dans le module de comparaison, avec sa propre dépendance.

Le brief cadre les choix techniques de départ. Si le dépôt contient l’énoncé officiel, relis-le et donne-lui priorité. Signale dans le journal tout écart qui change les livrables ou les exigences.

## Cadence de travail et reprise

**Au début de la première session**, lis ce brief, les consignes du dépôt et `PROJECT_STATE.md` s’il existe. Lors des reprises, lis les consignes du dépôt, le journal, le lot courant et la section « Modèles et consommation de tokens ». Consulte le reste du brief selon les dépendances du lot. Vérifie l’état de la branche, les modifications locales, les derniers commits pertinents et les fichiers utiles au lot. Compare le journal au code avant de choisir la première étape incomplète. Préserve les modifications déjà présentes.

**À chaque itération**, traite un lot et valide-le avant de passer au suivant. Si la demande de session couvre plusieurs lots, applique le même contrôle entre chacun. Scinde un lot trop large en sous-étapes explicites dans le journal. Pour chaque lot, suis cette boucle.

1. **Cadrage.** Relis l’exigence et indique en quelques lignes les fichiers concernés, le résultat attendu et le test qui montrera qu’il est atteint.
2. **Construction.** Implémente le plus petit ensemble cohérent qui permet de satisfaire ce résultat. Réutilise l’existant et garde les changements liés au lot.
3. **Relecture.** Inspecte le diff et vérifie les cas limites, les contrats entre modules et la cohérence avec les étapes déjà validées.
4. **Validation.** Exécute les contrôles du lot, puis les tests existants. Note les commandes réellement lancées et leur résultat. Corrige les échecs introduits par le lot. Si un prérequis manque, marque la validation comme bloquée et indique la prochaine action possible.
5. **Passation.** Mets à jour `PROJECT_STATE.md` et résume les fichiers touchés, les validations, la première action de reprise et le modèle conseillé avec son niveau de réflexion. Utilise la consigne de transition placée à la fin du lot. Un lot est validé quand ses critères sont satisfaits et les contrôles pertinents passent.

Si le travail s’interrompt au milieu d’un lot, mets à jour le journal avec l’état exact avant de rendre la main. Quand un choix réversible suffit, avance et documente-le. Une ambiguïté qui change un critère de rendu ou la validité d’un résultat doit être signalée avant de poursuivre la partie concernée.

### Mémoire du projet

Crée `PROJECT_STATE.md` à la racine dès le lot 0. Garde-le concis et versionné avec le projet. Mets à jour les rubriques existantes au fil du travail. Ajoute une note courte dans les décisions quand un choix utile à la reprise a été fait ou révisé.

```markdown
# État du projet CSP

## Reprise
- Lot courant et sous-étape
- Première action concrète à reprendre
- Modèle et niveau de réflexion conseillés pour cette action
- Dernier point vérifié et modifications locales pertinentes

## Avancement
- Pour chaque lot, statut à faire / en cours / bloqué / validé
- Pour le lot courant, fichiers touchés et reste à faire

## Décisions
- Contrats, hypothèses et raisons utiles à la reprise

## Validation
- Commandes exécutées, résultats et contrôles encore dus

## Blocages et questions
- Point en suspens, impact et moyen de le lever
```

## Modèles et consommation de tokens

Ces choix constituent une recommandation pour ce projet, établie le 7 décembre 2026. La documentation officielle présente GPT-6.2 Sol comme le modèle de travail courant et GPT-6.2 Astra pour les tâches complexes. À vitesse Standard, Sol coûte moins de crédits par token. Un niveau de réflexion plus élevé consomme davantage de tokens. La disponibilité dépend du compte et du client. [Documentation officielle des modèles](https://learn.chatgpt.com/docs/models)

La répartition ci-dessous relève de notre jugement sur les risques de chaque lot. Ajuste-la à partir des résultats observés. Le nombre total de tokens dépend aussi du contexte transmis, des sorties et des tentatives de correction. Les économies effectives devront être mesurées si les statistiques d’usage sont accessibles.

| Étape | Modèle conseillé | Réflexion | Motif du choix |
|---|---|---|---|
| Lot 0 · Contrat et architecture | GPT-6.2 Sol | Medium | Fixer les interfaces et les invariants avant les extensions |
| Lot 1 · Backtracking de référence | GPT-6.2 Sol | Medium | Implémentation classique avec contrôle de la restauration de l’état |
| Lot 2 · Contraintes globales et propagation | GPT-6.2 Astra | Medium | Vérifier les interactions entre filtrage, point fixe et retour arrière |
| Lot 3 · Heuristiques | GPT-6.2 Sol | Medium | Ajouter des règles localisées et vérifier leurs effets |
| Lot 4 · Apprentissage de conflits | GPT-6.2 Astra | High | Vérifier que chaque nogood appris est justifié et préserve les solutions |
| Lot 5 · Instances et vérificateurs | GPT-6.2 Sol | Low | Décliner des modèles spécifiés et des contrôles déterministes |
| Lot 6 · Benchmarks et OR-Tools | GPT-6.2 Sol | Medium | Construire des mesures comparables et examiner leurs résultats |
| Lot 7 · Documentation et démonstration | GPT-6.2 Sol | Low | Restituer les commandes, les décisions et les résultats établis |
| Revue finale après le lot 7 | GPT-6.2 Astra | Medium | Examiner une fois la cohérence entre exigences, code, tests et résultats |

### Changer de modèle et préparer la reprise

Dans Codex CLI, l’utilisateur peut sélectionner le modèle et la réflexion avec `/model`. Au lancement, il peut utiliser par exemple `codex -m gpt-6.2-sol` ou `codex -m gpt-6.2-astra`. Les autres clients disposent de leur sélecteur. La consigne écrite dans ce brief sert à indiquer le réglage à sélectionner. Consigne le modèle effectivement utilisé et la recommandation pour la suite si ce réglage est connu.

À la fin de chaque lot, fournis un bloc de reprise de six lignes maximum qui indique le statut du lot, les contrôles exécutés, le prochain lot, le modèle, la réflexion et la première action. Si le prochain lot exige un autre réglage, termine l’itération après cette passation pour permettre à l’utilisateur de le sélectionner. Si plusieurs lots sont autorisés et que le réglage convient déjà, poursuis avec le contrôle prévu entre les lots. Si un modèle recommandé est indisponible, signale-le et demande le choix parmi les modèles effectivement proposés par le client.

### Réduire les tokens pendant l’exécution

- Garde `PROJECT_STATE.md` autour de 100 lignes. Remplace les états périmés et conserve les décisions utiles à la reprise. Référence les fichiers de résultats et les commits pour les détails.
- Lis les fichiers et les passages pertinents pour le lot. Étends la lecture quand une dépendance l’exige. Utilise des recherches ciblées et le diff pour les relectures.
- Limite les plans et les comptes rendus aux actions, décisions et résultats. Enregistre les mesures brutes dans des fichiers et résume les sorties de commandes volumineuses.
- Réutilise les validations déjà obtenues tant que le code et l’environnement concernés n’ont pas changé. Après une modification, lance d’abord les contrôles ciblés, puis la suite prévue pour valider le lot.
- Utilise la relecture du même modèle à chaque lot. Réserve une revue supplémentaire à une difficulté identifiée et à la revue finale prévue. Lance un seul agent par défaut.
- Si un défaut algorithmique persiste après deux tentatives ciblées, ou si la validité d’un élagage reste incertaine, prépare un cas minimal, consigne les tentatives et recommande Astra en High pour ce blocage. Reprends le réglage prévu une fois le problème validé.
- Une nouvelle session est pertinente après un lot terminé quand le fil est devenu long ou contient beaucoup de diagnostics. Transmets le bloc de reprise et fais lire le journal, le lot concerné et les fichiers nécessaires. Préserve la session courante tant qu’elle reste utile au travail.

## Structure de départ

Adapte cette organisation à l’existant. Crée les modules au moment où ils deviennent utiles.

| Emplacement | Rôle |
|---|---|
| `csp/model.py`, `csp/constraints.py` | Modèle générique, contraintes et vérification des affectations |
| `csp/solver.py` | Backtracking, configuration et statistiques de recherche |
| `csp/propagation.py`, `csp/heuristics.py` | AC-3, filtrage des globales et règles de sélection |
| `instances/` | Générateurs et jeux d’essai déterministes |
| `benchmarks/` | Exécution des essais, adaptateur OR-Tools et agrégation des mesures |
| `tests/` | Cas de correction, comparaisons sur petites instances et régressions |
| `README.md`, `PROJECT_STATE.md` | Mode d’emploi, résultats, décisions et état de reprise |

## Lot 0 — Définir le contrat du solveur

**Construire.** Inspecte le dépôt, crée le journal et fixe le contrat minimal. Un problème contient des variables identifiables, des domaines finis ordonnés et des contraintes sur des variables déclarées. Les contraintes de somme portent sur des entiers. Un appel du type `solve(problem, options)` cherche une solution et renvoie un statut et des statistiques. Distingue `SAT`, `UNSAT` et `TIMEOUT`. Un délai atteint ne constitue pas une preuve d’insatisfiabilité. Documente les conventions de comptage des nœuds et retours arrière, ainsi que la commande de test prévue.

**Relire et valider.** Décris dans le journal comment créer un petit problème, activer une option et lire le résultat. Vérifie que la même instance peut alimenter le solveur de référence et les variantes et que les trois familles de benchmarks entrent dans ce contrat. Note les hypothèses techniques à confirmer auprès de l’enseignant, notamment la définition de l’apprentissage léger si l’énoncé reste ouvert.

**Prochaine itération après validation.** Lance le lot 1 avec **GPT-6.2 Sol · Medium**. Mets ce réglage dans le bloc de reprise et dans le journal. Première action prévue, implémenter le modèle et le backtracking selon le contrat validé au lot 0. Adapte cette action à l’état réel du dépôt au moment de la passation.

## Lot 1 — Obtenir un solveur de référence utilisable

**Construire.** Implémente le modèle, les contraintes binaires et le backtracking avec des ordres fixes pour les variables et les valeurs. Vérifie les contraintes dès que les affectations disponibles suffisent à détecter une violation. Préserve les domaines d’origine entre deux appels. Prépare une première instance N-reines avec des contraintes binaires, puis une commande simple qui affiche le statut et une solution si elle existe.

**Relire et valider.** Vérifie une solution pour N = 4 et l’insatisfiabilité pour N = 3. Teste un problème binaire minuscule, un domaine vide et deux résolutions successives de la même instance. Vérifie directement les solutions retournées. Contrôle que les statistiques de recherche ont une définition stable et que l’ordre fixe donne les mêmes choix d’un appel à l’autre.

**Prochaine itération après validation.** Lance le lot 2 avec **GPT-6.2 Astra · Medium**. Mets ce réglage dans le bloc de reprise et dans le journal. Première action prévue, relire les invariants des domaines et les contraintes avant de construire les filtres. Adapte cette action à l’état réel du dépôt au moment de la passation.

## Lot 2 — Ajouter les contraintes globales et la propagation

**Construire.** Ajoute `all_different` et, comme hypothèse de départ, `sum == cible` sur des entiers. Les deux contraintes doivent rester utilisables avec le backtracking de référence. Ajoute AC-3 pour les contraintes binaires et applique-le en début de recherche puis après chaque affectation lorsque la propagation est activée. Pour les globales, ajoute un filtrage simple et sûr. Les valeurs des domaines singletons peuvent être retirées des autres domaines d’un `all_different`. Pour `sum`, teste chaque valeur candidate avec les bornes de somme des autres domaines. Réactive les filtres concernés quand un domaine change, jusqu’à stabilisation ou détection d’un domaine vide. Garde les états de branche isolés. Documente le niveau de filtrage réellement implémenté pour les globales.

**Relire et valider.** Vérifie la révision dans les deux sens, le cas de plusieurs contraintes sur une paire, la propagation en chaîne et la restauration après un retour arrière. Vérifie la détection de deux singletons égaux dans `all_different`, ainsi qu’une somme avec des domaines non contigus et des valeurs négatives. Sur de petits problèmes, compare les statuts avec et sans propagation à une énumération exhaustive.

**Prochaine itération après validation.** Lance le lot 3 avec **GPT-6.2 Sol · Medium**. Mets ce réglage dans le bloc de reprise et dans le journal. Première action prévue, repérer les points de sélection des variables et des valeurs, puis ajouter MRV. Adapte cette action à l’état réel du dépôt au moment de la passation.

## Lot 3 — Ajouter les heuristiques de recherche

**Construire.** Implémente MRV pour choisir une variable au domaine courant le plus petit, puis le degré pour départager les ex æquo selon les voisins encore non affectés. Implémente LCV pour essayer d’abord les valeurs qui écartent le moins de possibilités pour les autres variables. Documente la méthode de calcul retenue et utilise un ordre stable pour départager les dernières égalités. Permets d’activer le groupe d’heuristiques indépendamment de la propagation pour le banc d’essai.

**Relire et valider.** Utilise des cas construits à la main pour vérifier les choix MRV, degré et LCV. Vérifie que LCV laisse les domaines intacts pendant son évaluation. Exécute les configurations avec et sans heuristiques et vérifie l’accord des statuts ainsi que la validité des solutions trouvées. Les solutions exactes peuvent différer.

**Prochaine itération après validation.** Lance le lot 4 avec **GPT-6.2 Astra · High**. Mets ce réglage dans le bloc de reprise et dans le journal. Première action prévue, définir ce qui justifie un nogood et comment vérifier sa validité avant son utilisation. Adapte cette action à l’état réel du dépôt au moment de la passation.

## Lot 4 — Ajouter un apprentissage léger de conflits

**Construire.** En l’absence de définition imposée, utilise une petite mémoire de *nogoods*, des combinaisons d’affectations incompatibles. Si une contrainte est violée, enregistre les affectations qui suffisent à établir cette violation. Si un conflit est détecté par propagation et que tu ne disposes pas d’une explication plus précise, mémorise les décisions actives de la branche dont la propagation a déduit le conflit. Avant de développer une branche qui contient un nogood connu, écarte-la. Limite la taille de la mémoire, réinitialise-la à chaque résolution et compte les ajouts et les réutilisations. Apprends uniquement à partir de conflits établis. Les expirations de délai restent hors de cette logique.

**Relire et valider.** Construis un exemple qui réutilise effectivement un nogood dans une autre branche. Vérifie qu’une branche qui ne contient qu’une partie du nogood reste explorée, qu’une nouvelle résolution repart avec une mémoire vide et que l’expiration du délai elle-même ne crée aucun nogood. Sur de petits cas exhaustifs, vérifie l’accord des statuts avec et sans apprentissage. Mesure ses effets au lot 6, même si les réutilisations sont rares.

**Prochaine itération après validation.** Lance le lot 5 avec **GPT-6.2 Sol · Low**. Mets ce réglage dans le bloc de reprise et dans le journal. Première action prévue, compléter les instances et les vérificateurs des trois familles en réutilisant le modèle validé. Adapte cette action à l’état réel du dépôt au moment de la passation.

## Lot 5 — Constituer les jeux d’essai

**Construire.** Rends disponibles les trois familles demandées. Donne à chaque instance un identifiant et des paramètres conservés avec les résultats.

| Famille | Modélisation et cas de contrôle |
|---|---|
| N-reines | Une variable par colonne. Choisis une ligne par reine et impose l’absence de conflits de ligne et de diagonale. Reprends le premier modèle et ajoute plusieurs tailles. |
| Sudoku | Une variable par case. Fixe les indices et impose `all_different` sur les lignes, colonnes et blocs. Prévois une grille connue et une grille contradictoire. |
| Coloration | Une variable par sommet et un nombre de couleurs fixé par instance. Impose des couleurs différentes aux extrémités des arêtes. Utilise notamment un triangle à deux puis trois couleurs. |

**Relire et valider.** Vérifie les solutions avec des contrôles propres à chaque famille, indépendants de la logique de propagation. Vérifie les statuts attendus sur les petits cas. Ajoute un cas de démonstration pour `sum`, puisque les trois familles imposées n’en ont pas naturellement besoin.

**Prochaine itération après validation.** Lance le lot 6 avec **GPT-6.2 Sol · Medium**. Mets ce réglage dans le bloc de reprise et dans le journal. Première action prévue, définir les colonnes du CSV et le périmètre de mesure avant de construire le lanceur. Adapte cette action à l’état réel du dépôt au moment de la passation.

## Lot 6 — Mesurer et comparer à OR-Tools

**Construire.** Écris un point d’entrée reproductible qui exécute les configurations suivantes sur les mêmes instances et exporte les mesures brutes en CSV.

| Configuration | Propagation | Heuristiques | Apprentissage |
|---|---:|---:|---:|
| Backtracking de référence | Non | Non | Non |
| Propagation seule | Oui | Non | Non |
| Heuristiques seules | Non | Oui | Non |
| Propagation et heuristiques | Oui | Oui | Non |
| Solveur complet | Oui | Oui | Oui |
| OR-Tools | Configuration propre documentée | | |

Garde le même objectif, la recherche d’une solution, les mêmes indices ou graphes et des limites de temps identiques. Fixe et consigne les graines et paramètres pertinents. Consigne les versions Python et OR-Tools, la machine, le nombre de répétitions, les statuts, les durées et les compteurs disponibles. Mesure le temps de résolution selon un périmètre défini pour chaque solveur et indique comment le coût de construction des modèles est traité. Présente les temps médians pour les essais comparables et affiche les expirations séparément. Réserve la comparaison directe des nœuds et retours arrière aux variantes de votre solveur, où ces compteurs ont la même définition.

**Relire et valider.** Lance d’abord une comparaison courte sur les trois familles, puis la campagne retenue. Vérifie les solutions des deux implémentations, les limites de temps et les statuts en sortie. En cas de désaccord `SAT`/`UNSAT`, isole le plus petit cas reproductible et corrige-le avant d’interpréter les mesures. Identifie clairement les résultats issus de mesures réelles et les configurations restées bloquées.

**Prochaine itération après validation.** Lance le lot 7 avec **GPT-6.2 Sol · Low**. Mets ce réglage dans le bloc de reprise et dans le journal. Première action prévue, rédiger les commandes reproductibles et l’analyse à partir des résultats réellement obtenus. Adapte cette action à l’état réel du dépôt au moment de la passation.

## Lot 7 — Rendre le dépôt et préparer la démonstration

**Construire.** Complète le README avec l’installation, les commandes pour lancer une résolution, exécuter les tests et reproduire les benchmarks. Explique les fonctionnalités, les choix de modélisation, les hypothèses et les résultats. Prépare un fil de soutenance court qui montre une instance, les effets mesurés des options et une comparaison avec OR-Tools. Appuie l’analyse sur les écarts observés, notamment le coût d’un filtrage plus poussé, le gain en exploration et les cas où une option ajoute du coût.

**Relire et valider.** Dans un environnement propre, suis les commandes du README dans l’ordre. Vérifie l’exécution du solveur sans OR-Tools, puis celle de la comparaison avec sa dépendance installée. Lance la suite complète et le scénario de démonstration. Contrôle que chaque exigence est couverte par une commande, un test ou un résultat consultable. Mets à jour `PROJECT_STATE.md` avec les validations finales et les éventuels écarts au sujet.

**Prochaine itération après validation.** Lance la **revue finale avec GPT-6.2 Astra · Medium**. Fournis le journal, le diff pertinent, les commandes validées et les chemins des résultats. Vérifie la traçabilité des exigences, la restauration des domaines, la validité des nogoods, le traitement des délais et l’équivalence des modèles OR-Tools. Consulte les fichiers nécessaires pour étayer ces contrôles. Corrige les défauts établis et relance les tests concernés. Réutilise les mesures valides et refais celles qu’un correctif affecte. Termine par une décision « prêt pour rendu » ou une liste de blocages, puis mets à jour le journal. Une fois cette revue validée, le projet peut être rendu.

## Consigne de démarrage

Pour un dépôt qui démarre, sélectionne **GPT-6.2 Sol · Medium**, puis traite le lot 0. Si le dépôt contient déjà des avancées, reprends le premier lot incomplet avec le réglage correspondant au tableau. Dans ton retour, indique le lot traité, ce qui a été vérifié, le résultat des validations et le bloc de reprise avec le prochain modèle, sa réflexion et l’action inscrite dans `PROJECT_STATE.md`.
