# Mangrove Segmentation v6

An experimental research project for semantic segmentation of mangroves from Sentinel-2 imagery. The repository contains a training notebook, saved model artifacts, preview images, and an unfinished command-line inference scaffold.

## Project status

The notebook and its saved artifacts document the v6 experiment. The scripts under `src/` are **not a complete inference application**: `src/config.py`, `src/inference.py`, and `src/utils.py` are empty, while `src/infer.py` still contains placeholder satellite and video paths. The advertised CLI therefore cannot currently run end to end. Treat the notebook and recorded artifacts as the available reference until those modules are implemented and checked.

## Repository contents

- `mangrove_segmentation_v6.ipynb`: experiment notebook
- `training_log.csv` and `training_history.png`: recorded training history
- `predictions_preview.png`: visual preview from the experiment
- `mangrove_v6.keras`: model artifact tracked with Git LFS
- `mangrove_v6_norm_stats.npz`: normalization artifact tracked with Git LFS
- `src/`: incomplete inference scaffold

## Environment

Install Git LFS before cloning so the model files are downloaded as real artifacts rather than pointer files:

```bash
git lfs install
git clone https://github.com/aayushraman07/Mangrove-Segmentation.git
cd Mangrove-Segmentation
git lfs pull
```

The notebook dependencies are listed in `requirements.txt`:

```bash
python -m pip install -r requirements.txt
```

Open the notebook in Jupyter and run its cells in order. Dataset access may require Kaggle credentials. The notebook’s recorded metrics describe that run; use a separate held-out test set and document its provenance before presenting them as generalization results.

## Contributions

Before using the inference scaffold, implement and validate the missing configuration, preprocessing, tiling, and output-writing code. Update this README with supported input formats and a working command only after that path has been exercised.