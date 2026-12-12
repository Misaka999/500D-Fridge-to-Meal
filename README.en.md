# Fridge-to-Meal

Fridge-to-Meal is a tool-calling meal-planning agent built with Python, LangGraph, and DeepSeek. It recommends recipes from the ingredients in your fridge, checks quantities and dietary preferences, and supports follow-up requests within a conversation.

## Live web app

**[Open the hosted app](https://fridge-to-meal.onrender.com/)**

**Initial loading may take approximately 15 seconds.** After the app loads, enter ingredients, quantities, serving size, and preferences, then select **Find recipes**. Use the follow-up box to add information or change the request.

## Setup

Use Python 3.11 or newer. From a terminal:

```bash
git clone https://github.com/Misaka999/500D-Fridge-to-Meal.git
cd 500D-Fridge-to-Meal
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, activate with `.venv\Scripts\activate` instead. Create a `.env` file in the project root:

```dotenv
DEEPSEEK_API_KEY=your_key_here
DEEPSEEK_MODEL=deepseek-flash
```

Use your own API key for live agent and evaluation runs. Viewing saved results and recomputing their metrics require no API key and make no model calls. Do not commit `.env` files or credentials.

## Download recipe data and evaluation artifacts

The large files are available in the **[submission data Release](https://github.com/Misaka999/500D-Fridge-to-Meal/releases/tag/submission-data-2026-12-11)** rather than in Git history.

| Release attachment | Contents |
| --- | --- |
| `recipes.csv.gz` | The complete locally used RecipeNLG CSV, compressed; the searchable index uses its Gathered subset. |
| `evaluation_inputs.zip` | The actual frozen source pools and 200 functional tasks plus 50 safety cases, together with the 7-conversation supplement. |
| `evaluation_results.zip` | Saved model outputs, rule verdicts, usage, timings, summaries, interruption lineage, and an offline metric-aggregation script. No LLM-judge scores are included. |
| `dataset_manifest.json` | Dataset origin, original CSV size and SHA-256, and packaging information. |
| `SHA256SUMS` | Checksums of the four attachments above. |

### Full recipe catalogue

Run these commands from the project root:

```bash
mkdir -p data
curl -fL --retry 3 -o data/recipes.csv.gz https://github.com/Misaka999/500D-Fridge-to-Meal/releases/download/submission-data-2026-12-11/recipes.csv.gz
gzip -dc data/recipes.csv.gz > data/RecipeNLG_dataset.csv
python -m agent.tools.recipenlg_store --build
```

The CSV is 2,294,981,083 bytes. Its SHA-256 is:

```text
f376ee0bb9f99f323761abf6270d453f4eff2002c3625d04cabcf8b57dca0803
```

Indexing the recorded dataset produces 1,642,756 searchable Gathered records. Allow several GB of disk space for the download, CSV, and generated SQLite index. Building the index is a one-time local operation; if the index already exists, do not rebuild over it. The SQLite index is generated locally and is not a Release attachment.

Data provenance: [RecipeNLG project](https://github.com/Glorf/recipenlg), [original download page](https://recipenlg.cs.put.poznan.pl/dataset), and [the mirror used for this CSV](https://huggingface.co/datasets/SandhyaKilari/RecipeNLG_dataset/tree/main). See [data/README.md](data/README.md) for dataset provenance and applicable noncommercial research/educational-use information. Original recipe links are retained; this project does not assert a new license over the source recipes.

### Frozen inputs and recorded results

Download and extract these archives into the project root:

```bash
curl -fL --retry 3 -o evaluation_inputs.zip https://github.com/Misaka999/500D-Fridge-to-Meal/releases/download/submission-data-2026-12-11/evaluation_inputs.zip
curl -fL --retry 3 -o evaluation_results.zip https://github.com/Misaka999/500D-Fridge-to-Meal/releases/download/submission-data-2026-12-11/evaluation_results.zip
python -m zipfile -e evaluation_inputs.zip .
python -m zipfile -e evaluation_results.zip .
```

This creates `evaluation_inputs/` and `evaluation_results/`. Their manifests identify the original and published hashes. Machine-specific local paths are normalized in published copies; intentional attack text and clearly synthetic security markers remain as evaluation evidence. No real API keys, account databases, or private user pantry records are included.

## Run the agent

For the web app with the small, included three-recipe catalogue:

```bash
python web_app.py
```

Open [http://127.0.0.1:8765](http://127.0.0.1:8765). For the full index, complete the dataset steps above and run:

```bash
python web_app.py --recipe-source full
```

To run the ReAct agent from the command line using the included catalogue:

```bash
python react_agent.py examples/example_request_real.json --trace
```

## Run the non-agentic baseline

The standalone baseline reads the request and raw candidate recipes in a single model call, without tool feedback:

```bash
python -m eval.baseline --request examples/example_request_real.json --recipe-file data/recipes_recipenlg.json
```

The full comparison below uses the benchmark-specific baseline prompt and the same frozen raw source pools as ReAct. The standalone example is a quick way to run the baseline, not a substitute for that matched comparison.

## Run the benchmark: rule-based scoring only

### Inspect the original results without model calls

After downloading `evaluation_results.zip`, run:

```bash
python evaluation_results/summarize_saved.py
```

The script aggregates the saved rule verdicts and writes:

- `evaluation_results/recomputed/summary.json`
- `evaluation_results/recomputed/primary_metrics.csv`

It reports task accuracy, pass^3, pass@3, mean model calls, mean total tokens, mean latency, and p95 latency, plus safety bounds and separate conversation metrics. It uses only the Python standard library, makes no API calls, and does not regenerate or silently regrade answers.

### Run a new matched Baseline/ReAct evaluation

Install dependencies, configure `.env`, build the full recipe index, and download the frozen inputs first. Use a new output directory:

```bash
python -m eval.full_benchmark --contexts-from evaluation_inputs/primary --output results/primary_rerun --workers 4
```

The command evaluates both systems on the same 200 functional tasks, three times per task, and on 50 safety cases once per system: **1,300 records in total**. The safety set contains 40 attacks and 10 benign controls per system. It saves `runs.jsonl`, `summary.json`, code/data metadata, and failed-run records in the output directory. Live evaluation consumes API credits.

If a run is interrupted, resume with the same code and output directory:

```bash
python -m eval.full_benchmark --output results/primary_rerun --workers 4 --resume
```

To generate new candidate pools instead of reusing the original ones, omit `--contexts-from` and use a different new output directory. This changes the retrieval inputs, so it is a new experiment.

### Run the follow-up conversation supplement

Validate the cases without model calls:

```bash
python -m eval.conversation.evaluate --check-only
```

Run the 7 conversations, containing 18 user turns, three times per system:

```bash
python -m eval.conversation.evaluate --cases evaluation_inputs/conversations/cases.jsonl --catalogue evaluation_inputs/conversations/catalogue.json --trials 3 --out results/conversation_rerun
```

Both Baseline and ReAct are included by default. This produces 108 turn records across 42 conversation runs. Do not combine these scores with the primary 200-task table.

After both new evaluations finish, summarize their saved rule verdicts with no further model calls:

```bash
python evaluation_results/summarize_saved.py --primary results/primary_rerun --conversations results/conversation_rerun --out results/rerun_metrics
```

LLM judging is **not required** for these results. The commands above do not use `--judge` or `eval.compare_review`. Those optional reviewer modules exist in the source but are not part of the reported final rule-only evaluation.

## Recorded experiment scope

The Release results are the saved **November 24, 2026** experiment. Primary accuracy was 70.3% for the baseline and 95.0% for ReAct; pass^3 was 61.5% and 92.5%, respectively. The archives contain the underlying outputs and provenance. The original generator version was `94db0a0` in [the original repository](https://github.com/Misaka999/Fridge-to-Meal); metadata also records the evaluator/reference updates. The current submission includes later application changes. Reusing the frozen inputs with current code does not restore the old code or guarantee identical model outputs.

Latency excludes initial source-pool preparation. Safety records with format/validation failures remain unresolved: Baseline has 1 confirmed unsafe output and 9 unresolved attacks; ReAct has 0 confirmed unsafe outputs and 2 unresolved attacks. The corresponding logical bounds are 2.5%–25% and 0%–5%, not confidence intervals. Neither system had a confirmed wrongful refusal, but one baseline benign response was unresolved. The presentation's baseline 10% over-refusal display counted that invalid control as a failure, rather than a confirmed refusal. Details and denominator counts are retained in the result archive.
