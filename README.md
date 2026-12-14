# DLC Assignment 1 — Leakage-free intrusion detection on CIC-IDS2017

Course: Deep Learning in Cybersecurity (DLC), Assignment 1.
Binary classification of CIC-IDS2017 network flows (BENIGN = 0, any attack = 1) with a pipeline that
prevents information leakage, three models (logistic regression, gradient boosting, PyTorch MLP) and a
deliberately leaky pipeline for comparison.

## Repository layout
```
notebooks/DLC_A1.ipynb      all tasks 1–6, executed top to bottom with outputs
outputs/                    figures, audit table, result tables, split manifest (written by the notebook)
report/report.tex           report source (IEEE conference template)
requirements.txt            pinned package versions
data/                       dataset location — NOT in the repository
```

## 1. Data (not included)
1. From the official CIC-IDS2017 page (folder `CIC-IDS-2017/CSVs`) download
   `MachineLearningCSV.zip` and `MachineLearningCSV.md5`.
2. Verify the archive:
   ```bash
   md5 -r MachineLearningCSV.zip        # macOS
   md5sum MachineLearningCSV.zip        # Linux
   cat MachineLearningCSV.md5           # must show the same hash: 4f83860afbf29cac8163854095bf6cf7
   ```
3. Unzip so that the 8 CSV files are in `data/MachineLearningCVE/`.

## 2. Environment
Python 3.12 (any 3.10+ should work).
```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
Key versions: numpy 2.5.5, pandas 3.1.2, scikit-learn 1.10.0, torch 2.15.0, matplotlib 3.11.2.

## 3. Run
```bash
cd notebooks
jupyter notebook DLC_A1.ipynb        # then Kernel -> Restart & Run All
```
or non-interactively:
```bash
cd notebooks
jupyter nbconvert --to notebook --execute DLC_A1.ipynb --output DLC_A1_executed.ipynb
```
A different data path can be set with the environment variable `CIC_DIR=/path/to/MachineLearningCVE`.

Run order inside the notebook: Task 1 audit → Task 2 cleaning, splits, overlap check, manifest →
Task 3 baselines → Task 4 MLP (3 seeds) → Task 5 test evaluation (test set used once) → Task 6 leakage experiment.

## 4. Settings and seeds
| Setting | Value | Meaning |
|---|---|---|
| `SEED` | 42 | splits, sampling, tuning subsample, sklearn models |
| `MLP_SEEDS` | 0, 1, 2 | PyTorch MLP runs (`torch.manual_seed`, shuffle generator) |
| `SAMPLE_FRAC` | 0.5 | stratified 50 % sample by label (8 GB RAM); use 1.0 with 16 GB+ |
| `TUNE_N` | 200,000 | train subsample for baseline hyperparameter search only |
| `MAX_EPOCHS` / `PATIENCE` | 100 / 5 | MLP early stopping on validation PR-AUC |

## 5. Rebuilding the splits
`outputs/split_manifest.csv.gz` has one row per cleaned flow: `orig_idx` (row index in the concatenated
sampled data, files in sorted name order), `row_hash` (`pd.util.hash_pandas_object` of the cleaned
feature vector) and `split` (train / val / test).

## 6. Hardware and run time
- MacBook Air, Apple M2, 8 GB RAM, macOS, CPU only (no GPU)
- Full notebook run: about 5 minutes with `SAMPLE_FRAC = 0.5`
  (MLP: ~37 s per seed; HGB final fit ~11 s; logistic regression ~10 s)

## 7. Main results (test set, threshold chosen on validation: max recall at FPR ≤ 1 %)
| Model | PR-AUC | F1 | Recall | FPR |
|---|---|---|---|---|
| Logistic regression | 0.9753 | 0.9325 | 0.9263 | 1.06 % |
| HistGradientBoosting | 0.9980 | 0.9804 | 0.9997 | 0.70 % |
| MLP (64-128-64-1) | 0.9996 | 0.9730 | 0.9984 | 0.94 % |

Train / validation / test overlap after deduplication: 0 / 0 / 0 feature vectors.
