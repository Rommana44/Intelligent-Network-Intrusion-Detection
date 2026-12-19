# Intelligent Network Intrusion Detection System

### CIC-IDS-2017 | Benign vs. Malicious Traffic

![Python 3.14](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Project-Jupyter%20Notebook-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

An end-to-end machine-learning notebook for exploring CIC-IDS-2017 network-flow data, comparing intrusion-detection models, and evaluating a binary classifier's ability to detect malicious traffic.

> **At a glance:** eight Parquet datasets, capture-day-aware evaluation, model comparison and tuning, and detailed binary and attack-family metrics.

## Contents

- [Overview](#overview)
- [Repository structure](#repository-structure)
- [Dataset](#dataset)
- [Installation](#installation)
- [Run the notebook](#run-the-notebook)
- [Evaluation design](#evaluation-design)
- [Runtime and memory](#runtime-and-memory)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)

## Overview

The project classifies each network flow as **Benign (0)** or **Malicious (1)**. It compares a dummy baseline with logistic regression, decision tree, random forest, and histogram gradient boosting.

The preprocessing pipeline handles infinite values, imputes missing data, and removes constant features inside each training fold. The notebook reports class metrics, confusion matrices, ROC and precision-recall curves, and detection recall for individual attack families.

This is an offline research project, not a live network monitor.

## Repository structure

```text
machine_project/
├── IDS_Project_Description.pdf
├── README.md
└── IDS_Submission/
    ├── Data/
    │   └── *.parquet
    ├── IDS_Project_Final_Notebook_Ready_For_Submission.ipynb
    └── requirements.txt
```

## Dataset

Place the eight CIC-IDS-2017 Parquet files in `IDS_Submission/Data/`. The notebook searches recursively from its working directory, but this location is recommended.

| File | Capture day |
|---|---|
| `Benign-Monday-no-metadata.parquet` | Monday |
| `Botnet-Friday-no-metadata.parquet` | Friday |
| `Bruteforce-Tuesday-no-metadata.parquet` | Tuesday |
| `DDoS-Friday-no-metadata.parquet` | Friday |
| `DoS-Wednesday-no-metadata.parquet` | Wednesday |
| `Infiltration-Thursday-no-metadata.parquet` | Thursday |
| `Portscan-Friday-no-metadata.parquet` | Friday |
| `WebAttacks-Thursday-no-metadata.parquet` | Thursday |

All eight files are required to run the notebook from beginning to end. If you choose not to store the datasets in your GitHub repository, obtain them separately and place them in the folder above.

## Installation

The steps below are for Windows PowerShell. Run them from the repository root. Python 3.14 was used to validate this environment.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

### Lightweight setup for VS Code

Install the libraries used by the notebook without installing the full JupyterLab/Notebook bundle:

```powershell
python -m pip install numpy pandas pyarrow matplotlib seaborn scikit-learn ipykernel jinja2
```

`jinja2` is required for the notebook's formatted Pandas tables.

### Full Jupyter installation

To install the complete environment defined by this project, including Jupyter:

```powershell
python -m pip install -r .\IDS_Submission\requirements.txt
```

## Run the notebook

1. Install the **Python** and **Jupyter** extensions in VS Code.
2. Open `IDS_Submission\IDS_Project_Final_Notebook_Ready_For_Submission.ipynb`.
3. Select the notebook kernel at `.venv\Scripts\python.exe`.
4. Run all cells in order, starting from the first cell.

After a kernel restart, rerun the cells from the beginning to restore variables and model state.

## Evaluation design

- **Primary evaluation:** one complete capture day is held out from model development and used for final testing. This reduces the chance that related flows from a day appear in both training and test sets.
- **Model selection and tuning:** performed only on development data. Grid search uses leave-one-capture-day-out cross-validation; the held-out test day is not used for tuning.
- **Supplementary evaluation:** a separate label-stratified row split improves representation of rare attack labels, but flows from the same capture day can cross partitions. Treat its results as supplementary and potentially more optimistic.
- **Attack-family metrics:** measure binary detection recall for each attack label; the classifier does not predict the exact attack type.

Some attack families occur on only one capture day. As a result, a strict day-based split may not include every family on both sides. Interpret per-family scores alongside their support and confidence intervals.

## Runtime and memory

The primary experiment defaults to `MAX_ROWS = None`, which uses all cleaned rows and can require substantial memory and time. The supplementary experiment is capped at `STRATIFIED_MAX_ROWS = 200_000`.

For an exploratory run on limited hardware, set `MAX_ROWS` to a positive integer in the notebook's runtime settings cell. Report that cap with any results; metrics from sampled data must not be presented as full-dataset results. The notebook retains rare labels and raises an error if the cap is too small to do so safely.

Grid search runs one job at a time to reduce peak memory use. This lowers parallel resource usage but can make tuning slower.

## Limitations

- CIC-IDS-2017 represents a specific lab environment; results may not generalize to other networks.
- A single held-out capture day is informative but is not a substitute for repeated evaluation on independent data.
- The label-stratified split is more optimistic than the primary day-disjoint evaluation.
- This notebook does not provide live traffic ingestion, alert triage, or production deployment controls.

## Troubleshooting

| Issue | What to check |
|---|---|
| `ModuleNotFoundError` | Confirm the notebook uses `.venv\Scripts\python.exe`, then install the missing package in that environment. |
| Missing Parquet file | Verify all eight exact filenames are under `IDS_Submission\Data\`. |
| Pandas `.style` error mentioning Jinja2 | Install it with `python -m pip install jinja2` in the active environment. |
| Memory error during training | Close memory-heavy applications and use a documented `MAX_ROWS` cap for an exploratory run. |
| Variables missing after a kernel restart | Rerun the notebook from the first cell. |

## Project files

- [Analysis notebook](IDS_Submission/IDS_Project_Final_Notebook_Ready_For_Submission.ipynb)
- [Python requirements](IDS_Submission/requirements.txt)
- [Project description](IDS_Project_Description.pdf)
