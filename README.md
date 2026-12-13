# Skin Disease Classification

Classifying skin disease from clinical photos with 59 handcrafted colour and texture features and classical machine learning — no deep learning. 19,559 images in 23 classes from the Dermnet collection, 17,826 images ready after a duplicate and label-conflict audit, split 14,445 train / 3,381 test.

## Honest result

**ExtraTrees (200 trees, class_weight=balanced) test accuracy = 0.3736 (n = 3,381), test macro-F1 0.3351, weighted-F1 0.3644, train accuracy 1.0, 5-fold CV mean 0.3767 ± 0.0083.** That beats the majority baseline (always predicting Seborrheic Keratoses, the largest clean test class at 337 of 3,381, would score 0.0997) by about 27 points — but it is far below the 90% bar, and no model tried here comes close. The train accuracy of 1.0 is a memorisation artefact of unpruned trees; the generalisation evidence is the CV mean (0.3767) and the test score (0.3736), which agree. The headline metric is macro-F1 (0.3351) because accuracy alone hides minority-class failure on 23 imbalanced classes. This model is for research and education only, not for clinical diagnosis.

| Model | Train | CV mean ± std | Test | Macro-F1 | Weighted-F1 |
|---|---|---|---|---|---|
| ExtraTrees (200 trees, class_weight=balanced) | 1.0 | 0.3767 ± 0.0083 | **0.3736** | **0.3351** | **0.3644** |

CV is 5-fold StratifiedKFold cross-validation on the training set only. Seven other models (XGBoost, RandomForest balanced regularised, RandomForest default, SVM RBF C=1, kNN k=5, MLP, LogisticRegression) were tried in the screening run; their screening-run scores are in `results_summary.csv` (see REPORT.md §5.2/§5.4 — they are not published-run measurements). The final notebook keeps only ExtraTrees, the best honest model. No model reached 90% on the held-out test, so the honest fallback applies: the best model is kept and the shortfall is reported plainly instead of forced.

## Final prediction demo

The best model predicts the first three test images, in test order. The published run scored **0 of 3 correct**. A local verification run of the same notebook on the same three samples scored 2 of 3:

| # | Predicted (local run) | True | Verdict (local run) |
|---|---|---|---|
| 1 | Acne and Rosacea Photos | Acne and Rosacea Photos | correct |
| 2 | Psoriasis pictures Lichen Planus and related diseases | Acne and Rosacea Photos | wrong |
| 3 | Acne and Rosacea Photos | Acne and Rosacea Photos | correct |

All three demo samples are truly Acne and Rosacea Photos. The demo is a 3-sample anecdote, not the headline — the full-test accuracy of 0.3736 is the authoritative number, and the demo swings with the library version (the published run uses scikit-learn 1.6.1, the local run 1.9.1).

## Leakage-free by design

The listed train/test split leaks: 545 test images are exact copies of train images, and 978 rows carry an image that appears under two different class labels. The notebook md5-hashes every file, drops all 978 conflict rows, removes 755 duplicate extra copies (keeping the train copy), and removes the 545 leaked test rows. Total removed: 1,733 of 19,559. The clean set is 17,826 images (train 14,445 / test 3,381). The worst hit is Acne and Rosacea Photos: its test set falls from 312 to 41 images because 270 of them were copies of train images. Any score measured on the uncleaned split would be inflated by those leaked copies.

## Limitation you must know

476 image contents appear under more than one class label (978 rows) — the same photo labelled as two different diseases. All 978 rows were dropped, but the conflict shows the labels themselves are noisy, and no model can score above the label-noise ceiling on this data. On the local verification run, 21 of 23 classes score F1 below 0.50 (best class Nail Fungus and other Nail Disease, F1 0.688; worst Cellulitis Impetigo and other Bacterial Infections, F1 0.123). The notebook's stored outputs are the local verification run's transcript (test 0.3741); the headline numbers here are the published run's (test 0.3736).

## What is in this repo

- `60-skin-disease-original.ipynb` — the full notebook: 33 code cells, 0 markdown cells, fully executed. Inventory and counts, file-size and dimension checks, readability checks, the md5 duplicate and label-conflict audit, colour/texture EDA, the readiness check, 59-feature extraction, model training with cross-validation, the class-weight fix, learning curve, confusion analysis, and the final 3-sample prediction demo. Its code is identical to the published notebook; its stored outputs are the local verification run's.
- `results_summary.csv` — all eight tried models: train accuracy, CV mean ± std, test accuracy, macro-F1 and weighted-F1. The kept model's row is the published run's own measurement; the other seven rows are the screening run's values carried into the published file by the notebook's summary writer (see REPORT.md §5.2).
- `REPORT.md` — the full report: gap, innovation, methodology, dataset, results with tables and graphs, validation, prediction demo, future plan, references, reproducibility.
- `figures/` — the eleven figures from the local run: images per class, aspect-ratio distribution, one sample image per class, mean RGB by class, excess-red index by class, brightness distribution, feature correlation, learning curve, confusion matrix, feature importance, and per-class F1 vs test support.

## Data — not in this repo

The dataset files stay OUT of the repo: 1.85 GB of images, far over the 25 MB web-upload cap for a single file. Download the dataset (satyearth/vitamin-deficiency, 19,559 JPG images in 23 classes, train 15,557 / test 4,002 as listed) and place its `train/` and `test/` folders into `download/dataset/` beside the notebook. The staged notebook's loader tries the standard input mount first, then `download/dataset`, then `download`, then the current folder, then a recursive glob — it runs as-is once the files are in `download/dataset/`.

## How to run

Open the notebook and run all cells. It needs the dataset in `download/dataset/` (see above) and the usual scientific Python stack (numpy, pandas, scikit-learn, matplotlib, Pillow, scikit-image). The published run took 30 minutes 26 seconds, most of it the duplicate hashing and the feature extraction. Expected headline: ExtraTrees test accuracy 0.3736 (n = 3,381), CV 0.3767 ± 0.0083, macro-F1 0.3351, demo 0 of 3.

---

**Author:** Muhammad Zain Mushtaq — AI/ML Engineer & Data Scientist, Multan, Pakistan

**Portfolio:** [zainmushtaq9.github.io](https://zainmushtaq9.github.io/) · **Project page:** [Skin Disease Classification](https://zainmushtaq9.github.io/projects/skin-disease-classification.html) · **LinkedIn:** [Muhammad Zain Mushtaq](https://www.linkedin.com/in/muhammad-zain-mushtaq-ab54871b2)

**Free tools:** [CreatorToolbox](https://zainmushtaq9.github.io/creator-toolbox/) — 60 free online tools for creators, no sign-up
