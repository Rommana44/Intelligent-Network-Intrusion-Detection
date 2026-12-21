# Intelligent Network Intrusion Detection System

An intrusion detection project that uses machine learning to classify network flows as **Benign** or **Malicious**. The project analyzes the CIC-IDS-2017 dataset and provides a complete, reproducible Jupyter Notebook workflow.

## Project Overview

The primary model uses a binary classification approach:

- **0 — Benign**
- **1 — Malicious**

The workflow includes data loading, streaming deduplication, preprocessing, capture-day-aware model selection, final evaluation, attack-family analysis, and model export.

## Key Features

- Streams all eight CIC-IDS-2017 Parquet files in batches
- Uses a disk-backed SQLite index to remove duplicate flows
- Keeps a bounded uniform random sample for representative evaluation
- Separates a label-aware sample for supplementary class-coverage analysis
- Prevents capture-day overlap between development and test data
- Evaluates Logistic Regression, Random Forest, Decision Tree, HistGradientBoosting, and a dummy baseline
- Uses nested, capture-day-aware cross-validation
- Reports confusion matrices, ROC-AUC, precision, recall, F1, F2, and average precision
- Saves the selected model to `final_ids_model.joblib`

## Repository Structure

```text
machine_project/
├── IDS_Project_Description.pdf
└── IDS_Submission/
    ├── Data/
    │   ├── Benign-Monday-no-metadata.parquet
    │   ├── Botnet-Friday-no-metadata.parquet
    │   ├── Bruteforce-Tuesday-no-metadata.parquet
    │   ├── DDoS-Friday-no-metadata.parquet
    │   ├── DoS-Wednesday-no-metadata.parquet
    │   ├── Infiltration-Thursday-no-metadata.parquet
    │   ├── Portscan-Friday-no-metadata.parquet
    │   └── WebAttacks-Thursday-no-metadata.parquet
    ├── IDS_Project_Final_Notebook_Quality_Improved.ipynb
    ├── final_ids_model.joblib
    └── requirements.txt
```

## Dataset

This project uses CIC-IDS-2017 network traffic data stored in eight Parquet files.

| Capture Day | Dataset File |
|---|---|
| Monday | `Benign-Monday-no-metadata.parquet` |
| Tuesday | `Bruteforce-Tuesday-no-metadata.parquet` |
| Wednesday | `DoS-Wednesday-no-metadata.parquet` |
| Thursday | `Infiltration-Thursday-no-metadata.parquet` |
| Thursday | `WebAttacks-Thursday-no-metadata.parquet` |
| Friday | `Botnet-Friday-no-metadata.parquet` |
| Friday | `DDoS-Friday-no-metadata.parquet` |
| Friday | `Portscan-Friday-no-metadata.parquet` |

The notebook supports placing the files in:

- The notebook directory
- A `Data/` subdirectory
- A `data/` subdirectory
- `/kaggle/input` for Kaggle environments

## Evaluation Method

To reduce temporal leakage, Wednesday was selected before modelling as the final held-out test day.

- **Final test day:** Wednesday
- **Development capture days:** Monday, Tuesday, Thursday, and Friday
- **Model tuning:** Capture-day-aware group cross-validation
- **Final threshold:** 0.50, fixed before test evaluation
- **Primary modelling sample:** 20,000 unique flows
- **Final test sample:** 5,185 flows
- **Full dataset deduplicated:** 2,231,806 unique labelled flows

Friday, Thursday, and Tuesday were used as outer cross-validation holdouts. Monday remained a benign-only training day in every development fold.

## Results

The selected model was **Logistic Regression**.

### Primary Held-Out Wednesday Evaluation

| Metric | Result |
|---|---:|
| Accuracy | 83.59% |
| Balanced Accuracy | 79.35% |
| Malicious Precision | 83.35% |
| Malicious Recall | 65.62% |
| Malicious F1 | 73.43% |
| Malicious F2 | 68.54% |
| ROC-AUC | 91.69% |
| Average Precision | 82.61% |
| Specificity | 93.07% |
| False Positive Rate | 6.93% |

### Confusion Matrix

|  | Predicted Benign | Predicted Malicious |
|---|---:|---:|
| **Actual Benign** | 3,158 | 235 |
| **Actual Malicious** | 616 | 1,176 |

The model correctly identifies most benign traffic, but misses 616 malicious flows in the held-out Wednesday sample. The final threshold is deployment-specific and should be recalibrated on a separate SOC or operational calibration period.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Activate it on Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
cd IDS_Submission
pip install -r requirements.txt
```

## Usage

### Run the notebook

```bash
jupyter notebook IDS_Project_Final_Notebook_Quality_Improved.ipynb
```

Run every cell from top to bottom in a clean Python session.

The notebook will:

1. Scan the eight dataset files.
2. Detect duplicate network flows.
3. Create a representative modelling sample.
4. Compare model families.
5. Tune the selected model.
6. Evaluate the final pipeline on Wednesday.
7. Save `final_ids_model.joblib`.

## Requirements

- Python 3.10 or newer
- NumPy
- Pandas
- PyArrow
- Matplotlib
- Seaborn
- Scikit-learn 1.2 or newer
- Jupyter
- IPython

## Model Artifact

The notebook saves the final Logistic Regression pipeline as:

```text
IDS_Submission/final_ids_model.joblib
```

The artifact currently contains a custom preprocessing function. Because it is defined inside the notebook, it may require the notebook's preprocessing function to be registered under the same module name before standalone loading:

```python
import joblib

model = joblib.load("IDS_Submission/final_ids_model.joblib")
```

For fully portable deployment, move custom preprocessing functions into a standalone Python module and update the notebook to save them with that module.

## Limitations

- The representative primary sample contains only 20,000 flows.
- A held-out operational dataset is required for deployment validation.
- CIC-IDS-2017 contains known capture and duplication artifacts.
- The 0.50 threshold was not optimized on the final test day.
- Some attack families are absent or underrepresented in the Wednesday holdout.
- The model should be recalibrated and tested before use in a production SOC environment.

## Future Improvements

- Export the preprocessing function and model into a standalone Python package
- Add a command-line or REST inference interface
- Evaluate calibrated thresholds on a separate operational period
- Experiment with class weighting and stronger regularization
- Improve performance on rare attack families
- Use newer network traffic datasets or live network captures
- Add automated tests and CI
- Add model explainability using SHAP or permutation importance

## Disclaimer

This project is intended for research and educational use. It should not be deployed as the sole security mechanism without independent validation, operational calibration, and additional monitoring controls.

