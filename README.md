# mario-skills.paper

The hub of the **mario-skills** study, working title *Continual learning of mario skills, fast and slow*.

The study develops a multilayer memory system for a fast and slow VLA model. The fast component takes frames and text, and outputs actions. The slow component reads memories and prompts the fast system. A third, "consolidation" system commits episodes to memory and aggregates semantic memories of scenes, enemies, patterns or any arbitrary entities, linked in a graph. The consolidator also produces lessons that are context-dependent and are injected into the prompt of the slow model. Finally, lessons and episodes can be used to produce skills, which the slow system can load or has by default. The four layers are thus episodes, semantic memories, lessons and skills. The memory system is connected to theories of empirical pragmatism, and a full ablation measures the impact of each layer on the MariHA benchmark.

This repository holds one article, built as a [Jupyter Book 2](https://jupyterbook.org) site and published to GitHub Pages by GitHub Actions, and pins every repository it depends on to a commit. It is made from the [`airoh-paper`](https://github.com/airoh-pipeline/airoh-paper) template, part of the airoh family:

| Repository | Template | Visibility | Role |
|---|---|---|---|
| `mario-skills.paper` (this one) | `airoh-paper` | public | The article: light, built by GitHub Actions from what the analyses committed |
| [`mario-skills.handbook`](https://github.com/mario-skills/mario-skills.handbook) | `airoh-handbook` | private | Design, decisions, roadmap, log of runs |
| `mario-skills.paper.review` | `airoh-paper-review` | **always private** | Co-authors, emails, reviewer feedback |
| [`mario-skills.memories`](https://github.com/mario-skills/mario-skills.memories) | [`airoh-project`](https://github.com/airoh-pipeline/airoh-project) | public | A throw-away library with clean modular code for the memory system |
| [`mario-skills.baselines`](https://github.com/mario-skills/mario-skills.baselines) | `airoh-project` | public | The slow and fast systems alone: no memory, no consolidation |
| [`mario-skills.experiments`](https://github.com/mario-skills/mario-skills.experiments) | `airoh-project` | public | Experiments with incrementally more complicated memory layers, compared with the MariHA benchmark's results and with human players |
| [MariHA](https://github.com/courtois-neuromod/MariHA) | (reused) | public | The benchmark: pinned here as a plain data repository, and used as a sub-repository by the baselines and the experiments |

## Quick start

Requirements: [uv](https://docs.astral.sh/uv/), and Node.js 22 or later (`.nvmrc` pins 24: run `nvm use` first).

```bash
uv sync
uv run invoke fetch    # clone the handbook, the review repository and each component at its pin
uv run invoke run      # build the article in _build/html (no analysis runs)
uv run invoke verify   # check pins, the article's data, handbook log, privacy, docs
uv run jupyter book start   # live preview at http://localhost:3000
```

## Tasks

| Task | Bare | With `--components a,b` or `all` |
|---|---|---|
| `invoke fetch` | Clone the handbook, the review repository and every component at its pin. A clone already present is left alone. A repository you cannot access is skipped with a warning. `--source name=/path` symlinks an existing clone instead. | Also run `invoke fetch` inside each selected component. |
| `invoke run` | Build the article (`run-paper`). | First run `invoke run` in each selected component, in declared order. `--force` is passed down, and the article's build is cleaned first. |
| `invoke clean` | Remove the article's build (`clean-paper`). | Also run `invoke clean` inside each selected component. |
| `invoke clean-data` | Remove the clones. Refuses a clone holding uncommitted or unpushed work; a symlink is only unlinked. | Only the named clones. |
| `invoke run-paper` | Build the article, executing its pages. | — |
| `invoke clean-paper` | Remove `_build/`. | — |
| `invoke status` | Per repository: its pin, the commit checked out, unsaved work, whether HEAD is pushed. | — |
| `invoke bump` | — | Move each named pin to its clone's HEAD (pushed and clean only). `handbook` is accepted as a name. |
| `invoke run-smoke` | Fetch everything, run every component, build the article. | — |
| `invoke verify` | Check the hub against its own rules (see below). | — |

## How the pieces fit

```
myst.yml                       the site: metadata, authors, table of contents
paper/                         the article's pages; paper/_results.py reads committed tables
paper/references.bib           bibliography
invoke.yaml                    the registry: each component's url and pinned commit
.github/workflows/deploy.yml   fetch at the pins, build, publish to GitHub Pages
data/<name>/  handbook/  review/   clones made by `invoke fetch`, gitignored
```

- **The article computes nothing.** Every number is an `{eval}` expression and every figure is drawn from a table that a component committed. `paper/_results.py` is the only reader.
- **Components are pinned in `invoke.yaml`**, not as git submodules. `invoke bump --components <name>` moves a pin once the component's work is pushed.
- **The heavy work, and its hardening, live in the components.** Containers and datalad make an analysis reproducible; the hub only clones each one at its pin and reads what it committed. The hub can be hardened the same way, with a container for its build.
- **A component must commit the tables the article reads.** The published build fetches components and never runs them. `invoke verify` warns about an article that reads a file a component computed but did not commit.

## Verification

`invoke verify` runs the generic airoh checks (task list, doc paths, config keys, tracked sizes, lint) and four of its own:

| Check | Fails when |
|---|---|
| `components` | a component has no pin, is checked out at another commit, or (with tasks) lacks `fetch`, `run` or `clean`. Not fetched, or uncommitted changes: a warning. |
| `article` | `myst.yml` or the article's pages (`paper/`) are missing, or the article quotes a `data/…` path missing from a fetched component. A path that exists but is not committed in its component: a warning. |
| `handbook_link` | there is no `handbook:` entry, or a run entry of the handbook names a commit found in no repository here. |
| `privacy` | an address or a reviewer quote from `review/` appears in a tracked file (runs only where `review/` is cloned). |

`handbook_link` compares commits and dates only: it stays green while a component is run, or its settings change, and the handbook is not told. The `/verify` skill reads the components against the handbook for that (a run with no entry, a setting no record carries, an open question a run has answered), along with the article against its tables.

## Licence

Code: MIT (see `LICENSE`). Article text: CC-BY-4.0, as declared in `myst.yml`.
