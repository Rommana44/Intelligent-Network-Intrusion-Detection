# Intelligent Network Intrusion Detection System

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.2+-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Dataset](https://img.shields.io/badge/Dataset-CIC--IDS2017-blue)](https://www.unb.ca/cic/datasets/ids-2017.html)
[![License](https://img.shields.io/badge/License-Educational-lightgrey)](#license)

> An end-to-end machine learning project that identifies malicious network traffic using the CIC-IDS-2017 dataset.

<div align="center">

**Benign traffic** &nbsp;|&nbsp; **Malicious traffic** &nbsp;|&nbsp; **Capture-day-aware evaluation**

</div>

---

## Table of Contents

- [Overview](#overview)
- [Highlights](#highlights)
- [Results](#results)
- [Repository Structure](#repository-structure)
- [Dataset](#dataset)
- [Evaluation Strategy](#evaluation-strategy)
- [Getting Started](#getting-started)
- [Running the Project](#running-the-project)
- [Model Artifact](#model-artifact)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Disclaimer](#disclaimer)

---

## Overview

This project classifies network flows as:

- `0` — **Benign**
- `1` — **Malicious**

It provides a complete, reproducible workflow covering streaming data ingestion, duplicate removal, preprocessing, model comparison, capture-day-aware cross-validation, attack-family analysis, and model export.

The result is a focused binary intrusion detection system built with a production-conscious evaluation design rather than random train-test splitting alone.

---

## Highlights

- **Streaming ingestion** for all eight CIC-IDS-2017 Parquet files
- **Disk-backed deduplication** using SQLite instead of a memory-heavy hash set
- **Uniform primary sampling** across 20,000 unique network flows
- **Leakage-conscious evaluation** using a pre-declared Wednesday test day
- **Nested group cross-validation** across capture days
- **Train-fold-only preprocessing** inside model pipelines
- **Five-model comparison**, including Logistic Regression and a dummy baseline
- **Comprehensive reporting** with ROC-AUC, precision, recall, F1, F2, and average precision
- **Saved model export** for follow-up analysis

---

## Results

### Selected Model

**Logistic Regression** was selected during capture-day-aware model comparison.

### Wednesday Held-Out Performance

| Metric | Score |
|:--|--:|
| Accuracy | **83.59%** |
| Balanced Accuracy | **79.35%** |
| Malicious Precision | **83.35%** |
| Malicious Recall | **65.62%** |
| Malicious F1 | **73.43%** |
| Malicious F2 | **68.54%** |
| ROC-AUC | **91.69%** |
| Average Precision | **82.61%** |
| Specificity | **93.07%** |
| False Positive Rate | **6.93%** |

### Confusion Matrix

|  | Predicted Benign | Predicted Malicious |
|:--|--:|--:|
| **Actual Benign** | 3,158 | 235 |
| **Actual Malicious** | 616 | 1,176 |

The model detected 1,176 malicious flows and missed 616. These numbers reflect the fixed 0.50 decision threshold on the untouched Wednesday capture day.

---

## Repository Structure

```text
machine_project/
├── IDS_Project_Description.pdf
├── IDS_Submission/
│   ├── Data/
│   │   ├── Benign-Monday-no-metadata.parquet
│   │   ├── Botnet-Friday-no-metadata.parquet
│   │   ├── Bruteforce-Tuesday-no-metadata.parquet
│   │   ├── DDoS-Friday-no-metadata.parquet
│   │   ├── DoS-Wednesday-no-metadata.parquet
│   │   ├── Infiltration-Thursday-no-metadata.parquet
│   │   ├── Portscan-Friday-no-metadata.parquet
│   │   └── WebAttacks-Thursday-no-metadata.parquet
│   ├── IDS_Project_Final_Notebook_Quality_Improved.ipynb
│   ├── final_ids_model.joblib
│   └── requirements.txt
└── README.md
```

---

## Dataset

The project uses the [CIC-IDS-2017](https://www.unb.ca/cic/datasets/ids-2017.html) network traffic dataset.

| Capture Day | File |
|:--|:--|
| Monday | `Benign-Monday-no-metadata.parquet` |
| Tuesday | `Bruteforce-Tuesday-no-metadata.parquet` |
| Wednesday | `DoS-Wednesday-no-metadata.parquet` |
| Thursday | `Infiltration-Thursday-no-metadata.parquet` |
| Thursday | `WebAttacks-Thursday-no-metadata.parquet` |
| Friday | `Botnet-Friday-no-metadata.parquet` |
| Friday | `DDoS-Friday-no-metadata.parquet` |
| Friday | `Portscan-Friday-no-metadata.parquet` |

Place the files in the notebook directory, a `Data/` or `data/` subdirectory, or `/kaggle/input`.

---

## Evaluation Strategy

Wednesday was declared as the final test day before model selection.

| Item | Value |
|:--|:--|
| Development capture days | Monday, Tuesday, Thursday, Friday |
| Untouched test day | Wednesday |
| Primary modelling sample | 20,000 unique flows |
| Final test sample | 5,185 flows |
| Deduplicated full dataset | 2,231,806 labelled flows |
| Decision threshold | 0.50 |

The development workflow used Friday, Thursday, and Tuesday as outer group-CV holdouts. The benign-only Monday capture remained in every training fold.

### Models Compared

- Dummy baseline
- Logistic Regression
- Decision Tree
- Random Forest
- HistGradientBoosting

---

## Getting Started

### Prerequisites

- Python 3.10+
- Jupyter Notebook or VS Code
- CIC-IDS-2017 Parquet files

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

**Windows**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
cd IDS_Submission
pip install -r requirements.txt
```

### Core dependencies

```text
numpy
pandas
pyarrow
matplotlib
seaborn
scikit-learn
ipykernel
jupyter
joblib
```

---

## Running the Project

Start Jupyter:

```bash
jupyter notebook IDS_Project_Final_Notebook_Quality_Improved.ipynb
```

Run every cell from top to bottom in a clean session.

The notebook:

1. Locates and streams all eight dataset files.
2. Detects duplicate flows with a temporary SQLite index.
3. Builds the bounded representative modelling sample.
4. Compares model families using capture-day-aware cross-validation.
5. Refits the selected Logistic Regression pipeline.
6. Evaluates it on the untouched Wednesday capture day.
7. Exports `final_ids_model.joblib`.

---

## Model Artifact

The final pipeline is saved at:

```text
IDS_Submission/final_ids_model.joblib
```

The artifact includes a custom preprocessing function. A standalone deployment should move that function into a Python module and ensure it is importable before loading the joblib file:

```python
import joblib

model = joblib.load("IDS_Submission/final_ids_model.joblib")
```

This portability issue can be resolved by placing custom preprocessing logic in a dedicated module such as `preprocessing.py`.

---

## Limitations

- The primary model sample contains 20,000 flows.
- CIC-IDS-2017 may contain capture and duplication artifacts.
- Rare attack families are difficult to evaluate with a representative sample.
- Heartbleed was not represented in the primary test sample.
- The 0.50 threshold was fixed in advance and was not optimized for an operational SOC.
- Model performance should be validated on newer and independently collected traffic.

---

## Future Improvements

- [ ] Add standalone preprocessing and inference modules
- [ ] Add a command-line or REST prediction interface
- [ ] Calibrate the decision threshold on a separate operational period
- [ ] Improve rare and zero-day attack detection
- [ ] Compare additional ensemble and temporal models
- [ ] Add SHAP or permutation-based model explainability
- [ ] Add automated tests and continuous integration
- [ ] Containerize the inference pipeline

---

## Disclaimer

This repository is intended for research and educational use. It should not be deployed as the sole security control in a production environment without independent validation, operational threshold calibration, and additional monitoring.

---

## License

No repository license is currently specified. Add a license file before reusing or distributing this project outside an educational context.

