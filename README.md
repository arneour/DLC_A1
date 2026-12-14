# DLC Assignment 1 — Leakage-free intrusion detection on CIC-IDS2017

## Data (not in this repository)
1. Download `MachineLearningCSV.zip` and `MachineLearningCSV.md5` from the official CIC-IDS2017 page (folder `CIC-IDS-2017/CSVs`).
2. Verify: `md5sum -c MachineLearningCSV.md5`
3. Unzip into `data/` so the 8 CSVs are in `data/MachineLearningCVE/`. `data/` is git-ignored.

## Setup
```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run order
One notebook covers Tasks 1–6:
```bash
cd notebooks
jupyter nbconvert --to notebook --execute DLC_A1.ipynb --output DLC_A1_executed.ipynb
# or open it in Jupyter and use Kernel -> Restart & Run All
```
To use a different data path, set `CIC_DIR=/path/to/MachineLearningCVE`.
Outputs (figures, audit table, split manifest, result tables) go to `outputs/`.

## Seeds
- `SEED = 42`: splits, tuning subsample, LogisticRegression, HistGradientBoosting, NumPy
- `MLP_SEEDS = [0, 1, 2]`: PyTorch MLP runs (`torch.manual_seed`, shuffling generator)

## Rebuilding the splits
`outputs/split_manifest.csv.gz` holds `orig_idx` (row index in the concatenated raw data, files in sorted order),
`row_hash` (`pd.util.hash_pandas_object` of the cleaned feature vector) and `split` for every row.

## Hardware and run time
- Hardware: <CPU model, cores, RAM, OS>  ← fill in
- Expected run time on the full data: <measured> min  ← fill in (about 40–70 min on a 4–8 core laptop CPU)
- `SAMPLE_FRAC` in the first code cell: <1.0 or the value used>  ← if it's below 1.0, say so in the report
