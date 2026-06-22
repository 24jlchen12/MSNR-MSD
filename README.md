# MSNR-MSD

This repository contains the public implementation package for **Modal and Scenario Noise Reduction for Multimodal Sarcasm Detection**.

MSNR-MSD addresses two noise sources in multimodal sarcasm detection:

- **Modal noise**, handled by Dual-layer Modal Noise Reduction (DMNR), including redundancy-aware Dynamic Context Masking (DCM) and target-driven gated attention.
- **Scenario noise**, handled by Scenario Noise Mitigation (SNM), a lightweight memory-bank calibration module.

The release focuses on the main MUStARD/MUStARD++ sarcasm-detection experiments. Trained checkpoint files and third-party datasets are not redistributed in this repository.

## Repository Structure

```text
MSNR-MSD/
├── MSNR-MSD.ipynb
├── README.md
├── requirements.txt
├── configs/
│   └── msnr_msd_config.yaml
├── data/
│   └── README.md
├── checkpoints/
│   └── README.md
├── REPRODUCIBILITY.md
├── LICENSE
└── .gitignore
```

## Data

The experiments use public datasets:

- MUStARD: https://github.com/soujanyaporia/MUStARD
- MUStARD++: https://github.com/cfiltnlp/MUStARD_Plus_Plus

Please follow the original dataset repositories for data access and preprocessing resources. This repository documents the expected processed file layout in `data/README.md`.

## Environment

The experiments were implemented with Python 3.10, PyTorch, and Hugging Face Transformers.

```bash
pip install -r requirements.txt
```

If you use a local BART-base checkpoint, set:

```bash
export BART_MODEL_PATH=/path/to/bart-base
```

If not set, the notebook defaults to `facebook/bart-base`.

## Running

Prepare the processed fold directory, then run:

```bash
jupyter notebook MSNR-MSD.ipynb
```

The default notebook expects one processed fold directory:

```text
fold_0/
├── train_text_data.p
├── valid_text_data.p
├── test_text_data.p
├── train_label_data.p
├── valid_label_data.p
├── test_label_data.p
├── train_audio_data.p
├── valid_audio_data.p
├── test_audio_data.p
├── train_audio_c_data.p
├── valid_audio_c_data.p
├── test_audio_c_data.p
├── train_video_data.p
├── valid_video_data.p
├── test_video_data.p
├── train_video_c_data.p
├── valid_video_c_data.p
└── test_video_c_data.p
```

You may override paths and hyperparameters with environment variables:

```bash
export MSNR_MSD_DATA_DIR=./fold_0
export MSNR_MSD_FOLD=0
export MSNR_MSD_SEED=777
export MSNR_MSD_EPOCHS=20
export MSNR_MSD_BATCH_SIZE=16
```

## Main Configuration

The default configuration follows the revised manuscript:

- Backbone: BART-base
- Optimizer: AdamW
- Learning rate: `1e-4`
- Batch size: `16`
- Epochs: `20`
- Acoustic feature dimension: `768`
- Visual feature dimension: `2048`
- DCM: redundancy-aware masking for acoustic context only
- Visual context: no DCM masking
- SNM memory size: `64`

See `configs/msnr_msd_config.yaml` and `REPRODUCIBILITY.md` for details.

