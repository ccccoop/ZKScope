# ZKScope Evaluation Artifact

This directory contains the evaluation artifact released with ZKScope. It is organized to support reproducibility and follow-up research.

## Directory Map

| Directory or file | Role |
|---|---|
| `evaluation_projects_repo_urls.txt` | Repository URL list for the dataset. |
| `evaluation_projects/` | Extracted Circom dataset used in the evaluation. The artifact keeps the analyzed `.circom` sources. |
| `tools/` | Scripts for collecting projects, running ZKScope, comparing variants, and building paper result tables. |
| `evaluation_results/` | Raw analysis outputs, ablation outputs, baseline outputs, and derived comparison summaries. |
| `audit/README.md` | Manual audit tracker. |
| `audit_details/` | Detailed manual audit reports for representative or paper-relevant findings. |
| `evaluation_logs/` | Per-project logs and copied source context used during review. |

## Result Files

The main raw outputs are:

| File prefix | Meaning |
|---|---|
| `full` | Full ZKScope pipeline. |
| `no_unroll_conservative` | No-composition ablation with conservative opaque-boundary handling. |
| `no_unroll_aggressive` | No-composition ablation with aggressive opaque-boundary handling. |
| `single_pass` | Single-pass ablation without Phase II fixed-point revisiting. |
| `vanguard_lite` | V-Replica baseline, following the public ZK Vanguard Private Input Leakage documentation. |

The comparison summaries are:

| File | Meaning |
|---|---|
| `compare_all_summary.csv` | Aggregate variant comparison. |
| `compare_all_differences.csv` | Per-case differences between variants. |
| `compare_all_exclusive_findings.csv` | Findings exclusive to one variant. |
| `compare_all_report.md` | Markdown comparison report. |
| `paper_results_summary.csv` | Aggregated paper result table. |
| `paper_results_tp_mapping.csv` | Mapping from reported findings to manual true-positive audit decisions. |

## Variant Definitions

**ZKScope (`full`).** The full analysis pipeline: CCIG construction with compositional sub-circuit expansion, Phase I forward information flow via computation edges, and Phase II worklist-driven fixed-point leakage inference via constraint edges.

**No Composition (`no_unroll_*`).** During CCIG construction, sub-circuits outside the known-library set are treated as opaque boundaries. Phase I information propagation and Phase II leakage inference cannot trace through expanded sub-circuit structure. These variants isolate the contribution of compositional sub-circuit expansion.

**Single Pass (`single_pass`).** Phase II evaluates each constraint edge once without revisiting it, disabling fixed-point iteration. This variant isolates the contribution of iterative inference to cascading leakage.

**V-Replica (`vanguard_lite`).** A replica baseline following public ZK Vanguard documentation for Private Input Leakage. It performs per-template witness-flow tracking and whitelists standard `circomlib` cryptographic primitives. It reports native constraint-leakage and dataflow-leakage categories rather than ZKScope's full/partial leakage severity.

## Reproduction

Use `tools/run_evaluation.py` to run ZKScope over the dataset and `tools/compare_variants.py` to regenerate comparison summaries. Additional command examples are documented in `tools/README_Evaluation.md`.
