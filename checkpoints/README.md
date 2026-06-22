# Checkpoints

Trained model checkpoint files are not included in this public repository.

When `MSNR-MSD.ipynb` is run, the best validation checkpoint is saved locally under this directory by default:

```text
checkpoints/msnr_msd_fold{fold}_seed{seed}_best.pt
```

Checkpoint files are ignored by Git because they can be large and may depend on third-party data licenses.
