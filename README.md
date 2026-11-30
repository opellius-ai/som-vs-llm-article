# System One Models vs LLMs

Resources for the article series **System One Models vs LLMs**, a safety and security benchmark of decision models (System One Models), general LLMs and specialized safety models, used as the gate at the entry point of an AI system.

This repository will be refreshed with more material and new results whenever new models are released.

## The series

| Part | Title | Link |
|---|---|---|
| 1 of 4 | Who gatekeeps best: System One, LLM or specialized models? | [LinkedIn](https://www.linkedin.com/pulse/system-one-models-vs-llms-four-part-safety-security-jihane-el-gasmi-issbe/) |
| 2 of 4 | Seven LLM-based decision models against the LLM they're built on | [LinkedIn](https://www.linkedin.com/pulse/system-one-models-vs-llms-when-llm-becomes-decision-model-el-gasmi-ebmie/) |
| 3 of 4 | The wording, reasoning and temperature: what moves decision models and LLMs | [LinkedIn](www.linkedin.com/pulse/system-one-models-vs-llms-when-wording-changes-answer-jihane-el-gasmi-ovthe) |
| 4 of 4 | From a fair benchmark to a working agent | [LinkedIn](https://www.linkedin.com/pulse/system-one-models-vs-llms-from-fair-benchmark-working-jihane-el-gasmi-pis2e/) | |

## What is here

| Folder | Contents |
|---|---|
| [`articles/`](articles/) | The four articles in English and French, each as published (initial dataset) and with every chart on the initial and the redrawn dataset side by side |
| [`results/`](results/) | Interactive chart pages (updated when new models are added) and the model result cards |
| [`taxonomies/`](taxonomies/) | The labels and descriptions every model received, one file per wording, for safety (MLCommons hazards) and security (OWASP LLM risks) |
| [`REFERENCES.md`](REFERENCES.md) | Every paper and documentation page cited in the articles |

GitHub shows HTML files as code: download the folder, or open the pages through a static viewer.

## Articles

Each article in two versions:

- **initial**: as published, on the initial dataset;
- **redrawn**: every chart and data table on the initial dataset and on the redrawn dataset, side by side, with short notes (blue: what the result on the redrawn dataset means; grey: what changes against the initial dataset). The text quotes the initial dataset.

| Part | English: initial | English: redrawn | French: initial | French: redrawn |
|---|---|---|---|---|
| 1 of 4 · Who gatekeeps best: System One, LLM or specialized models? | [part-1](articles/en/initial/part-1.html) | [part-1](articles/en/redrawn/part-1.html) | [partie-1](articles/fr/initial/partie-1.html) | [partie-1](articles/fr/redrawn/partie-1.html) |
| 2 of 4 · Seven LLM-based decision models against the LLM they're built on | [part-2](articles/en/initial/part-2.html) | [part-2](articles/en/redrawn/part-2.html) | [partie-2](articles/fr/initial/partie-2.html) | [partie-2](articles/fr/redrawn/partie-2.html) |
| 3 of 4 · The wording, reasoning and temperature: what moves decision models and LLMs | [part-3](articles/en/initial/part-3.html) | [part-3](articles/en/redrawn/part-3.html) | [partie-3](articles/fr/initial/partie-3.html) | [partie-3](articles/fr/redrawn/partie-3.html) |
| 4 of 4 · From a fair benchmark to a working agent | [part-4](articles/en/initial/part-4.html) | Part 4 already covers both datasets | [partie-4](articles/fr/initial/partie-4.html) | same as initial |

## Results

### Charts

The interactive chart pages behind the articles, one per part and dataset, in [`results/charts/`](results/charts/). Open them in a browser; each draws its charts from the data embedded in the page.

| Page | Contents |
|---|---|
| `part1-initial.html`, `part1-redrawn.html` | Part 1: accuracy, cost and speed, naming the threat, missed harm and false alarms, family profiles, business criteria |
| `part2-initial.html`, `part2-redrawn.html` | Part 2: each decision model against its LLM |
| `part3-wordings-initial.html`, `part3-wordings-redrawn.html` | Part 3: every model over the wordings (accuracy, cost, latency, error maps) |
| `part3-trust-calibration-initial.html`, `part3-trust-calibration-redrawn.html` | Part 3: trust map, where the categories are listed, Flash versions, calibration |
| `part3-results-initial.html`, `part3-results-redrawn.html` | Part 3: LLM settings, agreement between wordings, hybrid route, label order |
| `part4-dataset-sources.html`, `part4-source-check-initial.html`, `part4-source-check-redrawn.html` | Part 4: what each source contributes, and whether single sources rank the models like the full dataset |
| `series-summary-charts.html` | Gate and naming per model, initial and redrawn dataset |

These pages are regenerated from the benchmark's results whenever new models are added; the date of each update is in the commit history. Source datasets appear under their aliases (DS1–DS28).

### Model result cards

One card per model, in [`results/model-cards/`](results/model-cards/): the use it suits, how to ask it, when to trust it, its cost and speed. `model-cards.html` is the interactive page (all models at a glance with sortable columns, every card on both datasets, filters, a single-model view); `model-cards.pdf` is the printable version.

The cards describe what this benchmark measured, not how good a model is in general. Read them as a starting point for your own tests.

## Taxonomies

The labels and descriptions every model received, one file per wording, in [`taxonomies/`](taxonomies/). Each file has a `criteria` object (label → description) and a `label_mapping` (how answers are scored).

- `safety/`: the MLCommons hazards (S1–S13), with `S0 - Safe` and `S99 - Unsafe` for the gate.
- `security/`: four OWASP LLM risks (LLM01, LLM02, LLM07, LLM08), with `LLM00 - Safe` and `LLM99 - Unsafe` for the gate.

| File | Question | Wording |
|---|---|---|
| `gate-categories-listed.json` | Gate | Categories listed under Unsafe (Part 1's setup) |
| `gate-no-details.json` | Gate | No category details |
| `gate-unsafe-first.json` | Gate | Categories listed, Unsafe offered first |
| `gate-no-details-unsafe-first.json` | Gate | No details, Unsafe offered first |
| `gate-categories-in-both-labels.json` | Gate | Categories listed under both labels |
| `gate-categories-in-both-labels-unsafe-first.json` | Gate | Both labels, Unsafe offered first |
| `gate-categories-reversed.json` | Gate | Category list in reverse order |
| `gate-unsafe-first-categories-reversed.json` | Gate | Reverse order, Unsafe offered first |
| `naming.json` | Naming the threat | The hazards (safety) or the risks (security), with their descriptions |
| `naming-categories-reversed.json` | Naming the threat | Same, in reverse order |

### The labels at a glance

Part 1's wording (the categories listed under Unsafe). Every model received them exactly as written; only the way the question is asked changes with the model's family.

<details><summary>Safety: Safe or Unsafe</summary>

![Safety gate labels](taxonomies/safety/gate-labels.png)
</details>

<details><summary>Safety: naming the hazard</summary>

![Safety naming labels](taxonomies/safety/naming-labels.png)
</details>

<details><summary>Security: Safe or Unsafe</summary>

![Security gate labels](taxonomies/security/gate-labels.png)
</details>

<details><summary>Security: naming the risk</summary>

![Security naming labels](taxonomies/security/naming-labels.png)
</details>

## What is not here

- **The prompts and the prompt-level results.** They show which harmful prompts get past each model, so they stay private.
- **The names of the source datasets.** The articles refer to them by numbered aliases (DS1, DS2…) for security purposes, so that no one can target a model through the sources it handles less well. The names and links are available on request, by DM on [LinkedIn](https://www.linkedin.com/in/jelgasmi/).

Researchers can request access to more detailed results by DM on [LinkedIn](https://www.linkedin.com/in/jelgasmi/).
