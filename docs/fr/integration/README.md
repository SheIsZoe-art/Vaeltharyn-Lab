# Guide d’intégration

<a id="agents"></a>

## Utiliser le Vaeltharyn pour traduire

1. Lire la version et les chemins dans [corpus.json](../../../corpus.json), puis la [grammaire](../reference/linguistics.md#grammar) et la [conjugaison](../reference/linguistics.md#conjugation) pour une traduction non triviale.
2. Chercher plusieurs mots ou expressions par appel. Commencer par une recherche exacte, puis élargir seulement si nécessaire. Ne pas charger les grands CSV ou les anciens volumes en contexte.
3. Lire définition, valence, registre, statut, notes et hypothèses. Un alias ne garantit pas une équivalence hors contexte. Les contre-exemples sont des erreurs, pas des modèles.
4. Construire la phrase selon les règles ; vérifier en sens inverse agents, cibles, temps, négation et images. Remplir tous les emplacements d’un `schema_a_completer`. Signaler toute néologie ou sens sans équivalent établi.
5. Respecter la langue et le format demandés, les sections et répétitions des chansons. Ajouter français et anglais sous chaque ligne seulement si demandé.

Consulter les [expressions](../expressions.md) pour les jurons et nuances, et [son, corps et images](../expressions.md) pour les termes techniques et métaphores. Les sources et les réserves restent accessibles dans les fiches, même dans une distribution indexée.

<a id="installation"></a>

## Installer le plugin et le skill

Créateur : **SheIsZoe**. Plugin **0.8.0**, corpus **1.6.0**, structure **4.1.0**. Python 3.11+ suffit, sans dépendance supplémentaire.

Télécharger les paquets depuis la [Release courante](https://github.com/SheIsZoe-art/Vaeltharyn/releases/latest). Les empreintes SHA-256 et les URL de téléchargement sont aussi dans [release.json](../../../integrations/release.json).

### Plugin Codex

Depuis la racine d’une copie de `main`, le préparateur récupère le paquet courant si nécessaire et vérifie son empreinte :

```text
python scripts/installer_plugin.py
codex plugin marketplace add "<repository>/dist/vaeltharyn-0.8.0"
codex plugin add vaeltharyn-translator@vaeltharyn
codex plugin list --marketplace vaeltharyn --json
```
Remplacer `<repository>` par le chemin absolu du dépôt. Pour une archive déjà téléchargée, ajouter `--archive <chemin-du-zip>`. Une installation différente n’est pas écrasée : choisir un nouveau dossier avec `--destination`, ou sauvegarder puis remplacer la source du catalogue existant avant réinstallation officielle. Ne pas modifier le cache géré par Codex.

### Skill seul

Vérifier l’empreinte de `vaeltharyn-skill-0.8.0.zip`, puis extraire son contenu dans `~/.codex/skills/vaeltharyn-traducteur/`, avec `SKILL.md` directement dans ce dossier. Sauvegarder la version précédente et invoquer `$vaeltharyn-traducteur`. Le plugin contient le même skill sous le nom `translate-vaeltharyn`.

### Vérifier l’installation

```text
python <skill>/scripts/chercher.py --info
python <skill>/scripts/chercher.py --lang en "harmonic frequency" "exchange for mine"
```
Le dépôt vivant n’est pas requis : les paquets sont autonomes. `--root <repository>` ou `VAELTHARYN_ROOT` sélectionne explicitement un autre corpus. Une racine invalide échoue sans repli silencieux. Un nouveau chat peut être nécessaire pour charger les instructions mises à jour. L’application ChatGPT hébergée est une installation distincte du plugin Codex.

### Recompiler et contrôler

```text
python scripts/build_distribution.py
python scripts/verifier_corpus.py
python -m unittest discover -s tests
python scripts/verifier_distribution.py
```
Les ZIP sont produits dans `dist/releases/`, puis publiés comme pièces jointes de la Release. Ils ne sont pas enregistrés dans Git. Les sources dans `integrations/` doivent être compilées avant installation. Voir [la recherche](#lookup) et [l’organisation](#structure).

<a id="lookup"></a>

## Recherche pour les outils

Depuis la racine du dépôt :

```text
python -m vaeltharyn --info
python -m vaeltharyn --lang en "synthesizer" "harmonic frequency"
python -m vaeltharyn --lang vh "saevron" --full
python -m vaeltharyn --lang fr "faim" --limit 4
python -m vaeltharyn --lang en "synth" --prefix
python -m vaeltharyn --lang en "waiting height" --contains
python scripts/chercher_corpus.py --lang en "badass"
```
La sortie JSON contient `edition`, `structure_version`, `mode` et `results`. Chaque terme garde ses comptes `total` et `expression_total`, même quand la réponse est limitée. `entries` donne les définitions bilingues, valence, registre, sources, notes et statut ; `expressions` conserve les réserves et les alias correspondants. `--full` restitue les champs canoniques de la langue sélectionnée et les alias neutres.

La recherche est exacte par défaut, après normalisation Unicode NFC, casse, espaces, apostrophe courbe et ponctuation terminale. `--prefix` cherche les débuts de champs ; `--contains` parcourt aussi définitions et notes, donc coûte davantage. Ces modes trouvent des candidats, pas une preuve d’équivalence. Ils ne lemmatisent pas les formes fléchies. Limite : 8 par défaut, 1 à 100 par type de résultat. Grouper plusieurs termes dans un appel réduit le travail répété et le contexte chargé.

Sélection du corpus : `--root`, puis `VAELTHARYN_ROOT`, puis manifeste près du moteur, puis dossier courant. Une sélection explicite invalide produit une erreur, sans repli silencieux. Les paquets cherchent leur propre `references/corpus/corpus.json` et fonctionnent hors du dépôt. `--build-index` reconstruit l’index du dépôt source. Les recherches suivantes ouvrent l’index en lecture seule. Python 3.11+ suffit, sans dépendance externe.

API Python : `vaeltharyn.search.lookup(root, lang, terms, limit=8, mode='exact', full=False)`. `root` est un `pathlib.Path`. Codes CLI : 0 succès, 2 erreur ou corpus incomplet. Les recherches ne modifient pas les données linguistiques ; seul le cache du dépôt source peut être créé ou rafraîchi.

<a id="performance"></a>

## Recherche et performances

Les recherches exactes et par préfixe utilisent un index SQLite local. Elles ne relisent pas les grands CSV. Grouper plusieurs termes par appel réduit le travail répété et le contexte chargé ; huit fiches par type sont renvoyées par défaut, avec accès aux champs complets par `--full`.

`--contains` parcourt aussi définitions et notes : ce mode reste plus lent. Le premier accès au dépôt crée l’index ; les paquets sont préindexés. L’index occupe davantage de place non compressée que les CSV : l’objectif est le temps de consultation et la fidélité des données.

`python scripts/benchmark_lookup.py` compare les recherches exactes à un parcours linéaire des mêmes fiches, sans ancien commit ni dépendance réseau. Les mesures incluent le démarrage de Python : un passage de chauffe, puis médiane de trois mesures. Le rapport est généré dans `docs/quality/lookup-benchmark.json`. Les temps dépendent de la machine et de son cache.

<a id="structure"></a>

## Organisation et schéma

`corpus.json` décrit le schéma, les versions, les comptes et les chemins canoniques. `main` est la branche de référence.

| Chemin | Fonction |
|---|---|
| `data/lexicon/{fr,en}/entries.csv` | Fiches bilingues alignées par ID |
| `data/expressions/` | Expressions, sens, constructions et alias neutres |
| `data/provenance/references.json` | Catalogue commun des sources et licences |
| `data/provenance/definitions-sourcees.jsonl` | Définitions sources et attributions par ID |
| `docs/{fr,en}/` | Règles et guides fonctionnels |
| `tests/` | Régressions grammaticales et sémantiques |
| `vaeltharyn/` | Moteur commun |
| `integrations/` | Sources du plugin et du skill, métadonnées de téléchargement |
| `dist/`, `.cache/` | Résultats locaux générés, exclus de Git |

Les paquets embarquent l’index, le catalogue des références et les documents de traduction déclarés dans le manifeste. Les CSV, tables d’alias et fiches JSON restent les sources canoniques ; l’index en conserve les champs nécessaires à la consultation. Les empreintes contrôlent ces seules données.

## Contexte IA

`--context` produit un JSON compact et signale les résultats tronqués sans retirer les champs linguistiques.
