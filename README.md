# ECG Bayesian Classifier

Statistical Pattern Recognition course project — **Bayesian decision theory with Gaussian generative models** for two-class ECG heartbeat classification.

**Author:** [@nimamhs](https://github.com/nimamhs)  
**Field:** Master's in Biomedical Engineering

---

## Dataset

**ECG Heartbeat Categorization Dataset** (PTB Diagnostic ECG subset), originally from:

> Kachuee, M., Fazeli, S., & Sarrafzadeh, M. (2018). *ECG Heartbeat Classification: A Deep Transferable Representation*. IEEE ICHI.

- Each sample: a segmented **187-point ECG signal**
- Labels: **Normal (0)** vs **Abnormal (1)**
- Total samples: 14,552 (4,046 Normal, 10,506 Abnormal)

> **Note:** Dataset files are not included in this repository due to size.  
> Download from Kaggle: [ECG Heartbeat Categorization Dataset](https://www.kaggle.com/datasets/shayanfazeli/heartbeat)  
> and place `ptbdb_normal.csv` and `ptbdb_abnormal.csv` in the `data/` folder.

---

## Dataset Attribution and Licensing

This project uses the PTB Diagnostic ECG subset from the
ECG Heartbeat Categorization Dataset.

Original dataset source:
https://www.kaggle.com/datasets/shayanfazeli/heartbeat

Original research reference:
Kachuee, M., Fazeli, S., & Sarrafzadeh, M. (2018).
ECG Heartbeat Classification: A Deep Transferable Representation.

The dataset is not included in this repository.
Its licensing terms are separate from the MIT license
covering the original code in this repository.

Please refer to the original dataset page and its
underlying data sources for applicable usage terms.

## Project Structure

    ecg-bayesian-classifier/
    ├── data/
    ├── notebooks/
    ├── results/
    │   ├── figures/
    │   └── metrics.json
    ├── README.md
    └── requirements.txt

---

## Methodology (5-Stage Workflow)

1. **Modeling:** Each class modeled as a multivariate Gaussian, i.i.d. assumption, full covariance.
2. **Training:** MLE parameter estimation **only on training data** (80/20 stratified split, seed = 42).
3. **Decision:** Bayes posterior + cost-sensitive optimal threshold.
4. **Evaluation:** Confusion matrix, TPR/FPR, Precision, F1, ROC curve, AUC.
5. **Reporting:** Reproducible results, limitations, and improvement loop.

---

## Results

| Model / Rule | AUC | TPR | FPR | Precision | F1 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Full Gaussian, default (0.5) | 0.8665 | 0.7122 | 0.1162 | 0.9409 | 0.8107 |
| Full Gaussian, cost-sensitive (0.1667) | 0.8665 | 0.7150 | 0.1224 | 0.9382 | 0.8116 |
| Shared covariance (LDA) | 0.8460 | — | — | — | — |
| Diagonal covariance | 0.7788 | — | — | — | — |

**Key finding:** Full covariance performs best because ECG points are strongly correlated. Cost-sensitive thresholding improves sensitivity (TPR) with a small FPR increase.

### Figures
- ROC curve: `results/figures/roc_curve.png`
- Confusion matrices: `results/figures/confusion_matrices.png`

---

## How to Run

    pip install -r requirements.txt
    jupyter notebook notebooks/

Run the notebook from top to bottom. Random seed is fixed at 42.

---

## Limitations

1. **Gaussianity assumption:** ECG signals may not be perfectly Gaussian.
2. **High dimensionality:** 187 features with limited samples.
3. **i.i.d. assumption:** Samples from the same patient may be correlated.
4. **Binary label only:** All abnormal types merged into one class.
5. **Fixed cost matrix:** assumed, not clinically validated.

## Improvement Loop

If AUC were weak, return to Stage 2 and try:
- Feature extraction instead of raw 187 points
- Regularized covariance or MAP
- PCA before Gaussian modeling
- Clinically validated cost matrices

---

## License

MIT License
