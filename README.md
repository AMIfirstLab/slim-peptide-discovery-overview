# Small Peptide Discovery for Obesity Therapeutics

> [!IMPORTANT]
> **Project file access.** The complete project files are stored in the [private implementation repository](https://github.com/AMIfirstLab/slim-peptide-discovery). [See the actual file paths and access status](#project-file-access). Only authorized collaborators can open or download files labeled **Private**.
>
> References to a public demo describe the previously published implementation. Running the examples requires access to the implementation repository.


**A reproducible computational triage workflow for short peptide candidates.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB)
![Workflow](https://img.shields.io/badge/workflow-QC%20%7C%20descriptors%20%7C%20ranking-6842c2)
![Data](https://img.shields.io/badge/demo_candidates-synthetic-f28e8e)
![License](https://img.shields.io/badge/license-MIT-2ea44f)

> [!IMPORTANT]
> **Public demonstration notice.** This repository is a deliberately reduced and sanitized reference implementation derived from a broader internal peptide-discovery workflow. Proprietary candidate libraries, assay results, target-specific training data, partner information, model checkpoints, infrastructure, experiment identifiers, and selected screening code have been removed, generalized, masked, or replaced with synthetic examples. The public version communicates workflow structure and reproducibility practices; it is not a complete release of internal research assets and its scores are not experimental, therapeutic, or clinical findings.

## Executive summary

Early peptide discovery requires more than generating sequences. Candidate sets must be checked for valid residues, summarized with interpretable molecular descriptors, assessed across activity and developability objectives, and narrowed to a tractable set for experimental follow-up. This repository packages those steps into a deterministic reference workflow for obesity-therapeutic research.

The public demonstration uses a GLP-1 receptor example to illustrate sequence-level triage. It computes length, approximate molecular weight, hydropathy, aromatic fraction, and a charge proxy; produces deterministic surrogate signals for activity, DPP-4 stability, signaling behavior, immunogenicity, and developability; and ranks candidates using a transparent weighted score. A simple multi-objective flag identifies candidates that clear minimum activity, stability, and developability thresholds.

## Research question

> Given a collection of short peptide sequences, which candidates should receive limited experimental capacity first, and which evidence gaps should remain visible before that decision?

The repository answers only the computational-prioritization portion. It does not estimate binding affinity from a validated model, reproduce an assay, or replace synthesis, cell-based studies, stability measurements, pharmacokinetics, toxicology, or expert review.

## Workflow goals

- reject invalid amino-acid sequences before scoring;
- compute reproducible and interpretable sequence descriptors;
- separate activity, stability, immunogenicity, and developability signals;
- avoid hiding every objective inside one score;
- preserve ranked candidate-level outputs for review;
- keep the public demonstration lightweight and deterministic;
- provide clear boundaries between surrogate logic and experimental evidence.

## Workflow architecture

![Small peptide discovery workflow](assets/workflow.svg)

```text
FASTA candidate sequences
          |
          v
sequence parsing and residue validation
          |
          v
interpretable molecular descriptors
          |
          +--> GLP-1R activity surrogate
          +--> DPP-4 stability surrogate
          +--> signaling-bias surrogate
          +--> immunogenicity surrogate
          +--> developability surrogate
          |
          v
weighted candidate score + multi-objective flag
          |
          v
ranked_candidates.csv for experimental review
```

The broader research framing can accommodate obesity-related targets such as MC4R, GHSR, and NPY1R, together with off-target, nonspecific-binding, and toxicity signals. The checked-in executable is specifically a compact GLP-1R extension example; those broader target models are not present in the public code.

## Sequence validation and descriptors

Only the 20 standard amino-acid symbols are accepted. Empty sequences or any unsupported residue raise an explicit error before scoring.

| Descriptor | Public implementation |
|---|---|
| Length | Number of residues |
| Molecular weight | Sum of residue masses minus peptide-bond water losses |
| GRAVY | Mean Kyte-Doolittle-style hydropathy value |
| Aromatic fraction | Fraction of F, W, and Y residues |
| Net-charge proxy | K and R plus partial H, minus D and E |

These are sequence-derived approximations. They do not account for terminal modifications, cyclization, noncanonical residues, formulation, pH-dependent microstates, higher-order structure, or analytical uncertainty.

## Surrogate scoring

The demonstration combines interpretable sequence heuristics with deterministic SHA-256-derived variation. Identical sequences always receive identical scores regardless of run order. The variation is included to exercise ranking behavior; it is not a learned biological signal.

The composite score uses:

| Component | Weight |
|---|---:|
| GLP-1R activity surrogate | 0.35 |
| DPP-4 stability surrogate | 0.25 |
| Signaling-selectivity surrogate | 0.15 |
| Low-immunogenicity term | 0.10 |
| Developability surrogate | 0.15 |

```text
candidate score =
    0.35 x activity
  + 0.25 x stability
  + 0.15 x signaling
  + 0.10 x (1 - immunogenicity)
  + 0.15 x developability
```

A candidate receives `pareto_flag=true` when activity, DPP-4 stability, and developability are each at least 0.55. This is a transparent screening rule, not a mathematically complete Pareto-front calculation across every objective.

## Quick start

### Requirements and installation

- Python 3.10 or later
- No third-party runtime dependency for the public demonstration

```bash
git clone https://github.com/AMIfirstLab/slim-peptide-discovery.git
cd slim-peptide-discovery
python -m venv .venv
python -m pip install -e .
```

Activate the environment with `.venv\\Scripts\\Activate.ps1` on PowerShell or `source .venv/bin/activate` on macOS and Linux.

### Run the demonstration

```bash
python scripts/run_demo.py
glp1screen --input data/example_peptides.fasta --output results/demo/ranked_candidates.csv --top-k 5
python -m unittest discover -s tests -v
```

The script screens the checked-in synthetic FASTA file and rewrites the ranked CSV deterministically.

## Input and output contract

Input is standard FASTA. The record identifier is taken from the first token after `>`, and multiline sequences are joined and converted to uppercase.

The generated CSV contains:

| Group | Fields |
|---|---|
| Identity | `peptide_id`, `sequence`, `rank` |
| Descriptors | `length`, `mw`, `gravy`, `aromatic_fraction`, `net_charge_proxy` |
| Surrogates | `glp1r_activity`, `dpp4_stability`, `signaling_bias_proxy`, `immunogenicity_proxy`, `developability` |
| Prioritization | `glp1_candidate_score`, `pareto_flag` |

Configuration in `config/screen.json` documents the intended target, component weights, and nominal sequence constraints. The executable scoring function currently owns the public demonstration weights and thresholds; users extending the project should consolidate configuration and enforcement before treating it as a reusable screening service.

## Repository layout

```text
slim-peptide-discovery/
|-- assets/workflow.svg         # Public workflow overview
|-- config/screen.json          # Target, weights, and nominal constraints
|-- data/example_peptides.fasta # Synthetic candidate sequences
|-- docs/MODEL_CARD.md          # Intended use and interpretation
|-- results/demo/               # Reproducible ranked output
|-- scripts/run_demo.py         # End-to-end demonstration
|-- src/glp1screen/
|   |-- screen.py               # Parsing, descriptors, surrogates, ranking
|   `-- cli.py                  # Command-line interface
`-- tests/test_screen.py        # Descriptor, validation, and ranking tests
```

## Validation and extension roadmap

```bash
python -m unittest discover -s tests -v
```

A scientifically meaningful extension would require:

1. assay-linked target-specific labels with stable provenance;
2. train-validation-test separation at an appropriate sequence or study grouping level;
3. calibrated activity and uncertainty models;
4. protease stability, aggregation, solubility, nonspecific binding, and off-target evidence;
5. noncanonical residue and modification-aware descriptors;
6. prospective synthesis and blinded experimental validation;
7. an experiment-to-model feedback loop with versioned decisions.

## Scope and limitations

- The example sequences and scores are synthetic demonstration artifacts.
- Surrogate values are deterministic heuristics, not learned or calibrated predictions.
- Molecular weight and charge are simplified sequence-level approximations.
- The public code does not execute ESM2, docking, molecular dynamics, or structure prediction.
- The Pareto flag is a threshold rule and does not represent a complete multi-objective optimization study.
- Rankings do not establish receptor activity, selectivity, stability, toxicity, manufacturability, or clinical benefit.
- Results are suitable only for software validation and workflow discussion until experimentally validated.

## Responsible use and license

Use outputs only as computational triage hypotheses. Every shortlisted sequence requires independent review and experimental evidence. Code is available under the [MIT License](LICENSE); candidate sequences and downstream datasets remain subject to their own terms.

## Project file access

| File path | Access |
| --- | --- |
| [`.github/workflows/ci.yml`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/.github/workflows/ci.yml) | **Private** |
| [`.gitignore`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/.gitignore) | **Private** |
| [`LICENSE`](./LICENSE) | Public |
| [`README.md`](./README.md) | Public |
| [`assets/workflow.svg`](./assets/workflow.svg) | Public |
| [`assets/비만 치료제 개발을 위한 스몰 펩타이드 후보물질 탐색 경험.png`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/assets/%EB%B9%84%EB%A7%8C%20%EC%B9%98%EB%A3%8C%EC%A0%9C%20%EA%B0%9C%EB%B0%9C%EC%9D%84%20%EC%9C%84%ED%95%9C%20%EC%8A%A4%EB%AA%B0%20%ED%8E%A9%ED%83%80%EC%9D%B4%EB%93%9C%20%ED%9B%84%EB%B3%B4%EB%AC%BC%EC%A7%88%20%ED%83%90%EC%83%89%20%EA%B2%BD%ED%97%98.png) | **Private** |
| [`assets/비만 치료제 개발을 위한 스몰 펩타이드 후보물질 탐색 경험2.png`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/assets/%EB%B9%84%EB%A7%8C%20%EC%B9%98%EB%A3%8C%EC%A0%9C%20%EA%B0%9C%EB%B0%9C%EC%9D%84%20%EC%9C%84%ED%95%9C%20%EC%8A%A4%EB%AA%B0%20%ED%8E%A9%ED%83%80%EC%9D%B4%EB%93%9C%20%ED%9B%84%EB%B3%B4%EB%AC%BC%EC%A7%88%20%ED%83%90%EC%83%89%20%EA%B2%BD%ED%97%982.png) | **Private** |
| [`config/screen.json`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/config/screen.json) | **Private** |
| [`data/example_peptides.fasta`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/data/example_peptides.fasta) | **Private** |
| [`docs/MODEL_CARD.md`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/docs/MODEL_CARD.md) | **Private** |
| [`pyproject.toml`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/pyproject.toml) | **Private** |
| [`results/demo/ranked_candidates.csv`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/results/demo/ranked_candidates.csv) | **Private** |
| [`scripts/run_demo.py`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/scripts/run_demo.py) | **Private** |
| [`src/glp1screen/__init__.py`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/src/glp1screen/__init__.py) | **Private** |
| [`src/glp1screen/cli.py`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/src/glp1screen/cli.py) | **Private** |
| [`src/glp1screen/screen.py`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/src/glp1screen/screen.py) | **Private** |
| [`tests/test_screen.py`](https://github.com/AMIfirstLab/slim-peptide-discovery/blob/cd296b1625b742c50fba4912257207f7cf080a20/tests/test_screen.py) | **Private** |
