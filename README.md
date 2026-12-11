# Air-Writing Letter Recognition from Gyroscope Signals with k-NN and SVM

k-nearest neighbours and a support vector machine recognise the letters O, L and V written in the air from gyroscope signals.

![Python](https://img.shields.io/badge/python-3.13-blue) ![Licence](https://img.shields.io/badge/licence-MIT-green)

## Abstract

This project recognises letters written in the air from motion-sensor signals. From a public Kaggle dataset recorded with an ESP32 and an MPU-6050 sensor, the letters O, L and V (540 gestures, 180 per class, 100 readings each at 50 Hz) are kept, and only the gyroscope channels are used. Nine features per gesture (mean, standard deviation and root mean square of each axis) are standardised on the training set, and k-nearest neighbours (k = 5) is compared with an SVM with an RBF kernel. On a stratified 80 / 20 split at the gesture level (108 test gestures), both models classified every test gesture correctly. The dataset mixes original recordings with augmented copies, so copies of one recording can appear in both sets and the scores are likely optimistic.

## Problem statement

The task is three-class classification: predict which letter (O, L or V) a person wrote in the air from the gyroscope signal of the gesture.

## Dataset

Air-Writing Gestures A–Z & 0–9 (ESP32 + MPU-6050) by Dinesh on Kaggle [1] (`gestures_augmented.csv`). Only classes O, L and V and the gyroscope channels are used: 540 gestures (180 per class), 100 readings each. The licence has not been verified. The data is not redistributed here; see [`data/README.md`](data/README.md).

## Methodology

- Gyroscope channels only (x, y, z at 50 Hz).
- Nine features per gesture: mean, standard deviation and root mean square of each axis, standardised on the training set.
- k-NN (k = 5) and an SVM with RBF kernel (C = 1).

## Evaluation protocol

80 / 20 stratified split at the gesture level, `random_state=42` (432 / 108 gestures). Metrics: accuracy, macro one-vs-rest ROC-AUC and macro F1.

## Results

Cell numbers count from 1.

Table 1. Results on held-out data, copied from the saved notebook outputs.

| Model | Result | Notebook cell |
|---|---|---|
| k-NN (k = 5) | Test accuracy 1.0, ROC-AUC 1.0, macro F1 1.0 | 19 |
| SVM (RBF, C = 1) | Test accuracy 1.0, ROC-AUC 1.0, macro F1 1.0 | 19 |

Not re-run on 11 Dec 2026: Kaggle could not be reached from the checking environment. Results are from the saved run in Google Colab.

## Discussion and limitations

- Both models classified all 108 test gestures correctly. The dataset mixes original recordings with augmented copies and does not mark which is which, so copies of one recording can appear in both sets and the scores are likely optimistic.
- A test on recordings from people not in the training data would be needed.

## How to reproduce

1. Clone the repository and create an environment with Python 3.13.
2. `pip install -r requirements.txt`
3. Obtain the data as described in [`data/README.md`](data/README.md).
4. Run `notebooks/01_air_writing_letters_knn_svm.ipynb` from top to bottom. The notebook reads `/content/gestures_augmented.csv` (Google Colab); adjust the path when running locally. Runs on a laptop CPU.

## Project structure

```
air-writing-letters-knn-svm/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── notebooks/
│   └── 01_air_writing_letters_knn_svm.ipynb
├── data/
│   └── README.md
└── results/
    └── metrics.md
```

## References

1. Dinesh. *Air-Writing Gestures A–Z & 0–9 (ESP32 + MPU-6050)* [Dataset]. Kaggle.

## Author

Aavash Bhandari, AI & Big Data, College of Global AI Convergence, Seoul Christian University.

## Licence

The code is released under the [MIT License](LICENSE). The dataset is not included here; its licence has not been verified.
