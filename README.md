# LogGenius

LogGenius is an unsupervised log parsing experiment framework for evaluating
how parser performance changes under controlled log-diversity levels. It
constructs benchmark datasets at diversity levels from 0.1 to 0.9 and evaluates
multiple log parsers with the same PA, PTA, and RTA metrics.

The repository is organized for paper reproduction: the dataset construction
code, parser evaluation code, parser dependencies, constructed datasets, and
final result tables are all kept in one project directory.

---

## Introduction

Log parsing converts raw system logs into structured templates and variables.
Many parsers behave differently when the input logs have different diversity:
low-diversity logs provide limited variable evidence, while high-diversity logs
usually reveal more stable template-variable boundaries.

This project studies that behavior with a unified evaluation pipeline:

- construct datasets with target diversity scores from `0.1` to `0.9`;
- run multiple parsers on the same datasets;
- evaluate every parser with the same PA, PTA, and RTA metrics;
- collect the final results in CSV and Excel tables.

The current benchmark includes:

- Brain
- Drain
- Spell
- Logram
- LILAC
- LogDep

---

## Framework

The framework contains three main modules.

```text
raw benchmark logs
        |
        v
diversity-controlled dataset builder
        |
        v
data/diversity_0_1 ... data/diversity_0_9
        |
        v
multi-parser evaluator
        |
        v
PA / PTA / RTA result tables
```

Main directories:

```text
Code/                  Main experiment scripts
data/raw_2k/           Original 2k benchmark logs and oracle templates
data/diversity_0_*/    Constructed datasets for target diversity levels
external_dependencies/ Third-party parser code used by the evaluator
results/diversity/     Diversity calibration and dataset build reports
results/parser_runs/   Per-parser evaluation outputs
results/final_metrics/ Final all-parser result tables
```

The archived folders under `Code/archive/` and `Code/legacy_loggenius/` are kept
only for development traceability. They are not required for reproducing the
final results.

---

## Quick Start

### Environment

The scripts are tested with Python 3. Install the common dependencies first:

```bash
pip install pandas jieba nltk openpyxl
```

Some parser backends may require their own dependencies:

```bash
pip install -r external_dependencies/logparser-main/requirements.txt
pip install -r external_dependencies/LILAC-main/requirements.txt
```

LLM API keys are not stored in this repository. Cached results can be inspected
without a key. If you need to re-run API-based LILAC or LogDepFull calls, set a
local environment variable such as:

```bash
export DEEPSEEK_API_KEY=your_local_key
```

On Windows PowerShell:

```powershell
$env:DEEPSEEK_API_KEY="your_local_key"
```

Do not commit real API keys.

### Code & Dataset

The original benchmark files are stored in:

```text
data/raw_2k/
```

The constructed diversity-controlled datasets are stored in:

```text
data/diversity_0_1/
data/diversity_0_2/
...
data/diversity_0_9/
```

Each level contains the same 16 benchmark datasets. For example:

```text
data/diversity_0_1/HDFS/HDFS.log
```

### Build Diversity-Controlled Datasets

To rebuild the datasets from `data/raw_2k/`, run:

```bash
python Code/build_datasets.py
```

By default, the builder reads `results/diversity/calibration.csv` so the
reconstructed datasets use the calibrated activation ratios and slot entropy
values from the final experiment.

For an isolated test build that does not overwrite the main datasets:

```bash
python Code/build_datasets.py --targets 0.1 --datasets HDFS \
  --data-output-root tmp/data --results-output-root tmp/diversity_results
```

The build reports are written to:

```text
results/diversity/build_reports/
results/diversity/content_diversity/
results/diversity/calibration.csv
```

### Evaluate Parsers

To run the default parser set on all diversity levels:

```bash
python Code/eval_parsers.py
```

By default, this evaluates:

```text
Drain, Spell, Logram, LogDep, LogDepFull
```

and also collects the cached Brain summary when available.

To evaluate selected parsers:

```bash
python Code/eval_parsers.py --parsers Drain Spell Logram
```

To evaluate Brain only:

```bash
python Code/eval_brain.py
```

To regenerate the final all-parser CSV and Excel tables from the parser
summaries:

```bash
python Code/build_final_metrics.py
```

---

## Examples

Final all-parser results:

```text
results/final_metrics/all_metrics.csv
results/final_metrics/all_metrics.xlsx
```

Per-parser result tables:

```text
results/parser_runs/parser_eval/per_parser/
```

LogDep detailed outputs:

```text
results/parser_runs/logdep_eval/
```

Each parser has 10 rows in the final result table:

- 9 rows for diversity levels `0.1` to `0.9`;
- 1 row for the average score.

The final metrics are:

- `PA`: parsing accuracy;
- `PTA`: template precision accuracy;
- `RTA`: recovered template accuracy.

---

## Reproducibility Notes

- The project uses project-relative paths by default.
- `external_dependencies/` contains the parser code required by the final
  evaluation pipeline. It is a compact experiment dependency copy, not a full
  mirror of every original upstream repository.
- Real API key files are intentionally excluded.
- Existing cached LILAC and LogDepFull outputs can be reused for result
  inspection without calling an LLM API again.
- Brain, Drain, Spell, Logram, base LogDep, LILAC, and LogDepFull can be
  re-evaluated on all nine diversity levels with the current scripts.

---

## Contributes

Contributions are welcome. Useful improvements include:

- adding a clean `requirements.txt`;
- adding Linux shell scripts equivalent to the current PowerShell helper;
- adding plotting scripts for PA/PTA/RTA over diversity;
- adding support for more log parsers or benchmark datasets;
- improving documentation for reproducing API-based experiments.

---

## License

This repository currently does not include a top-level license file. Please add
one before public release. Third-party parser dependencies under
`external_dependencies/` keep their original licenses and notices.
