# Data Preparation

This repository does not redistribute MUStARD, MUStARD++, extracted features, or derived fold files.

Use the original public resources:

- MUStARD: https://github.com/soujanyaporia/MUStARD
- MUStARD++: https://github.com/cfiltnlp/MUStARD_Plus_Plus

The release notebook expects preprocessed pickle files arranged as one fold directory. By default:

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

The notebook reads the fold directory through `MSNR_MSD_DATA_DIR`. For example:

```bash
export MSNR_MSD_DATA_DIR=./fold_0
export MSNR_MSD_FOLD=0
```

For the five-fold speaker-dependent protocol, prepare `fold_0` through `fold_4` with the same file naming pattern and rerun the notebook for each fold.

## Feature Extraction Summary

The manuscript uses:

- Text: BART-base tokenization/representations.
- Audio: 16 kHz audio processed with Wave2Vec 2.0, yielding 768-dimensional acoustic hidden states.
- Visual: sampled video frames processed with ResNet-152, yielding 2048-dimensional frame-level features.

Please follow the preprocessing scripts and instructions provided by the original dataset repositories for raw data acquisition and feature preparation.
