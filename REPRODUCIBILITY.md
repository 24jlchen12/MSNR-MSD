# Reproducibility Notes

This document summarizes how to reproduce the main experiments reported for MSNR-MSD.

## Hardware and Software

The manuscript experiments were run with:

- GPU: NVIDIA GeForce RTX 4060 Ti
- Python: 3.10.11
- PyTorch: 2.0.0
- CUDA: 11.8
- Transformers: 4.29.1
- NumPy: 1.22.4
- scikit-learn: 1.2.2

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

## Data

Download and prepare MUStARD/MUStARD++ from the original public repositories:

- https://github.com/soujanyaporia/MUStARD
- https://github.com/cfiltnlp/MUStARD_Plus_Plus

Place the processed fold files in a directory such as `fold_0/`. See `data/README.md` for the expected file names.

## Default Run

```bash
export BART_MODEL_PATH=facebook/bart-base
export MSNR_MSD_DATA_DIR=./fold_0
export MSNR_MSD_FOLD=0
export MSNR_MSD_SEED=777
export MSNR_MSD_EPOCHS=20
export MSNR_MSD_BATCH_SIZE=16
jupyter notebook MSNR-MSD.ipynb
```

On Windows PowerShell:

```powershell
$env:BART_MODEL_PATH = "facebook/bart-base"
$env:MSNR_MSD_DATA_DIR = ".\\fold_0"
$env:MSNR_MSD_FOLD = "0"
$env:MSNR_MSD_SEED = "777"
$env:MSNR_MSD_EPOCHS = "20"
$env:MSNR_MSD_BATCH_SIZE = "16"
jupyter notebook MSNR-MSD.ipynb
```

## Five-Fold Evaluation

For the MUStARD speaker-dependent protocol, prepare `fold_0` to `fold_4`. Run the notebook once per fold by changing:

```bash
export MSNR_MSD_FOLD=1
export MSNR_MSD_DATA_DIR=./fold_1
```

Average accuracy, weighted precision, weighted recall, and weighted F1 across the five runs.

## Paper-Aligned Defaults

The release notebook uses:

- DCM audio mode: `redundancy`
- DCM visual mode: `no_masking`
- `rho_max`: `0.8`
- SNM memory size: `64`
- Optimizer: `AdamW`
- Learning rate: `1e-4`
- Batch size: `16`
- Epochs: `20`

## Expected Results

Because MUStARD is small, exact scores may vary across seeds, hardware, and dependency versions. For closest reproduction, use the same seed, dependency versions, and feature extraction pipeline.

## Non-Redistributed Artifacts

This release does not include:

- Raw third-party datasets.
- Extracted third-party feature files.

The repository provides implementation code, configuration, data-source instructions, and reproducibility details.
