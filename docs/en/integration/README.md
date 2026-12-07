# Integration guide

<a id="agents"></a>

## Translating with Vaeltharyn

1. Read versions and paths in [corpus.json](../../../corpus.json), then [grammar](../reference/linguistics.md#grammar) and [conjugation](../reference/linguistics.md#conjugation) for nontrivial translation.
2. Batch words and expressions. Start with exact matching and broaden only when needed. Do not load the large CSVs or historical volumes into context.
3. Read definitions, valency, register, status, notes and assumptions. An alias does not establish equivalence outside its context. Counterexamples document errors, not translation models.
4. Build the sentence using the rules; back-check agents, targets, tense, negation and imagery. Fill every `schema_a_completer` slot. Flag neologisms and senses without an established equivalent.
5. Follow the requested language and format, including song sections and repetitions. Put French and English beneath each line only when requested.

Use [idioms](../expressions.md) for expressive language and nuances, and [sound, body and imagery](../expressions.md) for technical terms and metaphors. Sources and caveats remain available in indexed distributions.

<a id="installation"></a>

## Install the plugin and skill

Creator: **SheIsZoe**. Plugin **0.8.0**, corpus **1.6.0**, structure **4.1.0**. Python 3.11+ is sufficient, with no additional dependencies.

Download packages from the [current Release](https://github.com/SheIsZoe-art/Vaeltharyn/releases/latest). [release.json](../../../integrations/release.json) also contains exact download URLs and SHA-256 hashes.

### Codex plugin

From a checkout of `main`, the preparer retrieves the current package when needed and verifies its hash:

```text
python scripts/installer_plugin.py
codex plugin marketplace add "<repository>/dist/vaeltharyn-0.8.0"
codex plugin add vaeltharyn-translator@vaeltharyn
codex plugin list --marketplace vaeltharyn --json
```
Replace `<repository>` with the absolute checkout path. For an already downloaded archive, add `--archive <zip-path>`. Different local files are never silently overwritten: choose a new `--destination`, or back up and replace the existing marketplace source before reinstalling through Codex. Do not edit the managed cache.

### Standalone skill

Verify the hash of `vaeltharyn-skill-0.8.0.zip`, then extract it into `~/.codex/skills/vaeltharyn-traducteur/`, with `SKILL.md` directly inside that directory. Back up the previous version and invoke `$vaeltharyn-traducteur`. The plugin embeds the same skill as `translate-vaeltharyn`.

### Verify installation

```text
python <skill>/scripts/chercher.py --info
python <skill>/scripts/chercher.py --lang en "harmonic frequency" "exchange for mine"
```
Packages are self-contained; no live checkout is required. `--root <repository>` or `VAELTHARYN_ROOT` explicitly selects another corpus. Invalid roots fail without silent fallback. A new chat may be needed to load updated instructions. The hosted ChatGPT app is a separate installation from the Codex plugin.

### Build and verify

```text
python scripts/build_distribution.py
python scripts/verifier_corpus.py
python -m unittest discover -s tests
python scripts/verifier_distribution.py
```
ZIPs are generated under `dist/releases/` and published as Release assets rather than tracked in Git. Build the lean `integrations/` sources before installing. See [lookup](#lookup) and [structure](#structure).

<a id="lookup"></a>

## Lookup for tools

From the repository root:

```text
python -m vaeltharyn --info
python -m vaeltharyn --lang en "synthesizer" "harmonic frequency"
python -m vaeltharyn --lang vh "saevron" --full
python -m vaeltharyn --lang fr "faim" --limit 4
python -m vaeltharyn --lang en "synth" --prefix
python -m vaeltharyn --lang en "waiting height" --contains
python scripts/chercher_corpus.py --lang en "badass"
```
JSON output contains `edition`, `structure_version`, `mode` and `results`. Each term retains `total` and `expression_total` even when output is limited. `entries` includes bilingual definitions, valency, register, sources, notes and status. `expressions` retains caveats and matching neutral aliases. `--full` returns canonical fields for the selected language and neutral aliases.

Default matching is exact after Unicode NFC, case, whitespace, curly apostrophe and terminal punctuation normalization. `--prefix` matches field beginnings; `--contains` also scans definitions and notes and is consequently slower. These modes find candidates, not proven equivalences. Inflected forms are not lemmatized automatically. Default limit: 8; allowed range: 1–100 per result type. Batch several terms in one invocation to reduce repeated work and context usage.

Corpus selection: `--root`, then `VAELTHARYN_ROOT`, then a manifest near the runtime, then the current directory. Invalid explicit selection fails without silent fallback. Packages find their own `references/corpus/corpus.json` and work outside the checkout. `--build-index` rebuilds a source checkout index. Subsequent lookups open it read-only. Python 3.11+ is sufficient; no external dependencies.

Python API: `vaeltharyn.search.lookup(root, lang, terms, limit=8, mode='exact', full=False)`, with `root` a `pathlib.Path`. CLI exit codes: 0 success, 2 error or incomplete corpus. Lookups do not change linguistic data; only the source checkout cache may be created or refreshed.

<a id="performance"></a>

## Lookup and performance

Exact and prefix searches use a local SQLite index instead of rereading large CSVs. Batch terms to reduce repeated work and assistant context; default output is eight records per type, with complete records available through `--full`.

`--contains` also scans notes and definitions and remains slower. First source lookup builds the index; packages are preindexed. Uncompressed index size exceeds the CSV size: the goal is lookup speed and data fidelity.

`python scripts/benchmark_lookup.py` compares exact searches with a linear scan of the same records, without historical commits or network access. Measurements include Python startup: one warm-up and the median of three measured runs. Results are generated in `docs/quality/lookup-benchmark.json` and depend on the machine and its cache.

<a id="structure"></a>

## Structure and schema

`corpus.json` declares schema, versions, counts and canonical paths. `main` is the reference branch.

| Path | Purpose |
|---|---|
| `data/lexicon/{fr,en}/entries.csv` | Bilingual records aligned by ID |
| `data/expressions/` | Register expressions, senses, constructions and neutral aliases |
| `data/provenance/references.json` | Shared source and license catalogue |
| `data/provenance/definitions-sourcees.jsonl` | Source definitions and per-ID attribution |
| `docs/{fr,en}/` | Rules and functional guides |
| `tests/` | Grammatical and semantic regressions |
| `vaeltharyn/` | Shared lookup runtime |
| `integrations/` | Plugin and skill sources, download metadata |
| `dist/`, `.cache/` | Generated local outputs, excluded from Git |

Packages embed the index, reference catalogue and translation documents declared by the manifest. CSVs, alias tables and JSON records remain authoritative; the index retains their lookup fields. Reference hashes cover these canonical inputs only.

## Agent context

`--context` emits compact JSON and explicit truncation flags without removing linguistic fields.
