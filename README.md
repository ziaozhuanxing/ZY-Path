# ZY-Path

A Python desktop application for histopathology image classification and segmentation. The source includes the application, Windows build configuration, evaluation scripts and tests. It is intended for education and research.

## Run from source

Use Python 3.10. In the project directory, run:

```text
python -m pip install -r requirements.txt
python main.py
```

For Windows packaging, install `requirements-windows-build.txt` and run `python scripts/build_windows.py --check-only` to check the local prerequisites. The build script requires Windows and the original model files.

## Models and data

The application opens without model weights. To run inference, select a trusted, compatible model in the application. The built-in model paths are:

- `models/crc_dn21_seed42_best.pth` for colorectal tissue classification.
- `models/UPerNet_TME_tissue-panoptils_best_model_100ep.pth` for segmentation. This checkpoint was provided by the project supervisor and uses the local configuration for `openmmlab/upernet-swin-base`.

Obtain the model checkpoints from an authorised source. The repository contains the source files and a link to the public dataset. The classification data used in the project include NCT-CRC-HE-100K and CRC-VAL-HE-7K. [CRC dataset record](https://doi.org/10.5281/zenodo.1214456)

## Tests

Run the checks that use self-contained test inputs:

```text
python -m pytest tests --ignore=tests/test_train_crc_resume.py -k "not test_default_builtin_paths_keep_real_classification_and_segmentation_models"
```

For the complete suite, run `python -m pytest tests` after supplying the original checkpoints and the supervisor-provided classifier training script.

The bundled report font is Noto Sans SC, distributed under the SIL Open Font License 1.1. [Font licence](assets/fonts/OFL-NotoSansSC.txt)
